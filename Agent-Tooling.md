# Agent Tooling

## AGENTS.md and CLAUDE.md

[`AGENTS.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/AGENTS.md) is the agent entry point. Its first instruction is `See @CLAUDE.md for additional repository context`. The `@`-mention makes Amp load `CLAUDE.md`; Amp would otherwise only auto-read `CLAUDE.md` when `AGENTS.md` is absent ([`AGENTS.md:1-3`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/AGENTS.md#L1-L3)). That sentence is what #14 (`4e22070`) added.

Both files carry a **beads (bd)** quick-reference block ([`AGENTS.md:5-26`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/AGENTS.md#L5-L26), [`AGENTS.md:52-98`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/AGENTS.md#L52-L98)): issues live in a local Dolt database under `.beads/dolt/`, sync goes through `bd dolt push/pull` onto `refs/dolt/data`, and `.beads/issues.jsonl` is a passive export. The session-completion checklist requires filing follow-ups, running quality gates, updating issue status, `git pull --rebase && git push`, and verifying the remote is up to date.

Non-interactive shell rules (always `-f` / `-y` / `BatchMode=yes`) sit in [`AGENTS.md:28-50`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/AGENTS.md#L28-L50).

[`CLAUDE.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/CLAUDE.md) repeats the beads block and adds the **build and test gates** agents must run from the repo root: `cargo fmt --check`, `clippy -D warnings --locked` and `cargo test --locked` in `execution/`; `julia --project=. test/runtests.jl` in `brain/`; and `./test_integration.sh` ([`CLAUDE.md:54-69`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/CLAUDE.md#L54-L69)). It also has a short architecture overview. Its "Conventions & Patterns" section is still the template placeholder ([`CLAUDE.md:78-80`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/CLAUDE.md#L78-L80)).

## In-tree agent directories

- `.beads/` — beads metadata (`config.yaml`, `metadata.json`, `hooks/`, `README.md`). Present at tip.
- `.claude/` — Claude settings (`settings.json`). Present at tip.

Both are tracked. `.gitignore` excludes the beads database files (`.beads/*.db`, `.dolt/`, `.beads-credential-key`) ([`.gitignore:40-44`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/.gitignore#L40-L44)). Neither is product source.

## Pre-push checklist

[`docs/PRE_PUSH.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/PRE_PUSH.md) is a personal-remote checklist: ignore `.mimocode/`, keep `wire/fixtures/*.bin` tracked, no hard-coded vault paths or CURVE keys, no `execution/target/`, README states the repo is **not** under Limen-Neural, deps are git+rev only, and local `cargo test` + Julia unit tests have been run.

## Security model (agent-relevant)

[`docs/SECURITY.md`](https://github.com/rmems/Limen-Capital/blob/4e22070da50e50b2139b866b507cce028667317a/docs/SECURITY.md): the stack is research / ghost trading with a single-user, loopback-trust host. It does not do live capital, exchange API keys or multi-tenant hardening. CURVE is optional and incomplete (brain only). JSON IPC defaults are user-scoped; overrides must be `ipc://` plus an absolute path. Private reports go to GitHub Security Advisories for this repository.

---
*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: tip `4e22070`; `AGENTS.md`, `CLAUDE.md`, `docs/PRE_PUSH.md`, `docs/SECURITY.md`*
