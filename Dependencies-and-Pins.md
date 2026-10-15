# Dependencies and Pins

Policy ([`docs/deps.md:1-12`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L1-L12)): only **validated** packages, pinned by **`git` + `rev`**. Most pins are under `rmems/`. `neuromod` remains on `Limen-Neural` (no rmems transfer). Sibling path clones are not required and are not the default. The repo itself is a standalone application under `rmems/`, not part of the Limen-Neural organisation ([`README.md:6-9`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md#L6-L9)).

## Rust (`execution/Cargo.toml`)

| Crate | Role | Pin | Status |
|---|---|---|---|
| metabolic-ledger | Ghost wallet, ATP gates, JSONL | `91822f842c13b0a2b5d8d7b75160933fab2459d6` | Required |
| kinetic-signals | Streaming Hawkes / surprise | `ccc883107e6763969179f036ac33ae22dffdc865` | Optional, feature `kinetic` |
| neuromod | Reference LIF / STDP | `2a548da6006fedb732b07491b69023476b0cc339` | Optional, feature `snn` (`Limen-Neural`) |
| binary_wire (in-tree) | MarketPulse / ReadoutPacket | — | In-tree until `corpus-ipc` publishes them |

Source: [`execution/Cargo.toml:11-18`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L11-L18), [`docs/deps.md:14-27`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L14-L27). `execution/Cargo.lock` is committed. Notable lockfile versions: `reqwest 0.11.27` (pulls `openssl-sys 0.9.112` via native-tls), `zmq 0.10.0` / `zmq-sys 0.12.0`, `tokio 1.50.0`.

## Julia (`brain/Project.toml`)

Requires Julia **1.12 or 1.13** (`[compat] julia = "~1.12, ~1.13"`). Pkg `[sources]` needs Julia ≥ 1.11. CI and the ADR target **1.13** ([`docs/deps.md:31-35`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L31-L35), [`docs/adr/0001-strategy-layer-ownership.md:108`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L108)).

| Package | Role | Pin | Status |
|---|---|---|---|
| LiquidCortex | Preferred CUDA LSM | `edb3570ffdbcbc7d631e5a5f990dc82d50b228d7` | Preferred (`rmems/LiquidCortex.jl`) |
| TemporalFocus | Relevance routing | `ac4aa2ca4c28e63b7a9d2980f5d27348629476b3` | Preferred (`rmems/NeuroPulse.jl`); optional in practice (only `adapters.jl` and one testset load it) |
| CUDA | GPU arrays | registry, `"5"` | Required for live / research helms |
| ZMQ, DuckDB, Polars, DataFrames, … | Runtime | registry | Required for the full helm |

`[sources]` block: [`brain/Project.toml:21-23`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/Project.toml#L21-L23). No `Manifest.toml` is committed; regenerating from `Project.toml` is the intended workflow ([`.gitignore:14-16`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.gitignore#L14-L16), mismatch M-3).

Fallback: `LIMEN_RESERVOIR=naut_core` uses in-tree `brain/naut_core.jl` and does not need LiquidCortex.

## Root `Project.toml`

[`Project.toml`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/Project.toml) declares package `LimenCapital` 0.1.0 with the same placeholder UUID as the brain (`a1b2c3d4-e5f6-7890-abcd-ef1234567890`). Its `Dates` uuid ends in `…e06b`; the standard library uuid is `ade2ca70-3891-5945-98fb-dc099432e06a`. There is no `[compat]` section. The root file is not what CI or the helms use; the brain package is.

## Explicit non-deps

Do not add path or git deps for silicon-\*, brainstem-daemon, engram-parser, cortex-tensor, hybrid-fusion, thalamic-relay, or retired `spikenaut-*` crates unless they are quality-validated for a concrete Capital role ([`docs/deps.md:73-77`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L73-L77)). DendriteTrader.jl is the strategy owner under ADR 0001 but is **not** a dependency of this repo yet; its pin of record is `07e0d297…` ([`docs/adr/0001-strategy-layer-ownership.md:102`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L102)).

## License

Limen-Capital is **MIT** (root `LICENSE`, [`execution/Cargo.toml:8`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L8)). Limen-Neural libraries are typically dual MIT/Apache-2.0 ([`docs/deps.md:79-82`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md#L79-L82)).

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `docs/deps.md`, `execution/Cargo.toml`, `brain/Project.toml`, `Project.toml`*
