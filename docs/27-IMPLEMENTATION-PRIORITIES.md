# Möbius Implementation Priorities

> Status: **Execution priorities for lightweight collaboration**

Preserve the deterministic governance foundation while prioritizing a small usable collaboration experience. Read-only UI and fake adapter prototyping may overlap the foundation; do not claim live capability until proven. The [Roadmap](../ROADMAP.md) defines milestone exit evidence.

## P0 — Architecture Contract MVP

### Implemented baseline

The self-governed repository baseline now proves an initial slice:

- TOML Architecture Contract loading;
- explicit domain / ports / application / infrastructure / adapters / bootstrap boundaries;
- static Python AST repository scanning without importing target code;
- import collection;
- mutable module-global detection for list/dict/set literals;
- direct top-level call detection;
- file line-count evidence;
- deterministic dependency/state/side-effect/complexity rule evaluation;
- structured PASS/FIX/BLOCK report;
- thin CLI;
- dependency injection through ports and a single composition root;
- isolated tests;
- CI self Architecture Gate.

This is an implementation baseline, not P0 completion.

### Remaining P0 work

1. explicit contract schema/type validation with deterministic configuration errors;
2. repository/module graph model rather than a flat import list;
3. architecture baseline snapshot persistence/serialization;
4. richer dependency resolution, including relative imports and package ownership;
5. rule provenance and stable finding identifiers;
6. baseline-no-regression classification for legacy repositories;
7. reference-project fixtures/policies for FinTerminal, FlowTracer, and Gallop;
8. reproducible acceptance runs against those three repositories.

P0 exits only when those acceptance runs reproduce the known architecture findings and preservation rules without executing target application code.

## P1 — Architecture Diff

Add before/after comparison for:

- dependency edges;
- mutable globals;
- import-time side effects;
- module/file growth;
- public interfaces;
- test isolation signals.

Legacy repositories must support `existing / introduced / resolved` finding classes.

## P2 — Governed Codex execution

Reuse the existing Codex integration work, but bind dispatch to a governed Change:

```text
Change Contract
-> Plan Gate
-> CodexRuntime
-> execution evidence
-> Architecture Diff
-> review
```

The previous persistent-thread work remains useful here.

## P3 — Lightweight collaboration

Persist scoped sessions/messages and Change events; prove two native harnesses with bounded bidirectional communication and visible delivery failure. Add the three compact UI components, honest quota observations, accepted progress projection and minimal scoped shared context. Codex first; choose the second harness by verified capability. Use fake ports before live integration.

## P4 — Adaptive reasoning

Implement deterministic effort policy, capability negotiation, user override, budgets and safe turn-boundary adjustments. Run matched fixed/adaptive comparisons. Do not claim savings or cross-provider compute equivalence in advance.

## P5 — Repository governance

Add worktrees, PRs, CI observation, exact-SHA authorization, and controlled merge mechanics. Establish required safety boundaries before dispatch/integration; do not enable automated merge until authority is implemented and verified.

## P6 — Ecosystem and knowledge

Expand native runtimes and evaluate optional Orca backend; add ADR/debt/history extraction and Obsidian projection after authoritative state is stable.

## Explicit non-priority

Do not prioritize early:

- heavyweight graphical dashboard (the three-component companion UI is in scope);
- large autonomous swarm;
- generic model router;
- autonomous release authority;
- broad project-management suite.

The first product proof is simple:

> Möbius can make heterogeneous native agents collaborate in one small workspace, expose trustworthy resource/progress state, and detect architectural regressions without sacrificing explicit authority.
