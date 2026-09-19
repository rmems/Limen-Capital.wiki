# Limen-Capital Wiki

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Limen-Capital?branch=main)

Experimental SNN-HFT research stack: **Julia neuromorphic strategy (brain)** +
**Rust deterministic execution (muscle)**.

Hybrid design: the Julia brain encodes market state into spikes, runs a
liquid-state ensemble, and emits an 88-byte readout over a binary ZMQ wire;
the Rust muscle applies confidence gates and fractional Kelly sizing against a
metabolic-ledger ghost wallet.

**Built for experimental spiking / liquid-state market research — not live
capital.**

## Pages

- [Home](Home) — this index
- [Getting Started](Getting-Started) — prerequisites and quickstart

## Quick links

- Repository: [rmems/Limen-Capital](https://github.com/rmems/Limen-Capital)
- Dependency pins: `docs/deps.md`
- Wire protocol: `docs/wire-protocol-v1.md`
- Security notes: `docs/SECURITY.md`
