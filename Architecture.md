# Architecture

Limen-Capital is a two-process research stack. A **Julia brain** turns market ticks into spikes, runs a 4-lobe liquid-state reservoir and publishes a fixed-size readout. A **Rust muscle** turns that readout into a trade signal, gates it and books paper ("ghost") fills through `metabolic-ledger`. It is built for spiking / liquid-state market research and does **not** trade live capital ([`README.md:1-4`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md#L1-L4), [`docs/SECURITY.md:15-20`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md#L15-L20)).

## Process topology

There are three runnable processes. They talk over plain ZMQ PUB/SUB on loopback by default, with binary frames whose layout is fixed in [Wire Protocol](Wire-Protocol).

| Process | Entry point | Sockets |
|---|---|---|
| Market feed (simulator) | `cargo run --bin market_sim` ([`execution/src/bin/market_sim.rs:18-30`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/market_sim.rs#L18-L30)) | **PUB binds** `LIMEN_IPC_SUB` (default `tcp://127.0.0.1:5555`) and sends 120-byte `MarketPulse` frames at `LIMEN_SIM_HZ` (default 10 Hz) |
| Julia brain (live helm) | `julia --project=. spike_helm.jl` ([`brain/spike_helm.jl:104-133`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L104-L133)) | **SUB connects** to `LIMEN_IPC_SUB`; **PUB binds** `LIMEN_IPC_PUB` (default `tcp://127.0.0.1:5556`) and sends 88-byte `ReadoutPacket` frames |
| Rust muscle | `cargo run --release` ([`execution/src/main.rs:54-66`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L54-L66)) | **SUB connects** to `LIMEN_IPC_PUB` |

```mermaid
flowchart LR
    sim["market_sim (Rust)<br/>PUB bind :5555"]
    brain["spike_helm.jl (Julia brain)<br/>SUB :5555 / PUB bind :5556"]
    muscle["spikenaut-execution-engine (Rust muscle)<br/>SUB :5556"]
    ledger["metabolic-ledger GhostWallet<br/>ghost_trades.jsonl"]
    vault["VaultRecorder<br/>DuckDB under LIMEN_VAULT_DIR"]
    sim -- "MarketPulse 120 B" --> brain
    brain -- "ReadoutPacket 88 B" --> muscle
    brain --> vault
    muscle -- "execute_buy / execute_sell" --> ledger
```

Notes from the code:

- The muscle only subscribes to `:5556`. Its listener also accepts a 120-byte frame on that socket and uses it to refresh the last-known prices, but nothing in the repo publishes `MarketPulse` on `:5556`, so in the stock 3-process setup the muscle prices every signal from `MarketPulse::default()` (all prices `1.0`) ([`execution/src/main.rs:57-101`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L57-L101), [`execution/src/binary_wire.rs:42-61`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L42-L61), [`execution/src/wire.rs:209-217`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L209-L217)).
- The `dydx` module (REST price feed) is compiled into the library but is not called by `main.rs`; its live-network test is `#[ignore]` ([`execution/src/dydx.rs:1-15`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/dydx.rs#L1-L15), [`execution/src/dydx.rs:227-229`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/dydx.rs#L227-L229)).
- A secondary **JSON IPC** path exists: `strategy/signal_broadcaster.jl` publishes `TradeSignal` JSON and the muscle consumes it when `LIMEN_WIRE=json` ([`execution/src/main.rs:43-50`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L43-L50), [`execution/src/main.rs:115-150`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L115-L150), [`strategy/signal_broadcaster.jl:1-19`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/strategy/signal_broadcaster.jl#L1-L19)).
- The manual end-to-end recipe (three terminals) is printed by [`scripts/smoke_wire_local.sh:23-27`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/scripts/smoke_wire_local.sh#L23-L27). The brain step needs a GPU.

## Brain tick (live helm)

Each received frame runs one pass of the loop in `spike_helm.jl` `main()` ([`brain/spike_helm.jl:224-320`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L224-L320)):

```mermaid
flowchart TD
    recv["ZMQ.recv MarketPulse"] --> val{"validate_market_pulse<br/>and decode_market_pulse"}
    val -- "invalid" --> recv
    val -- "ok" --> fs["FeatureStream: Hawkes on DNX price<br/>sets encoder delta and reflex_signal"]
    fs --> enc["MarketEncoder.encode! to 28 spikes"]
    enc --> step["reservoir_step! (4 lobes)<br/>hft_inhibition from temp, Basys load,<br/>funding, liquidations, dYdX"]
    step --> vault["VaultRecorder.record_tick!"]
    vault --> cov{"tick mod 50 == 0"}
    cov -- "yes" --> covc["per-lobe subsampled covariance<br/>updates vol estimates"]
    cov -- "no" --> mc
    covc --> mc{"LIMEN_MC_PATHS > 0<br/>and tick mod 5 == 0"}
    mc -- "yes" --> mcr["monte_carlo_paths!"]
    mc -- "no" --> nero
    mcr --> nero["route_and_aggregate!: NERO relevance,<br/>relevance-weighted lobe sum"]
    nero --> pub["publish_readout! 88 B"]
    pub --> recv
```

Details are on [Julia Brain](Julia-Brain).

## Muscle decision path

For every 88-byte frame the muscle decodes the packet, maps it to a `TradeSignal` and calls `ExecutionEngine::process_signal` ([`execution/src/main.rs:73-91`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L73-L91), [`execution/src/lib.rs:116-252`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L116-L252)):

```mermaid
flowchart TD
    rx["ReadoutPacket 88 B"] --> dec{"decode: finite values,<br/>relevance in 0..1, sum 0.95..1.05"}
    dec -- "error" --> drop["log and drop"]
    dec -- "ok" --> map["readout_to_trade:<br/>score_i = bull_i - bear_i, primary = argmax abs,<br/>confidence = max(relevance) x tanh(L2)"]
    map --> g1{"confidence >= threshold<br/>(default 0.15)"}
    g1 -- "no" --> rlc["RejectedLowConfidence"]
    g1 -- "yes" --> neu{"side Neutral"}
    neu -- "yes" --> n["Neutral"]
    neu -- "no" --> k{"PositionSizer Kelly fraction > 0<br/>and quantity > 0"}
    k -- "no" --> rne["RejectedNoEdge"]
    k -- "yes" --> mx{"policy quantity <= max 10.0"}
    mx -- "no" --> rpl["RejectedPositionLimit"]
    mx -- "yes" --> fill["metabolic-ledger execute_buy / execute_sell<br/>(ledger sizes the fill)"]
    fill --> ex["Executed"]
```

The last box matters: the ledger decides the fill size from its own state, not from the Rust Kelly quantity. See [Execution Engine](Execution-Engine#who-sizes-the-fill).

## Ownership boundaries

ADR 0001 (accepted 2026-09-28) assigns replay, features, forecasting, sizing proposals and paper simulation to `rmems/DendriteTrader.jl`. Limen-Capital keeps orchestration, wire adapters, systems measurement and the dYdX feed. `metabolic-ledger` owns fills and accounting ([`docs/adr/0001-strategy-layer-ownership.md:25-35`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L25-L35)). See [Strategy Layer Ownership (ADR 0001)](Strategy-Layer-Ownership-ADR-0001).

## Repository map

| Path | Contents |
|---|---|
| [`brain`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/brain) | Julia brain: helms (`spike_helm.jl`, `research_helm.jl`), reservoir façade, in-tree `naut_core.jl` ensemble, encoder, NERO (`synapse_conductor.jl`), metrics, vault, unit tests in `brain/test/runtests.jl` |
| [`math`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/math) | Hawkes, fractal, GBM-surprise and FastReflex modules ([`brain/feature_stream.jl:1-14`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/feature_stream.jl#L1-L14)) |
| [`execution`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/execution) | Rust crate `spikenaut-execution-engine`: wire codec, Kelly sizer, engine, dYdX REST client, `market_sim` and `train_ghost` binaries |
| [`wire`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/wire) | NervousWire v1 notes and golden fixtures (`marketpulse.bin` 120 B, `readout.bin` 88 B) |
| [`docs`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/docs) | Dependency pins, wire spec, security model, pre-push checklist, ADR 0001, CPU baseline |
| [`strategy`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/strategy) | JSON IPC adapter (secondary path) |
| [`proto`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/proto) | FlatBuffers `signal.fbs`, reserved for TradeSignal v2 and unused by v1 ([`docs/wire-protocol-v1.md:45-51`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/wire-protocol-v1.md#L45-L51)) |
| [`scripts`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/scripts) | `smoke_wire_local.sh`, a local smoke that is not run in CI |

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `execution/src/main.rs`, `execution/src/bin/market_sim.rs`, `brain/spike_helm.jl`, `execution/src/lib.rs`*
