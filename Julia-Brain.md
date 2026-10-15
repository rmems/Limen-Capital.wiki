# Julia Brain

The brain lives in [`brain`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/brain), with helper math in [`math`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/math). Its package is `LimenCapitalBrain` 0.1.0, with `[compat] julia = "~1.12, ~1.13"` and `CUDA = "5"` ([`brain/Project.toml:1-30`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/Project.toml#L1-L30)). Every reservoir path runs on CUDA arrays (`CuVector`, `CuMatrix`), so the live helm and the research runner both need a working NVIDIA GPU. Only the unit tests run on CPU (see [Testing and CI](Testing-and-CI)).

## Entry points

| Script | Purpose |
|---|---|
| `spike_helm.jl` | Live helm: SUB `MarketPulse`, step the reservoir, PUB `ReadoutPacket` ([`brain/spike_helm.jl:163-339`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L163-L339)) |
| `research_helm.jl` | Thin CLI over `run_experiment` with a simulated market ([`brain/research_helm.jl:1-27`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/research_helm.jl#L1-L27)). See [Research Experiments](Research-Experiments) |
| `test_brain.jl` | GPU health check and smoke test |
| `test_loading.jl`, `simple_test.jl`, `sonar_probe.jl` | Dependency/startup check, status overview, and hardware latency profiler (file headers) |
| `test/runtests.jl` | CPU unit tests used by CI |

## Reservoir façade

`build_reservoir(; backend=:auto, n_in=28, n_out=16)` picks the backend from `LIMEN_RESERVOIR` (`auto` | `liquid_cortex` | `naut_core`, default `auto`) ([`brain/reservoir.jl:1-78`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/reservoir.jl#L1-L78)):

- `auto` tries `using LiquidCortex` (pinned by `[sources]`). If that fails it falls back to the in-tree `naut_core` ensemble.
- `liquid_cortex` errors if LiquidCortex cannot load.
- `naut_core` always uses the local `EnsembleBrain()`. If `n_in` differs from the compile-time `N_IN` it warns and keeps the naut_core constants.

`reservoir_step!` computes one inhibition scalar with `hft_inhibition` and forwards `liquidity_delta` as the reflex signal to whichever backend is active ([`brain/reservoir.jl:89-126`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/reservoir.jl#L89-L126)).

## naut_core ensemble

[`brain/naut_core.jl`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl) implements a 4-lobe sparse CUDA liquid-state machine. The file header still calls it `sparse_brain.jl`.

| Constant | Value | Source |
|---|---|---|
| Neurons per lobe `N` | 65,536 (4 × 65,536 = 262,144 total) | [`brain/naut_core.jl:40`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L40) |
| Inputs `N_IN` | 28 (7 assets × up/down/vol-up/vol-down) | [`brain/naut_core.jl:41`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L41) |
| Outputs `N_OUT` | 16 (8 bull/bear pairs) | [`brain/naut_core.jl:42`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L42) |
| Connectivity | 1% (`CONN_PROB = 0.01`) | [`brain/naut_core.jl:44`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L44) |
| `DT` | 0.1 | [`brain/naut_core.jl:45`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L45) |
| Lobes | Scalper, Day, Swing, Macro with `τ_m` = 10, 25, 50, 100 | [`brain/naut_core.jl:50-52`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L50-L52) |
| Static `LOBE_WEIGHTS` | 0.4, 0.3, 0.2, 0.1 | [`brain/naut_core.jl:56`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L56) |
| LIF | `V_REST −65`, `V_THRESH −50`, `V_RESET −70` mV, `SIGMA 2.0`, refractory 5 steps | [`brain/naut_core.jl:61-65`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L61-L65) |
| STDP | `ETA 0.001`, `TAU_SPIKE 20`, `TAU_TRACE 20`, `W_MAX 1.0` | [`brain/naut_core.jl:70-73`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L70-L73) |
| Inhibition gain | 15 mV per unit of inhibition | [`brain/naut_core.jl:83`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L83) |

Per step, each lobe raises its threshold to `V_THRESH + clamp(inhibition, 0, 3) × 15`, integrates recurrent input `W·S` plus `W_in·u` with OU noise, applies the refractory mask, spikes and resets, and updates its rolling history and STDP traces ([`brain/naut_core.jl:260-328`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L260-L328)). `ensemble_step!` gives the Scalper lobe 5× the learning rate when `|reflex_signal| > 0.1` ("flash-learning"), then sums lobe outputs with the static weights ([`brain/naut_core.jl:519-541`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L519-L541)). The live helm then replaces that sum with the NERO-weighted one (below).

Host-side Gaussian noise is uploaded to the device through `cpu_randn_cu` to work around CUDA.jl RNG compile failures ([`brain/naut_core.jl:99-107`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/naut_core.jl#L99-L107)). The README roadmap still lists "Fix CUDA RNG" as open ([`README.md:189`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md#L189)).

## Encoding and features

- **MarketEncoder** produces 28 spikes. A price channel fires `UP`/`DOWN` when the move since the last spike crosses `delta_threshold`. A vol channel fires with probability equal to the asset's vol, as rising if the price diff is positive and falling otherwise ([`brain/market_encoder.jl:40-79`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/market_encoder.jl#L40-L79)).
- **FeatureStream** runs a rolling Hawkes intensity on the DNX price (`math/market_hawkes.jl`). It sets the encoder's `delta_threshold` and emits `reflex_signal = clamp(λ/λ_baseline − 1, 0, 2)`, which the helm passes in as `liquidity_delta = max(pulse.liquidity_delta, reflex_signal)` ([`brain/feature_stream.jl:1-14`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/feature_stream.jl#L1-L14), [`brain/feature_stream.jl:98-120`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/feature_stream.jl#L98-L120), [`brain/spike_helm.jl:244-261`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L244-L261)).
- **FastReflex** (`math/market_lsm.jl`, 256 neurons) is optional, enabled by `use_reflex=true` or `LIMEN_USE_REFLEX=1` ([`brain/feature_stream.jl:51-68`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/feature_stream.jl#L51-L68)). `market_fractal.jl` and `market_sde.jl` are offline only and not on the hot path.

## Stress inhibition

`hft_inhibition` maps hardware and market stress to one scalar in `[0, 3]` ([`brain/hft_inhibition.jl:12-39`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/hft_inhibition.jl#L12-L39)):

| Input | Trigger | Contribution |
|---|---|---|
| `gpu_temp` | > 75 °C | `(temp − 75) / 25` |
| `basys_load` | > 0.8 | `(load − 0.8) / 0.2` |
| `|funding_rate|` | > 0.0005 | `clamp(|f| / 0.001, 0, 1.5)` |
| `liquidation_vol` | > 1e7 | `clamp(liq / 5e7, 0, 1)` |
| `|dydx_funding_rate|` | > 0.0003 | `clamp(|f| / 0.001, 0, 1)` |
| `dydx_oi_delta` | always | subtracts `0.5 × clamp(oi / 0.05, −1, 1)` (arousal) |

Feeding `gpu_temp_c` and `basys_buffer_load` into this map is the telemetry-to-decision leak that ADR 0001 records as mismatch M-6.

## NERO relevance and aggregation

`NeroOrchestrator` (in [`brain/synapse_conductor.jl`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl), whose header still says `nero_orchestrator.jl`) keeps 4 relevance scores, starting at 0.25 each ([`brain/synapse_conductor.jl:66-103`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L66-L103)). Each tick it scores every lobe as `0.50 × spike density + 0.35 × readout surprise + 0.15 × momentum`, applies cross-lobe inhibition, and softmax-normalises with a floor of 0.01 ([`brain/synapse_conductor.jl:33-44`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L33-L44), [`brain/synapse_conductor.jl:104-198`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L104-L198)). `route_and_aggregate!` then re-aggregates lobe outputs with those weights according to `LIMEN_AGG_MODE` and returns the 16-float readout ([`brain/synapse_conductor.jl:226-280`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/synapse_conductor.jl#L226-L280)).

NERO is in-tree. The optional `TemporalFocus` package (repo `rmems/NeuroPulse.jl`) is pinned, but only `adapters.jl`, which no helm includes, and an optional unit testset load it ([`brain/adapters.jl:1-39`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/adapters.jl#L1-L39), [`brain/test/runtests.jl:242-256`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L242-L256)).

## Live helm extras

- **VaultRecorder** writes ticks to DuckDB (with Polars and DataFrames) every 100 ticks, into `limen_vault.db` inside `LIMEN_VAULT_DIR` (default `<repo>/data/vault`) ([`brain/vault_recorder.jl:1-19`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/vault_recorder.jl#L1-L19), [`brain/spike_helm.jl:196`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L196), [`docs/deps.md:58`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L58)).
- **Covariance** runs every 50 ticks on 8,192 subsampled neurons per lobe and blends asset vol estimates ([`brain/spike_helm.jl:266-288`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L266-L288)).
- **Monte Carlo** fan-out runs only when `LIMEN_MC_PATHS > 0` (default 0), every 5 ticks over a 200-tick horizon ([`brain/spike_helm.jl:55-57`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L55-L57), [`brain/spike_helm.jl:290-301`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L290-L301)). The startup banner still prints "MC: 1500000 paths", whatever the setting ([`brain/spike_helm.jl:167`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L167)).
- **ZMQ CURVE** hooks exist on the brain (`ZMQ_CURVE=1`, `ZMQ_SERVER_KEY`, `ZMQ_CLIENT_KEY`). The Rust peers do not implement CURVE, so turning it on breaks the links ([`brain/spike_helm.jl:50-52`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L50-L52), [`docs/SECURITY.md:22-33`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md#L22-L33)).
- `validate_market_pulse` checks the 120-byte length and warns on a timestamp skew over 24 h. It compares the epoch-nanosecond `timestamp_ns` with Julia's `time_ns()`, so expect the warning on most frames ([`brain/spike_helm.jl:84-100`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L84-L100)). Julia documents `time_ns()` as relative to an arbitrary machine-specific point, not the epoch.

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `brain/reservoir.jl`, `brain/naut_core.jl`, `brain/synapse_conductor.jl`, `brain/spike_helm.jl`, `brain/hft_inhibition.jl`*
