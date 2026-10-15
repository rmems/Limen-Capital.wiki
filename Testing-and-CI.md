# Testing and CI

## CI workflow

[`.github/workflows/ci.yml`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml) runs on every push to `main` and on pull requests to any branch. A newer run on the same ref cancels the old one. Permissions are `contents: read`, and the global env sets `LIMEN_RESERVOIR=naut_core` (CPU research path) ([`.github/workflows/ci.yml:1-21`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L1-L21)). Third-party actions are pinned to commit SHAs.

| Job | Runner / timeout | Steps |
|---|---|---|
| **Rust (execution)** | ubuntu-latest, 30 min | Toolchain **1.98.1** with rustfmt + clippy → Swatinem cache → `cargo fmt --all -- --check` → `cargo clippy --all-targets --all-features --locked -- -D warnings` → `cargo build --locked` → `cargo test --locked -- --nocapture` ([`.github/workflows/ci.yml:23-62`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L23-L62)) |
| **Julia 1.13 (brain CPU)** | ubuntu-latest, 45 min, matrix `['1.13']` | `setup-julia` → `julia-actions/cache` → `julia --color=yes --project=. test/runtests.jl` in `brain/`. It deliberately skips `Pkg.instantiate`, so CUDA, DuckDB and LiquidCortex are not installed ([`.github/workflows/ci.yml:64-92`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L64-L92)) |
| **Integration structure gate** | ubuntu-latest, 20 min, `needs: [rust, julia]` | Rust 1.98.1 → cache → `./test_integration.sh` ([`.github/workflows/ci.yml:93-119`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml#L93-L119)) |

No CI job exercises the GPU brain, `research_helm.jl` or a live ZMQ end-to-end run.

## Julia unit tests (CPU)

[`brain/test/runtests.jl`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl) includes the CPU-safe files and runs these testsets:

| Testset | Line |
|---|---|
| MarketPulse wire | [`brain/test/runtests.jl:14`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L14) |
| MarketPulse validation | [`brain/test/runtests.jl:32`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L32) |
| MarketEncoder | [`brain/test/runtests.jl:65`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L65) |
| hft_inhibition | [`brain/test/runtests.jl:97`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L97) |
| causal NERO aggregation (CPU) | [`brain/test/runtests.jl:112`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L112) |
| FeatureStream Hawkes (CPU) | [`brain/test/runtests.jl:146`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L146) |
| experiment metrics (CPU) | [`brain/test/runtests.jl:172`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L172) |
| ReadoutPacket wire | [`brain/test/runtests.jl:219`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L219) |
| TemporalFocus (optional, Pkg git dep) | [`brain/test/runtests.jl:242`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/test/runtests.jl#L242). Without an instantiated environment it logs "not loaded (optional); skip" and still counts 1 pass |

## Rust tests

The unit tests live in `wire.rs` (11), `kelly.rs` (8), `lib.rs` (6), `dydx.rs` (1 plus one `#[tokio::test]` marked `#[ignore]` for the live dYdX call). `cargo test` reports **26 passed, 1 ignored**.

## Structure gate: `test_integration.sh`

[`test_integration.sh`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/test_integration.sh) runs 10 groups of checks ([`test_integration.sh:40-230`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/test_integration.sh#L40-L230)):

1. Directory structure (`execution/`, `brain/`, `math/`, `strategy/`, `proto/`).
2. Validated git+rev pins. Each must have a git URL and a full 40-character rev: metabolic-ledger, kinetic-signals, neuromod, and the Julia `[sources]` for LiquidCortex and TemporalFocus. A missing `Limen-Neural` sibling only warns.
3. Cargo wiring for metabolic-ledger, and no legacy `spikenaut` path deps.
4. `cargo check`. This calls plain `cargo`, so it needs a default toolchain or `RUSTUP_TOOLCHAIN` set.
5. `train_ghost.rs` exists.
6. `brain/Project.toml` exists and lists CUDA and ZMQ.
7. Core brain files exist.
8. GPU (`nvidia-smi`): optional, warns only.
9. `README.md`, `docs/deps.md` and `docs/wire-protocol-v1.md` exist.
10. Secret hygiene: a grep that the old hard-coded fake CURVE key string is gone from `spike_helm.jl`.

## Local smoke

[`scripts/smoke_wire_local.sh`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/scripts/smoke_wire_local.sh) runs `corpus-ipc` tests (only if a `../Limen-Neural` sibling exists), `cargo test`, the Julia unit tests and a fixture existence check, then prints the manual 3-terminal end-to-end recipe. It is not run in CI.

## CPU reproducibility baseline (RM-1861)

[`docs/repro-baseline.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/repro-baseline.md) was recorded on 2026-09-28 from parent `f769068` with Julia 1.13.1 and Rust 1.98.1. fmt, clippy, Rust tests (26 / 0 / 1 ignored), Julia unit tests, the structure gate (25 / 0), the wire smoke and the DendriteTrader suite at `07e0d29` all passed. The GPU health check, live ZMQ E2E and FlatBuffers were not run ([`docs/repro-baseline.md:1-26`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/repro-baseline.md#L1-L26)).

## Wiki Keeper re-run (2026-10-15, tip `4e22070`)

Re-run on the Grok Bot box (Linux, no GPU):

| Check | Toolchain | Result |
|---|---|---|
| `cd brain && LIMEN_RESERVOIR=naut_core julia --project=. test/runtests.jl` | Julia **1.12.7** (inside compat `~1.12`; CI uses 1.13) | **pass**: 9 testsets, 46/46. TemporalFocus skipped as designed |
| `cd execution && cargo +1.98.1 test --locked` | Rust 1.98.1 | **pass**: 26 passed, 0 failed, 1 ignored. Matches the baseline |
| `RUSTUP_TOOLCHAIN=1.98.1 ./test_integration.sh` | Rust 1.98.1 | **pass**: 25 passed, 0 failed (warnings: no `Limen-Neural` sibling, no `nvidia-smi`). Matches the baseline |

Build prerequisites the repo does not list: the first Rust build needs **`pkg-config`** plus OpenSSL headers (`openssl-sys`, via `reqwest` 0.11's default native-tls) and a **C++ compiler** (`zmq-sys` builds libzmq with `cc`). On a box without `pkg-config` and `g++`, `cargo test` fails in build scripts before any test runs.

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `.github/workflows/ci.yml`, `brain/test/runtests.jl`, `test_integration.sh`, `docs/repro-baseline.md`*
