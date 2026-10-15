# Getting Started

Set up Limen-Capital and run its checks, the Rust muscle and the Julia brain.

## Prerequisites

| Need | Version from the code |
|---|---|
| Julia | `brain/Project.toml` allows **`~1.12, ~1.13`**. CI runs **1.13** and the ADR baseline is **1.13.1** ([`brain/Project.toml:25-28`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/Project.toml#L25-L28), [`.github/workflows/ci.yml:70-71`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L70-L71)) |
| Rust | `rust-version = "1.98"`. CI pins **1.98.1** ([`execution/Cargo.toml:5-6`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L5-L6), [`.github/workflows/ci.yml:42`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L42)) |
| System libraries for the first Rust build | `pkg-config` + OpenSSL headers (`openssl-sys` via `reqwest` 0.11) and a C++ compiler (`zmq-sys`). The README does not list these; they were needed on the Wiki Keeper box |
| Network | First build / instantiate fetches the git+rev pins ([Dependencies and Pins](Dependencies-and-Pins)) |
| NVIDIA GPU | Needed for `spike_helm.jl`, `research_helm.jl` and `test_brain.jl`. Every reservoir path, naut_core included, uses CUDA arrays, and `run_experiment` errors without `CUDA.functional()` ([`brain/experiment_runner.jl:38-40`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L38-L40)) |

If you have no rustup default toolchain, pass `cargo +1.98.1 …` or set `RUSTUP_TOOLCHAIN=1.98.1`. `test_integration.sh` calls plain `cargo`.

## 1. Checks that run without a GPU

These mirror CI and [`CLAUDE.md:54-69`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/CLAUDE.md#L54-L69):

```bash
# Rust muscle
(cd execution && cargo fmt --all -- --check \
  && cargo clippy --all-targets --all-features --locked -- -D warnings \
  && cargo test --locked)

# Julia brain unit tests (CPU); CI does not instantiate first
(cd brain && LIMEN_RESERVOIR=naut_core julia --project=. test/runtests.jl)

# Structure / pin gate
./test_integration.sh

# Optional local smoke (not CI)
./scripts/smoke_wire_local.sh
```

Expected at tip `4e22070`: Rust 26 passed / 1 ignored, Julia 9 testsets green, and the structure gate 25 / 0. See [Testing and CI](Testing-and-CI).

For the full brain (GPU machines), instantiate first:

```bash
cd brain && julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

## 2. GPU health check

```bash
cd brain && julia --project=. test_brain.jl
```

## 3. Research experiment

```bash
cd brain
julia --project=. research_helm.jl --duration 200 --seed 42 --horizon 5
# → runs/<run_id>/{meta.json,metrics.json}
```

The market is simulated in-process. Options and artifact fields are on [Research Experiments](Research-Experiments).

## 4. Live 3-process loop

```bash
# terminal 1 — synthetic MarketPulse feed (PUB bind :5555)
cd execution && cargo run --bin market_sim
# terminal 2 — Julia brain (SUB :5555, PUB bind :5556; needs GPU)
cd brain && julia --project=. spike_helm.jl
# terminal 3 — Rust muscle (SUB :5556)
cd execution && cargo run --release
#   LIMEN_CONFIDENCE_THRESHOLD=0.15 (default), LIMEN_WIRE=json for the legacy JSON IPC path
```

The recipe is from [`scripts/smoke_wire_local.sh:23-27`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/scripts/smoke_wire_local.sh#L23-L27). Expect most signals to stop at the gates: confidence must reach the threshold, and the Rust Kelly (b = 0.05) only sees an edge above roughly 0.952 confidence. See [Execution Engine](Execution-Engine).

## Repo hygiene

Do not commit `execution/target/`, `runs/`, `data/`, `.env`, `.mimocode/` or `security-scans/`. The golden fixtures under `wire/fixtures/` are tracked ([`README.md:175-178`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md#L175-L178)).

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: tip `4e22070`; `README.md`, `CLAUDE.md`, `brain/Project.toml`, `execution/Cargo.toml`, `.github/workflows/ci.yml`*
