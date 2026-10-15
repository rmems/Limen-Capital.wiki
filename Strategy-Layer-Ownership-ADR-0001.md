# Strategy Layer Ownership (ADR 0001)

[`docs/adr/0001-strategy-layer-ownership.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md): **Accepted, 2026-09-28**, driven by Linear RM-1861 / GitHub rmems/Limen-Capital#9 and landed in #11 (`04f0513`). Its scope is an ownership contract plus a reproducibility baseline only. It explicitly rules out any repo migration, merge, archive or history rewrite ([`docs/adr/0001-strategy-layer-ownership.md:1-8`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L1-L8)).

## Why

Three Kelly layers could stack on one signal without anyone noticing: DendriteTrader `SizingModule` (half-Kelly, cap 0.20), `execution/src/kelly.rs` (0.25×, `b = 0.05`), and `metabolic-ledger`'s adaptive Kelly on ATP ([`docs/adr/0001-strategy-layer-ownership.md:20-23`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L20-L23)).

## Ownership contract

| Responsibility | Owner |
|---|---|
| Market replay, causal features, labels, splits | `rmems/DendriteTrader.jl` |
| Forecast models, encoders, baseline policies | `rmems/DendriteTrader.jl` |
| Sizing **proposal** | `rmems/DendriteTrader.jl` (`SizingModule`) |
| Paper simulation and research execution engine | `rmems/DendriteTrader.jl` |
| Orchestration, wire adapters, systems measurement, dYdX feed | `rmems/Limen-Capital` (`brain/`, `execution/`, `wire/`, `strategy/`) |
| Fill application, accounting, realised PnL, JSONL audit | `rmems/metabolic-ledger` |
| Transport schemas | `corpus-ipc` once it publishes `MarketPulse`/`ReadoutPacket`; in-tree `binary_wire.rs` until then |

Source: [`docs/adr/0001-strategy-layer-ownership.md:25-35`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L25-L35).

## One sizing authority per run

`forecast → sizing proposal → safety decision → accepted fill → accounting` ([`docs/adr/0001-strategy-layer-ownership.md:37-52`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L37-L52)):

- **Research runs**: DendriteTrader `SizingModule` is the only sizer. Limen-Capital applies safety gates only (`use_kelly_sizing = false` for external proposals). The ledger records fills and its adaptive Kelly is observed, never applied.
- **Legacy live-helm runs**: Rust `kelly.rs` is the single authority, described as "current default behavior". Ledger Kelly is to stay observed-not-applied.
- The authority must be chosen explicitly per run. Two Kelly layers on one signal is a bug.

### Where the code stands today

Nothing integrates DendriteTrader yet, so every run is the legacy live-helm case. The ADR's description of that case does not match the code. `ExecutionEngine` calls the ledger's `execute_buy` / `execute_sell` without passing a quantity, and at the pinned ledger rev those functions size the fill as `balance × wallet.kelly_fraction()`. The ledger Kelly is therefore **applied**, and the Rust Kelly only gates and logs. The crate header acknowledges this ([`execution/src/lib.rs:10-12`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L10-L12)). Details: [Execution Engine → Who sizes the fill](Execution-Engine#who-sizes-the-fill).

## Identifiers, units, clocks

From [`docs/adr/0001-strategy-layer-ownership.md:54-85`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L54-L85):

- `run_id` should be a unique UTC timestamp plus a random suffix. `decision_id` / `fill_id` should be monotonic per run and carried through JSONL. Not implemented yet (M-7).
- Assets use venue-native symbols (`BTC-USD`). Replay uses integer ticks and units; floats are allowed only at the proposal boundary.
- Economic fees (`--cost-bps`) and ATP costs (`METABOLIC_COST`, `ENERGY_COMMITMENT`) are never summed.
- There are four nanosecond epoch clocks: `exchange_ts`, `receive_ts`, `decision_ts`, `event_ts`.
- Hardware telemetry (MarketPulse bytes 84–99) must not feed market features in research runs. Today it does (M-6).

The v1 wire still uses the in-tree mining-chain tickers (`DNX … Verus`), not venue-native symbols ([`execution/src/binary_wire.rs:13`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/binary_wire.rs#L13)).

## Supported subset

Spot paper instruments only. DendriteTrader supports shorts, but `GhostWallet` is long-only, so integrated fills are long-only spot until the ledger adds shorts (M-1) ([`docs/adr/0001-strategy-layer-ownership.md:87-96`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L87-L96)).

## Pinned revisions of record

| Component | Pin |
|---|---|
| DendriteTrader.jl | `07e0d297f68c8a6edef626d10289e88dae4e9fa5` (not a dependency of this repo yet) |
| metabolic-ledger | `91822f842c13b0a2b5d8d7b75160933fab2459d6` |
| LiquidCortex.jl | `edb3570ffdbcbc7d631e5a5f990dc82d50b228d7` |
| NeuroPulse.jl (TemporalFocus) | `ac4aa2ca4c28e63b7a9d2980f5d27348629476b3` |
| kinetic-signals | `ccc883107e6763969179f036ac33ae22dffdc865` |
| neuromod | `2a548da6006fedb732b07491b69023476b0cc339` |
| Julia | 1.13.1 (compat `~1.12, ~1.13`) |
| Rust | 1.98.1 (`rust-version = "1.98"`) |
| Lockfiles | `execution/Cargo.lock` committed; no Julia `Manifest.toml` |

Source: [`docs/adr/0001-strategy-layer-ownership.md:98-110`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L98-L110). These match `execution/Cargo.toml` and `brain/Project.toml` at tip `4e22070` (see [Dependencies and Pins](Dependencies-and-Pins)).

## Known integration mismatches (M-1 … M-7)

From [`docs/repro-baseline.md:28-54`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/repro-baseline.md#L28-L54). The line references were re-checked against tip `4e22070`:

| ID | Mismatch | Check at tip |
|---|---|---|
| M-1 | `GhostWallet` is long-only; DendriteTrader supports shorts | still true |
| M-2 | Triple-Kelly hazard | Open, and the ledger Kelly is actually applied (above) |
| M-3 | No Julia `Manifest.toml`; git+rev pins are the record | still true |
| M-4 | Crate still named `spikenaut-execution-engine` (#7) | still true ([`execution/Cargo.toml:2`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L2)) |
| M-5 | MarketPulse mixes market features and hardware telemetry | still true |
| M-6 | Telemetry feeds `hft_inhibition` | still true at [`brain/experiment_runner.jl:104`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/experiment_runner.jl#L104) and [`brain/spike_helm.jl:254-256`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/spike_helm.jl#L254-L256) |
| M-7 | `run_id` has no random suffix; no `decision_id`/`fill_id` | still true at [`brain/metrics.jl:259-260`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/metrics.jl#L259-L260) |

## Consequences

DendriteTrader stays a separate package; any future use is an additive `[sources]` pin. Deferred: DendriteTrader integration, ledger shorts, repo migration, and `corpus-ipc` schema adoption. Related: #7 (crate rename) and Linear RM-1865 (confidence-default docs) ([`docs/adr/0001-strategy-layer-ownership.md:112-123`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L112-L123)).

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `docs/adr/0001-strategy-layer-ownership.md`, `docs/repro-baseline.md`, `execution/src/lib.rs`*
