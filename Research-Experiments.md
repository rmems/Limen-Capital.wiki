# Research Experiments

`research_helm.jl` is a thin CLI over `run_experiment(cfg)` in [`brain/experiment_runner.jl`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl). It runs a **closed-loop simulated market** through FeatureStream, the reservoir and NERO, and writes metrics artifacts ([`brain/research_helm.jl:1-27`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/research_helm.jl#L1-L27)).

```bash
cd brain/
julia --project=. research_helm.jl --duration 200 --seed 42 --horizon 5
julia --project=. research_helm.jl --help
```

Run with no arguments, it uses `duration = 200` ([`brain/research_helm.jl:20-25`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/research_helm.jl#L20-L25)).

## Requirements

`run_experiment` raises `"CUDA not available — ExperimentRunner requires a GPU for the reservoir"` when `CUDA.functional()` is false, whatever the backend ([`brain/experiment_runner.jl:38-40`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L38-L40)). Setting `--backend naut_core` does **not** make it CPU-only, because naut_core is itself a CUDA reservoir.

## Options

Parsed by `parse_research_args` ([`brain/metrics.jl:221-263`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L221-L263)); the fields are in `ExperimentConfig` ([`brain/metrics.jl:16-29`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L16-L29)):

| Flag | Default | Meaning |
|---|---|---|
| `--duration N`, `-n N` | 200 | ticks |
| `--seed S` | 42 | RNG seed (`Random.seed!`; the encoder uses `seed + 1`) |
| `--horizon H` | 5 | label horizon in ticks |
| `--cost-bps X` | 1.0 | round-trip friction for the PnL proxy |
| `--output-dir DIR` | `runs` | artifact root |
| `--record-spikes` | off | write `spikes.bin` via `SpikeRecorder` |
| `--backend NAME` | `auto` | `auto` / `liquid_cortex` / `naut_core`. Anything but `auto` overrides `LIMEN_RESERVOIR` |
| `--log-every N` | 50 | progress print interval |

Unknown arguments are skipped silently. `--help` prints the table and exits.

## Loop

For each tick ([`brain/experiment_runner.jl:68-133`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L68-L133)):

1. **Market**: 7 prices start at `1.0` and take multiplicative log-normal steps with vol `0.005 × (1 + 5 × scalper spike rate)`. The reservoir's activity feeds back into the simulated volatility.
2. **FeatureStream**: Hawkes intensity on asset 1 sets the encoder delta and the reflex signal. FastReflex is forced off unless `LIMEN_USE_REFLEX=1`.
3. **MarketPulse**: built in-process with `confidence_signal 0.95`, `liquidity_delta = reflex_signal`, `gpu_temp_c 45`, `gpu_power_w 250`, `gpu_util_pct 0.8`, `basys_buffer_load 0.1`. Funding, liquidations and dYdX fields are 0.
4. Encode to 28 spikes, then `reservoir_step!(res, u_gpu, pulse)` at [`brain/experiment_runner.jl:104`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L104). This is one of the two call sites ADR 0001 flags for mismatch M-6.
5. `route_and_aggregate!` gives the readout. `score = direction_score(readout)` (the sum of bull − bear) and `confidence = clamp(max(relevance) × tanh(|score|), 0, 1)`.
6. Record latency, score, price, scalper spike rate, confidence and dominant lobe.

Nothing is sent over ZMQ, and the Rust muscle is not involved.

## Metrics

`finalize_metrics` ([`brain/metrics.jl:92-145`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L92-L145)):

- A **direction label** at `t` is the sign of the asset-1 return over `horizon` ticks (zero when `|ret| ≤ 1e-12`). A **prediction** is the sign of the score (zero when `|score| ≤ 1e-6`).
- `hit_rate = hits / labeled` over ticks where both are non-zero.
- `pnl_proxy = Σ pred·ret − |pred|·cost`, with `cost = cost_bps × 1e-4`. A non-zero prediction with no clear label still pays the cost.
- Latency mean, p50 and p99 (ms per loop), mean scalper spike rate, mean confidence, plus `horizon`, `cost_bps` and `seed`.

Labels come from the simulated price path itself, so `hit_rate` measures fit to the simulator, not to historical market data.

## Artifacts

`write_run_artifact` writes `runs/<run_id>/meta.json` and `metrics.json` with a small built-in JSON writer ([`brain/metrics.jl:147-181`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L147-L181)):

- `meta.json`: `run_id`, `seed`, `duration`, `horizon`, `cost_bps`, `backend`, `n_in`, `n_out`, `record_spikes`, `timestamp_utc`, `git_sha` (short), plus the runner's extras `backend_resolved`, `avg_latency_ms_loop`, `hawkes_λ_mean`, `feature_stream = "hawkes"` and `gpu` ([`brain/experiment_runner.jl:146-154`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L146-L154)).
- `metrics.json`: the `finalize_metrics` fields above.
- `spikes.bin`: only with `--record-spikes`.

The `run_id` is `yyyymmdd-HHMMSS-s<seed>` from local time ([`brain/metrics.jl:259-261`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L259-L261)). Two runs in the same second with the same seed share a directory. ADR 0001 records this as mismatch M-7: the contract wants a UTC timestamp plus a random suffix.

`runs/` is git-ignored ([`.gitignore:1-7`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.gitignore#L1-L7)).

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `brain/experiment_runner.jl`, `brain/metrics.jl`, `brain/research_helm.jl`*
