# Möbius Terminology

Use these terms consistently across future documentation and implementation.

- **Change** — the primary governed unit of software evolution.
- **Architecture Contract** — versioned machine-readable architecture policy for a project.
- **Change Contract** — bounded authorization for one engineering Change.
- **Plan Gate** — pre-execution architecture/policy check.
- **Architecture Gate** — post-change structural governance check.
- **Architecture Diff** — structured before/after architectural delta.
- **Evidence** — reproducible facts from repository, tests, CI, runtime, and scanners.
- **Finding** — policy interpretation of evidence.
- **Controller / Governance Authority** — entity authorized to admit stages, approve exceptions, and authorize merge.
- **EngineeringRuntime** — Codex, Claude Code, Astra, Hermes, human, or another execution runtime.
- **Execution Strategy** — single-agent, multi-agent, human, or mixed execution topology.
- **Architecture Exception** — explicit approved deviation from the current contract.
- **Exact-SHA Authorization** — merge authority bound to the exact reviewed repository state.

- **Harness Capsule** — compact projection of provider-specific, sourced quota/availability observations.
- **Agent Group Chat** — scoped bidirectional native-session communication and human intervention surface.
- **Project Progress** — acceptance-weighted projection of a versioned project scope.
- **Adaptive Reasoning Scheduler** — capability-aware, budget-bounded next-turn effort policy.
- **Shared Memory** — scoped, provenance-linked shared project context owned by Knowledge.
- **Capability Declaration** — supported runtime actions, semantics and limitations, not inferred equivalence.

Use always-on project runtime as the user-facing product description and engineering-change governance as its authority foundation. Project is the durable product subject; Change remains the governed engineering object. Avoid **multi-agent orchestrator**, **Codex thread manager**, or **autonomous software factory** as the sole product definition.

- **Project** — durable goals, priority/scope revisions, dependencies, evidence and blockers independent of a specific agent or device.
- **Execution Attempt** — a bounded, leased dispatch of an admitted task to a verified runtime, with revision and evidence binding.
- **Waiting** — explicit non-executing state with a blocker and recovery condition, not failed or falsely running.
- **Context-aware allocation** — task-driven selection that accounts for context coupling, dependencies, capability, availability and budget rather than fixed roles.
