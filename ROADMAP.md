# Möbius Roadmap

> Pre-alpha. The narrow Python Architecture Gate exists; the always-on project runtime, cloud execution and integrations are planned. Milestones are evidence-gated, not promised release dates.

**Product goal:** keep an admitted software project progressing across devices, harnesses, interruptions and quota windows. A small command/observation surface exposes the durable project state. See [Always-on project runtime](docs/31-ALWAYS-ON-PROJECT-RUNTIME.md).

| Milestone | Deliverables | Exit evidence |
|---|---|---|
| A — Contract foundation | Harden contract validation, resolve relative imports, module graph, baseline snapshots, stable findings, architecture diff, baseline-no-regression | Reproduce reference project findings and preservation rules without executing target code |
| B — Governed execution | Persistent Change/event store, Codex native session adapter, Plan Gate, scope/permissions, validation manifests, progress projection | One end-to-end bounded Change; deterministic event replay and evidence-backed acceptance; no implicit merge |
| C — Always-on project runtime | Durable project goal/priority revisions, task dependencies, leases/checkpoints, two verified cloud-callable harnesses, authenticated mobile command, quota wait/resume, thin UI | Paddock end-to-end proof: Windows off, executor unavailable, mobile reprioritization, safe handoff or wait, verified resume, real evidence and project isolation |
| D — Context-aware allocation & effort | Task/context-based allocation, rule-based effort policy, capability mapping, safe turn boundaries, budgets, audit, manual override | Supported effort change confirmed in runtime; Paddock fixed-role vs dynamic allocation comparison; report correctness, duplicate work, human intervention, observed usage and latency |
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
Paddock is the first planned real collaboration proof, not a completed experiment. One executor repairs Muse delivery and produces an event receipt; the other independently verifies the same event ID in iOS Discover and official booking status. Simulate unavailability, turn off Windows and reprioritize cancellation-sync verification from a phone. See the [acceptance plan](docs/31-ALWAYS-ON-PROJECT-RUNTIME.md).

## Non-goals

No replacement IDE, comprehensive Jira-like dashboard, unlimited autonomous swarm, generic production inference router or automatic release authority. No mandatory migration to Orca or another vendor. No elaborate GUI before the core experience is demonstrable. Keep the existing governance core and machine authority independent of the UI.

See [Implementation priorities](docs/27-IMPLEMENTATION-PRIORITIES.md), [Product & technical design](docs/30-LIGHTWEIGHT-COLLABORATION-DESIGN.md), and [Master Architecture](docs/20-MOBIUS-MASTER-ARCHITECTURE-v1.md).
