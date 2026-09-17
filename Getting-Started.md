# Getting Started

Set up Limen-Capital and run the brain + muscle locally.

## Prerequisites

- **Julia 1.12+** (Pkg `[sources]` pins; CI uses 1.12)
- **Rust stable** (latest)
- Network access on first run (git + rev dependency fetches)
- Optional: NVIDIA GPU for full EnsembleBrain / research runs

## 1. Structure + unit tests

```bash
./test_integration.sh
cd execution && cargo test          # fetches metabolic-ledger (+ optional feature deps)
cd ../brain && julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. test/runtests.jl
# or: ./scripts/smoke_wire_local.sh
```

## 2. Health check (full GPU brain)

```bash
cd brain/
julia --project=. test_brain.jl
```

## 3. Research experiment (metrics + artifacts)

```bash
cd brain/
julia --project=. research_helm.jl --duration 200 --seed 42 --horizon 5
# Artifacts: runs/<run_id>/{meta.json,metrics.json}
# Options: --cost-bps 1.0 --output-dir runs --record-spikes --backend naut_core
```

`ExperimentRunner` records walk-forward **hit_rate**, **PnL proxy**, and
**latency p50/p99**. The reservoir façade prefers **LiquidCortex** when
loadable (`LIMEN_RESERVOIR` / `--backend`); otherwise the in-tree `naut_core`
fallback runs without external library pins. MC fan-out stays **off** in
research mode (`LIMEN_MC_PATHS` is live-helm only).

## 4. Rust decision path

```bash
cd execution/
cargo run --release
# Binary ReadoutPacket on :5556 by default; LIMEN_WIRE=json for legacy IPC
# LIMEN_CONFIDENCE_THRESHOLD=0.15  (research default in main)
```

Pipeline per signal: confidence gate → Neutral → **0.25× Kelly size** (from ATP
bankroll, b=0.05) → max-qty gate → ghost fill. Zero Kelly → `RejectedNoEdge`.

## 5. Julia live helm (binary wire v1)

```bash
cd brain/
julia --project=. spike_helm.jl
```

## Layout

```text
brain/           # Julia brain (helm, reservoir, metrics, tests)
math/            # Hawkes / fractal / SDE / FastReflex (FeatureStream uses Hawkes)
execution/       # Rust muscle (wire, Kelly Decision, metabolic-ledger)
wire/            # NervousWire v1 docs + golden fixtures
docs/            # deps + wire protocol
scripts/         # local smoke (not CI)
strategy/        # JSON adapter (secondary)
proto/           # FlatBuffers (optional / unused v1)
```

## Repo hygiene

Do not commit `execution/target/`, `runs/`, `data/`, `.env`, `.mimocode/`, or
`security-scans/`. Golden wire fixtures under `wire/fixtures/` **are** tracked.

## Notes

- 120-byte `MarketPulse` (Rust → Julia) in, 88-byte readout (Julia → Rust)
  out — field layouts in `docs/wire-protocol-v1.md`.
- License: **MIT** — see `LICENSE`.
- WebSocket streaming for dydx and stop-loss/risk gates are still on the
  roadmap; see `README.md`.
