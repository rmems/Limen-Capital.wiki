# Configuration

Everything is set through environment variables, and every default below was read from the code. [`docs/deps.md:54-69`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L54-L69) has a matching table.

## Wire and endpoints

| Variable | Read by | Default | Notes |
|---|---|---|---|
| `LIMEN_IPC_SUB` | brain SUB, `market_sim` PUB, `wire::market_endpoint` | `tcp://127.0.0.1:5555` | `MarketPulse` channel ([`brain/spike_helm.jl:47`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L47), [`execution/src/bin/market_sim.rs:18-19`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/market_sim.rs#L18-L19), [`execution/src/wire.rs:19-21`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L19-L21)) |
| `LIMEN_IPC_PUB` | brain PUB, muscle SUB | `tcp://127.0.0.1:5556` | `ReadoutPacket` channel ([`brain/spike_helm.jl:48`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L48), [`execution/src/wire.rs:23-25`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L23-L25)) |
| `LIMEN_WIRE` | muscle | `binary` | `json` (any case) switches to the JSON IPC listener ([`execution/src/main.rs:43-50`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L43-L50)) |
| `LIMEN_JSON_IPC` | muscle (JSON mode), `signal_broadcaster.jl` | `$XDG_RUNTIME_DIR/limen-capital/signals.ipc`, else `/tmp/limen-capital-$UID/signals.ipc` | Must be `ipc://` plus an absolute path with no `..`. Empty counts as unset. Default dirs are created with mode `0700` ([`execution/src/wire.rs:32-86`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/wire.rs#L32-L86), [`docs/SECURITY.md:35-53`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md#L35-L53)) |
| `LIMEN_SIM_HZ` | `market_sim` | `10` | Floored at 0.1 Hz ([`execution/src/bin/market_sim.rs:20-24`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/market_sim.rs#L20-L24)) |
| `ZMQ_CURVE` | brain | `0` | `1` turns on CURVE in the brain only; the Rust peers have no CURVE ([`docs/SECURITY.md:22-33`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md#L22-L33)) |
| `ZMQ_SERVER_KEY` / `ZMQ_CLIENT_KEY` | brain | empty | Required when CURVE is on; never commit them ([`brain/spike_helm.jl:50-52`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L50-L52)) |

## Brain

| Variable | Default | Effect |
|---|---|---|
| `LIMEN_RESERVOIR` | `auto` | `auto` / `liquid_cortex` / `naut_core` ([`brain/reservoir.jl:46-78`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/reservoir.jl#L46-L78)). CI sets `naut_core`. `research_helm.jl --backend` overrides it |
| `LIMEN_AGG_MODE` | `relevance` | `relevance` / `static` / `blend` lobe aggregation ([`brain/synapse_conductor.jl:226-269`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L226-L269)) |
| `LIMEN_MC_PATHS` | `0` | Monte Carlo paths in the live helm; 0 turns it off ([`brain/spike_helm.jl:55`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L55)) |
| `LIMEN_USE_REFLEX` | `0` | `1` turns on the 256-neuron FastReflex preprocessor ([`brain/feature_stream.jl:58`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/feature_stream.jl#L58)) |
| `LIMEN_VAULT_DIR` | `<repo>/data/vault` | DuckDB vault directory (`limen_vault.db`) ([`brain/vault_recorder.jl:10-19`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/vault_recorder.jl#L10-L19)) |

## Muscle

| Variable | Default | Effect |
|---|---|---|
| `LIMEN_CONFIDENCE_THRESHOLD` | `0.15` | Confidence gate in `process_signal` ([`execution/src/main.rs:32-36`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L32-L36)) |

Hard-coded rather than configurable: `max_position_size = 10.0` ([`execution/src/main.rs:37`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L37)), Kelly `b = 0.05` with a 0.25× scalar, the log path `ghost_trades.jsonl` ([`execution/src/lib.rs:81-93`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L81-L93)), and `SIDE_EPS = 1e-4` ([`execution/src/binary_wire.rs:20`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L20)).

## Scripts

| Variable | Used by | Effect |
|---|---|---|
| `LIMEN_NEURAL` | `test_integration.sh`, `smoke_wire_local.sh` | Optional path to a local `Limen-Neural` checkout. Defaults to `../Limen-Neural` when present ([`scripts/smoke_wire_local.sh:4-13`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/scripts/smoke_wire_local.sh#L4-L13)) |

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `rg LIMEN_` across the tree, `docs/deps.md`, `docs/SECURITY.md`*
