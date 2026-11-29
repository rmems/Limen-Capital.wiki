# Execution Engine (Rust muscle)

The muscle is the crate `spikenaut-execution-engine` 0.1.0 (edition 2021, `rust-version = "1.98"`, CI pins 1.98.1) in [`execution`](https://github.com/rmems/Limen-Capital/tree/4e22070da50e50b2139b866b507cce028667317a/execution) ([`execution/Cargo.toml:1-9`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L1-L9)). The crate name predates the rebrand; ADR 0001 tracks the rename as Limen-Capital #7 / mismatch M-4.

## Binaries

| Binary | What it does |
|---|---|
| `spikenaut-execution-engine` (`src/main.rs`) | Binary `ReadoutPacket` listener (default), or JSON IPC listener with `LIMEN_WIRE=json` ([`execution/src/main.rs:24-52`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L24-L52)) |
| `market_sim` | Publishes synthetic `MarketPulse` frames on `LIMEN_IPC_SUB` at `LIMEN_SIM_HZ` (default 10). Prices wiggle around `1.0 + 0.01·i`, `gpu_temp_c = 45`, `confidence_signal = 0.9` ([`execution/src/bin/market_sim.rs:13-56`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/market_sim.rs#L13-L56)) |
| `train_ghost` | Reads a ghost-trade JSONL log and prints a reward/training summary. Full STDP training is left to `Limen-Neural/plasticity-lab` ([`execution/src/bin/train_ghost.rs:1-30`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/bin/train_ghost.rs#L1-L30)) |

## Engine construction

`main` builds `ExecutionEngine::new(threshold, 10.0)`. The threshold comes from `LIMEN_CONFIDENCE_THRESHOLD` (default **0.15**); the max position is hard-coded at **10.0** ([`execution/src/main.rs:32-41`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L32-L41)). `new` creates a fresh `GhostWallet` and a `PositionSizer(balance_atp, b = 0.05, scalar = 0.25)`, sets `use_kelly_sizing = true`, and logs to `ghost_trades.jsonl` ([`execution/src/lib.rs:81-93`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L81-L93)).

## Decision path

`process_signal` ([`execution/src/lib.rs:116-252`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L116-L252)):

1. **Confidence gate**: `confidence >= threshold`, else `RejectedLowConfidence` ([`execution/src/lib.rs:57-59`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L57-L59)).
2. **Neutral filter**: `side == Neutral` returns `Neutral`.
3. **Kelly policy size**: sync the sizer to the wallet's ATP balance, then `size_position(confidence, price, ticker)`. With Kelly sizing on, a fraction `<= 0` or a quantity `<= 0` returns `RejectedNoEdge` ([`execution/src/lib.rs:146-182`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L146-L182)).
4. **Max-position gate**: a policy quantity above `max_position_size` returns `RejectedPositionLimit` ([`execution/src/lib.rs:184-196`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L184-L196)).
5. **Ghost fill**: `execute_buy` / `execute_sell` on the wallet, with reason string `snn_conf=…;kelly_frac=…;policy_qty=…;tier=…` ([`execution/src/lib.rs:198-226`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L198-L226)). The result is `Executed { quantity: policy qty, … }`.

```mermaid
flowchart LR
    s["TradeSignal"] --> c{"conf >= threshold"}
    c -- "no" --> r1["RejectedLowConfidence"]
    c -- "yes" --> n{"Neutral"}
    n -- "yes" --> r2["Neutral"]
    n -- "no" --> k{"Kelly frac > 0<br/>and qty > 0"}
    k -- "no" --> r3["RejectedNoEdge"]
    k -- "yes" --> m{"qty <= max_position_size"}
    m -- "no" --> r4["RejectedPositionLimit"]
    m -- "yes" --> f["ledger execute_buy / execute_sell"]
    f --> e["Executed"]
```

## Kelly sizing

[`execution/src/kelly.rs`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/kelly.rs):

- `calculate_fraction(p) = clamp((p·b − (1 − p)) / b, 0, 1)`; invalid inputs fail closed to 0 ([`execution/src/kelly.rs:48-67`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/kelly.rs#L48-L67)).
- Fractional Kelly is `min(raw × scalar, 1)`, and the quantity is `frac × account_balance / price` ([`execution/src/kelly.rs:69-79`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/kelly.rs#L69-L79), [`execution/src/kelly.rs:115-147`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/kelly.rs#L115-L147)).
- Risk tiers: Aggressive ≥ 0.95, Moderate ≥ 0.85, Conservative ≥ 0.70, else Minimal ([`execution/src/kelly.rs:149-157`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/kelly.rs#L149-L157)).

With the default `b = 0.05`, Kelly is positive only when `p > 1/1.05 ≈ 0.952`, so the "no edge" gate rejects nearly every signal below that. `main.rs` itself notes that NERO × magnitude confidence is "often ~0.2–0.4" ([`execution/src/main.rs:32`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L32)). Once Kelly is positive, the soft cap bites quickly. As a worked example from the defaults (500 ATP starting balance, price 1.0): the policy quantity is `0.25 × raw × 500`, which passes the 10.0 cap only while `raw ≤ 0.08`, i.e. roughly `0.952 < p ≤ 0.956`.

## Who sizes the fill

The Rust Kelly quantity is **not** passed to the ledger. At the pinned `metabolic-ledger` rev `91822f8`:

- `execute_buy` spends `wallet.balance_atp × wallet.kelly_fraction()` ([engine.rs:20-36](https://github.com/rmems/metabolic-ledger/blob/91822f842c13b0a2b5d8d7b75160933fab2459d6/src/engine.rs#L20-L36)).
- `execute_sell` sells `wallet.balance(asset) × wallet.kelly_fraction()` ([engine.rs:70-84](https://github.com/rmems/metabolic-ledger/blob/91822f842c13b0a2b5d8d7b75160933fab2459d6/src/engine.rs#L70-L84)).
- `kelly_fraction()` is the ledger's adaptive fraction, sanitised to `ENERGY_COMMITMENT = 0.08` when invalid ([wallet.rs:298-303](https://github.com/rmems/metabolic-ledger/blob/91822f842c13b0a2b5d8d7b75160933fab2459d6/src/wallet.rs#L298-L303), [engine.rs:12-19](https://github.com/rmems/metabolic-ledger/blob/91822f842c13b0a2b5d8d7b75160933fab2459d6/src/engine.rs#L12-L19)). The wallet starts with `CELLULAR_ATP = 500` ([wallet.rs:184](https://github.com/rmems/metabolic-ledger/blob/91822f842c13b0a2b5d8d7b75160933fab2459d6/src/wallet.rs#L184)).

So in the current code the Rust `PositionSizer` **gates** (no-edge and max-quantity) and is **logged**, but the ledger's own Kelly decides how much is bought or sold. The crate header says this outright ([`execution/src/lib.rs:10-12`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/lib.rs#L10-L12)). README line 110 ("0.25× Kelly size … → ghost fill") and ADR 0001 ("Rust `kelly.rs` remains the single authority … ledger Kelly stays observed-not-applied", [`docs/adr/0001-strategy-layer-ownership.md:47-49`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md#L47-L49)) do not match this behaviour. The `Executed.quantity` the engine returns is the policy quantity, not the filled quantity.

The ledger is long-only: `execute_sell` cannot open a short (ADR mismatch M-1).

## Binary listener behaviour

- 88-byte frames are decoded and mapped with `readout_to_trade_signal(packet, 1.0, 1.0, None)`. The price is then replaced by `price_for_ticker(last_pulse, ticker)`, with a floor of `1.0` ([`execution/src/main.rs:73-91`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L73-L91)).
- 120-byte frames on the same socket update `last_pulse`. Nothing in the repo publishes them there, so prices stay at the `MarketPulse::default()` value of `1.0` unless you add a publisher ([`execution/src/main.rs:92-98`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/main.rs#L92-L98)).
- Any other frame size logs a warning. A ZMQ error ends the loop, and Ctrl+C shuts down.

## dYdX client

[`execution/src/dydx.rs`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/dydx.rs) is a REST client for dYdX v4 market prices (BTC-USD, ETH-USD, …). Nothing in `main.rs` uses it. Its only live test is `#[ignore = "live dYdX network call; exclude from CI"]` ([`execution/src/dydx.rs:227-229`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/src/dydx.rs#L227-L229)). The README roadmap lists WebSocket streaming as future work ([`README.md:188`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md#L188)).

## Optional features

| Feature | Dependency | Pin |
|---|---|---|
| `kinetic` | `rmems/kinetic-signals` | `ccc8831…` |
| `snn` | `Limen-Neural/neuromod` | `2a548da…` |

Neither is enabled by default ([`execution/Cargo.toml:11-18`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L11-L18), [`execution/Cargo.toml:43-48`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L43-L48)). CI clippy runs with `--all-features`.

---
*Last updated: 2026-10-15*
*Sources: tip `4e22070`; `execution/src/lib.rs`, `execution/src/kelly.rs`, `execution/src/main.rs`; metabolic-ledger `91822f8` `src/engine.rs`, `src/wallet.rs`*

## Live execution status

The checked-in limen-live binary refuses configurations with paper disabled. The separate venue, reconciled book, ledger bridge, durable state, and kill-switch code are present in the source tree. Their presence does not establish a live launch or a supervised soak. Use the linked release gates and security model as the operational status references. The Julia and ghost-ledger path remains a research workflow.

[execution/src/bin/limen_live.rs](https://github.com/rmems/Limen-Capital/blob/7253c0defc1292982431ae7b04b5e522d37fb0a8/execution/src/bin/limen_live.rs) | [execution/src/live/live_book.rs](https://github.com/rmems/Limen-Capital/blob/7253c0defc1292982431ae7b04b5e522d37fb0a8/execution/src/live/live_book.rs) | [execution/src/live/ledger_bridge.rs](https://github.com/rmems/Limen-Capital/blob/7253c0defc1292982431ae7b04b5e522d37fb0a8/execution/src/live/ledger_bridge.rs) | [docs/live-runbook.md](https://github.com/rmems/Limen-Capital/blob/7253c0defc1292982431ae7b04b5e522d37fb0a8/docs/live-runbook.md) | [docs/SECURITY.md](https://github.com/rmems/Limen-Capital/blob/7253c0defc1292982431ae7b04b5e522d37fb0a8/docs/SECURITY.md)
