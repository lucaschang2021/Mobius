# Möbius Roadmap

> Pre-alpha. The narrow Python Architecture Gate exists; the lightweight collaboration product and integrations are planned. Milestones are evidence-gated, not promised release dates.

**Product goal:** a small companion workspace with a Harness Capsule, evidence-backed Project Progress and cross-harness Agent Group Chat. Behind it: shared context, adaptive reasoning and rigorous engineering-change governance.

| Milestone | Deliverables | Exit evidence |
|---|---|---|
| A — Contract foundation | Harden contract validation, resolve relative imports, module graph, baseline snapshots, stable findings, architecture diff, baseline-no-regression | Reproduce reference project findings and preservation rules without executing target code |
| B — Governed execution | Persistent Change/event store, Codex native session adapter, Plan Gate, scope/permissions, validation manifests, progress projection | One end-to-end bounded Change; deterministic event replay and evidence-backed acceptance; no implicit merge |
| C — Lightweight collaboration | Capability registry, durable message routing, second verified harness, scoped context, quota observations, three-component companion UI | Real cross-harness message/reply, restart/retry, user pause, unknown/stale quota, evidence progress; project isolation |
| D — Adaptive reasoning | Rule-based effort policy, capability mapping, safe turn boundaries, budgets, audit, manual override | Supported effort change confirmed in runtime; fixed-vs-adaptive matched evaluation, quality/cost/latency report |
| E — Repository authority | Worktree/PR/CI mechanics, exact reviewed-head authorization, invalidation, controlled merge, hardening | New SHA invalidates previous approval; unauthorized merge denied in controlled paths; CI failure handled |
| F — Ecosystem & knowledge | Additional runtime adapters, optional Orca evaluation, ADR/debt history, Obsidian projection, API/MCP | Adapter conformance, scoped retrieval, real reference users and independent integrations |

A–B are prerequisites for honest progress and governed dispatch; C may prototype read-only UI and fake adapters alongside foundations. Repository/permission safety must precede any automated side-effecting integration that requires it; automated merge is not in the early collaboration MVP. D requires verified effort capabilities and reliable validation feedback; it can overlap E without enabling merge. No claim of universal cross-harness quota normalization.

## Current baseline

- TOML Architecture Contract loading and validation; static Python AST scanner.
- Deterministic forbidden-import-prefix, module-level mutable literal, direct top-level-call and file-length rules; structured report and thin CLI.
- Layered ports/adapters, tests and CI configuration.

Full architecture diff, graph resolution, live adapters, messaging, progress, UI, shared memory, adaptive reasoning and exact-SHA authorization are not yet complete.

## Reference acceptance

FinTerminal: adapter/entrypoint coupling, plugin side effects, hidden global state and initialization coupling.
FlowTracer: bootstrap, provider/fake boundaries, acquisition/intelligence growth.
Gallop: deterministic domain engines, event-journal authority, orchestration boundaries.
Paddock is a candidate real collaboration workflow, subject to user-approved scope, not a completed experiment.

## Non-goals

No replacement IDE, comprehensive Jira-like dashboard, unlimited autonomous swarm, generic production inference router or automatic release authority. No mandatory migration to Orca or another vendor. No elaborate GUI before the core experience is demonstrable. Keep the existing governance core and machine authority independent of the UI.

See [Implementation priorities](docs/27-IMPLEMENTATION-PRIORITIES.md), [Product & technical design](docs/30-LIGHTWEIGHT-COLLABORATION-DESIGN.md), and [Master Architecture](docs/20-MOBIUS-MASTER-ARCHITECTURE-v1.md).
