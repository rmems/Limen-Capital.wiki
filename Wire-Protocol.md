# Wire Protocol (NervousWire v1)

NervousWire v1 is the binary contract between the Julia brain and the Rust muscle. It has two fixed-size little-endian frames, both carried over plain ZMQ PUB/SUB. The Rust types live in-tree in [`execution/src/binary_wire.rs`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs) until `corpus-ipc` publishes equivalents ([`docs/deps.md:21`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L21), [`docs/adr/0001-strategy-layer-ownership.md:35`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L35)). The repo's own spec is [`docs/wire-protocol-v1.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/wire-protocol-v1.md), and golden fixtures are [`wire/fixtures/marketpulse.bin`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/wire/fixtures/marketpulse.bin) (120 B) and [`wire/fixtures/readout.bin`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/wire/fixtures/readout.bin) (88 B).

## Endpoints

| Direction | Env var | Default | Who binds |
|---|---|---|---|
| Market → brain (`MarketPulse`) | `LIMEN_IPC_SUB` | `tcp://127.0.0.1:5555` | the feed PUB (`market_sim`) binds; the brain SUB connects |
| Brain → muscle (`ReadoutPacket`) | `LIMEN_IPC_PUB` | `tcp://127.0.0.1:5556` | the brain PUB binds; the muscle SUB connects |

