# Limen-Capital Wiki

![A branching neuromorphic research trace aligned with a paper-simulation ledger and abstract market samples](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Limen-Capital?branch=main)

Experimental SNN-HFT research stack: a **Julia neuromorphic brain** plus a **Rust deterministic muscle**. The brain encodes market ticks into 28 spikes, runs a 4-lobe liquid-state reservoir (LiquidCortex when loadable, otherwise the in-tree 4 × 65,536-neuron `naut_core`), weights the lobes with NERO relevance, and publishes an 88-byte readout over ZMQ. The muscle maps that readout to a trade, applies confidence, Kelly-edge and max-size gates, and books paper fills in a `metabolic-ledger` ghost wallet.

**Live launch is blocked.** The checked-in binary rejects live mode. The Julia and ghost-ledger path remains for research. See [Execution Engine](Execution-Engine#live-execution-status).

## At a glance (tip `4e22070`)

| | |
|---|---|
| Julia brain package | `LimenCapitalBrain` 0.1.0, `julia = "~1.12, ~1.13"`, CUDA 5 ([`brain/Project.toml`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/brain/Project.toml)) |
| Rust muscle crate | `spikenaut-execution-engine` 0.1.0, edition 2021, `rust-version = "1.98"` ([`execution/Cargo.toml:1-8`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/execution/Cargo.toml#L1-L8)) |
| CI toolchains | Rust 1.98.1, Julia 1.13 ([`.github/workflows/ci.yml`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.github/workflows/ci.yml)) |
| Wire | NervousWire v1: `MarketPulse` 120 B on `:5555`, `ReadoutPacket` 88 B on `:5556` |
| Strategy ownership | ADR 0001 (accepted 2026-09-28): DendriteTrader.jl owns strategy and sizing proposals; Limen-Capital owns orchestration and wire; metabolic-ledger owns fills |
| License | MIT |

## Pages

- [Getting Started](Getting-Started): prerequisites, CPU checks, GPU runs, the live 3-process loop
- [Architecture](Architecture): process topology, brain tick and muscle decision flow (diagrams)
- [Wire Protocol](Wire-Protocol): byte layouts, validation, readout → trade mapping
- [Julia Brain](Julia-Brain): reservoir façade, naut_core, encoder, FeatureStream, inhibition, NERO
- [Execution Engine](Execution-Engine): gates, Kelly sizing, and who actually sizes the fill
- [Research Experiments](Research-Experiments): `research_helm.jl`, metrics and artifacts
- [Strategy Layer Ownership (ADR 0001)](Strategy-Layer-Ownership-ADR-0001): ownership contract and mismatches M-1…M-7
- [Testing and CI](Testing-and-CI): CI jobs, test suites, structure gate, CPU baseline
- [Configuration](Configuration): every `LIMEN_*` / `ZMQ_*` variable
- [Dependencies and Pins](Dependencies-and-Pins): git+rev pins and toolchains
- [Agent Tooling](Agent-Tooling): AGENTS.md / CLAUDE.md, beads, pre-push and security notes

## Things to know

- The Rust Kelly sizer only **gates**. The ghost fill size comes from `metabolic-ledger`'s own Kelly, which differs from what the README and ADR 0001 describe. See [Execution Engine](Execution-Engine#who-sizes-the-fill).
- The live helm and research runner both need a CUDA GPU. CI covers the CPU unit tests only.
- Hardware telemetry (GPU temperature, Basys load) still feeds the reservoir's inhibition (ADR mismatch M-6).

## Repo docs

[`README.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/README.md) · [`docs/deps.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/deps.md) · [`docs/wire-protocol-v1.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/wire-protocol-v1.md) · [`docs/SECURITY.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md) · [`docs/adr/0001-strategy-layer-ownership.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/adr/0001-strategy-layer-ownership.md) · [`docs/repro-baseline.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/repro-baseline.md)

---
*Last updated: 2026-10-15*
*Sources: tip `4e22070` (`4e22070da50e50b2139b866b507cce028667317a`)*

## Latest documentation refresh

- [Live execution status](Execution-Engine#live-execution-status)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Limen-Capital?branch=main)
- [Repository revision reviewed](https://github.com/rmems/Limen-Capital/tree/7253c0defc1292982431ae7b04b5e522d37fb0a8)

*Wiki updates by Codex (OpenAI).*