Defaults: [`execution/src/wire.rs:15-26`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L15-L26), [`brain/spike_helm.jl:47-48`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L47-L48). Bind/connect roles: [`execution/src/bin/market_sim.rs:26-30`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/market_sim.rs#L26-L30), [`brain/spike_helm.jl:104-133`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L104-L133), [`execution/src/main.rs:61-66`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L61-L66).

The constants are `MARKET_PULSE_BYTES = 120`, `READOUT_PACKET_BYTES = 88`, `N_OUT = 16`, `N_RELEVANCE = 4`, `N_PAIRS = 8`, `SIDE_EPS = 1e-4` ([`execution/src/binary_wire.rs:13-20`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L13-L20)).

## MarketPulse (120 bytes)

Packed field by field in this order by `MarketPulse::pack` ([`execution/src/binary_wire.rs:64-89`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L64-L89)):

| Bytes | Type | Field |
|---|---|---|
| 0–7 | `u64` | `timestamp_ns` |
| 8–63 | 7 × (`f32` price, `f32` vol) | assets in order `DNX, Quai, Qubic, Kaspa, Monero, Ocean, Verus` ([`execution/src/binary_wire.rs:13`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L13)) |
| 64–67 | `f32` | `confidence_signal` |
| 68–71 | `f32` | `funding_rate` |
| 72–75 | `f32` | `liquidation_vol` |
| 76–79 | `f32` | `liquidity_delta` |
| 80–83 | `f32` | `l3_order_imbalance` |
| 84–87 | `f32` | `gpu_temp_c` |
| 88–91 | `f32` | `gpu_power_w` |
| 92–95 | `f32` | `gpu_util_pct` |
| 96–99 | `f32` | `basys_buffer_load` |
| 100–103 | `f32` | `dydx_oi_delta` |
| 104–107 | `f32` | `dydx_funding_rate` |
| 108–119 | — | reserved, written as zero |

**Validation** happens inside `decode` (fail closed). The frame length must be exactly 120. Every float must be finite, every price must be `> 0`, and vols are **clamped** to `[0, 1]` rather than rejected ([`execution/src/binary_wire.rs:91-175`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L91-L175)). The Julia decoder `decode_market_pulse` and `validate_market_pulse_fields!` live in [`brain/market_types.jl:46-102`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/market_types.jl#L46-L102) (pulled in by `naut_core.jl`) and apply the same checks in the same order. `MarketPulse::default()` uses price `1.0` for every asset and `gpu_temp_c = 40.0` ([`execution/src/binary_wire.rs:42-61`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L42-L61)).

ADR 0001 treats bytes 84–99 as **hardware telemetry** and bytes 80–83 and 100–107 as market signals. It says telemetry must not feed market features in research runs; today it does (mismatch M-6, see [ADR 0001](Strategy-Layer-Ownership-ADR-0001)).

## ReadoutPacket (88 bytes)

| Bytes | Type | Field |
|---|---|---|
| 0–7 | `i64` | `tick` |
| 8–71 | 16 × `f32` | aggregated lobe readout, 8 × (bull, bear) pairs |
| 72–87 | 4 × `f32` | relevance trailer `[Scalper, Day, Swing, Macro]` |

Struct and pack: [`execution/src/binary_wire.rs:177-208`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L177-L208). The brain packs it in `publish_readout!` ([`brain/spike_helm.jl:150-157`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L150-L157)).

**Validation** in `decode` ([`execution/src/binary_wire.rs:210-263`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L210-L263)): the length must be 88, all values finite, each relevance in `[0, 1]` (not clamped, so bad frames cannot inflate confidence), and the relevance sum in `[0.95, 1.05]`.

## Readout → trade mapping

`readout_to_trade` ([`execution/src/binary_wire.rs:304-367`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L304-L367)):

1. `score_i = readout[2i] − readout[2i+1]` for the 8 pairs. Pairs 0–6 are the seven assets and pair 7 is `RESIDUAL`.
2. Any non-finite score → `Neutral` with confidence 0.
3. `primary = argmax |score_i|`; side is `Buy` if `score > 1e-4`, `Sell` if `< −1e-4`, else `Neutral`.
4. `confidence = clamp(max(relevance) × tanh(‖score‖₂), 0, 1)`. The relevance check is repeated here as defense in depth.

`readout_to_trade_signal` wraps that into a `TradeSignal` with caller-supplied price and quantity ([`execution/src/wire.rs:181-207`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L181-L207)). `price_for_ticker` looks the price up from the last `MarketPulse` and falls back to `1.0` ([`execution/src/wire.rs:209-217`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L209-L217)).

## Brain-side aggregation (C3)

Before packing, the brain overwrites the ensemble output with a **relevance-weighted** sum of lobe outputs, so the trailer and the readout agree. `LIMEN_AGG_MODE` selects `relevance` (default), `static` (`LOBE_WEIGHTS` 0.4/0.3/0.2/0.1) or `blend` (half and half) ([`brain/synapse_conductor.jl:226-269`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L226-L269), [`brain/naut_core.jl:56`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L56)).

## Secondary paths

| Path | Status |
|---|---|
| JSON `TradeSignal` over IPC (`strategy/signal_broadcaster.jl` → muscle with `LIMEN_WIRE=json`) | Adapter only. The endpoint must be `ipc://` plus an absolute path with no `..`; the default is `$XDG_RUNTIME_DIR/limen-capital/signals.ipc` or `/tmp/limen-capital-$UID/signals.ipc` (dir mode `0700`). `side` is lowercase ([`execution/src/wire.rs:32-86`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L32-L86), [`docs/SECURITY.md:35-53`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md#L35-L53)) |
| FlatBuffers [`proto/signal.fbs`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/proto/signal.fbs) | Reserved for TradeSignal v2; unused by v1 |
| `corpus-ipc` models | Future shared schema ([`docs/wire-protocol-v1.md:45-51`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/wire-protocol-v1.md#L45-L51)) |

## Tests

Rust round-trip and golden-fixture tests are in `binary_wire.rs` and `wire.rs`. The Julia `MarketPulse wire`, `MarketPulse validation` and `ReadoutPacket wire` testsets are in [`brain/test/runtests.jl:14-64`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L14-L64) and [`brain/test/runtests.jl:219-241`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L219-L241). See [Testing and CI](Testing-and-CI).

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `execution/src/binary_wire.rs`, `execution/src/wire.rs`, `docs/wire-protocol-v1.md`*
