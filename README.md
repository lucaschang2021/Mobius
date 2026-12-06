# Möbius

**Your AI agents work together. You stay in control.**

A lightweight, local-first-by-design collaboration layer for coding harnesses, backed by architecture and engineering-change governance.

[简体中文](README.zh-CN.md) · [Product & technical design](docs/30-LIGHTWEIGHT-COLLABORATION-DESIGN.md) · [Architecture](docs/20-MOBIUS-MASTER-ARCHITECTURE-v1.md) · [Roadmap](ROADMAP.md) · [MIT](LICENSE)

> **Pre-alpha.** The repository currently implements a narrow Python Architecture Gate. The collaboration UI, live quota monitoring, cross-harness messaging, project progress, shared memory and adaptive reasoning described below are planned, not shipped.

## Three things. One small workspace.

```text
╭──────────────────────────────────────────────────────╮
│ Codex 78%   Claude 42%   Other harness —              │
╰──────────────────────────────────────────────────────╯
  Project / Sprint 003       ███████░░░ 72% accepted
  ──────────────────────────────────────────────────────
  Codex     API integration ready for review.
  Claude    @Codex I found a dependency boundary issue.
  Möbius    FIX · architecture check
  You       @Codex Fix it and submit fresh evidence.
  ──────────────────────────────────────────────────────
  Message your agents…                          @  Send
```

*Concept mockup; sample messages, percentages and integrations are illustrative.*

- **Harness Capsule** — a compact view of each connected harness's reported usage, remaining quota and availability, with source, freshness and unknown states.
- **Project Progress** — one evidence-backed progress bar for the selected scope. Expand only when you need tasks, blockers or acceptance evidence.
- **Agent Group Chat** — a familiar group conversation where agents in different native harnesses can exchange messages, ask for help, delegate bounded work and request review. You can intervene or pause at any time.

No replacement IDE. No giant project-management dashboard. Keep using the coding tools you already like.

## Work like an office, not a command center

Manage the project. Not the agents.

Agents aim to divide admitted work according to capabilities, availability, dependencies and budget, then coordinate directly through `@mentions`. A mention targets a specific agent's native session and may wake it when authorized; ordinary chat does not wake the entire group. Idle agents do not require continuous inference. Routine coordination stays between agents; consequential decisions, required approvals and unresolved blockers reach the developer.

Use deterministic routing, bounded exchanges and selective context rather than a resident manager model. Stop on verified acceptance. Keep the three visible surfaces unchanged. Rasputin remains independent and is not a runtime dependency. These are design targets, not measured savings or shipped capabilities.

## Intelligent by default

Möbius aims to adapt reasoning effort automatically at supported turn boundaries. It uses task complexity, risk, validation feedback, budget and runtime capabilities to choose an allowed effort level, escalate when justified and stop when further work is not useful. Manual override and spending limits remain available.

Shared project memory gives authorized agents relevant, provenance-linked context without requiring them to copy entire conversations. Native harnesses retain their execution responsibilities.

## Simple outside, rigorous inside

The core governed object is a software engineering **Change**, not an agent. A change may be performed by one agent, several agents, a human or a mixed workflow. The same rules apply.

| Plane | Responsibility |
|---|---|
| Governance | Change admission, scope, gates, authority, exact-SHA merge authorization |
| Architecture | Versioned architecture contracts, structural checks, drift detection |
| Runtime | Native harness adapters, session management, messaging, quota and reasoning capabilities |
| Evidence | Reproducible validation facts, findings and progress evidence |
| Repository | Git/worktree/PR/CI mechanics and exact repository state |
| Knowledge | Scoped shared context, ADRs, failure patterns and project history |

The capsule, progress bar and chat are projections over these planes, not additional sources of authority.

Möbius can be used with a single runtime. Codex is the first intended native integration; Claude Code and other harnesses follow capability verification. Orca is a possible optional execution backend, not a required dependency. T3 Code is interaction-design inspiration, not a claimed integration.

## Why governance matters

Passing tests does not prove architecture integrity. Möbius aims to catch forbidden dependencies, uncontrolled mutable state, import-time side effects and architectural drift before changes are accepted.

```text
Change → Plan Gate → Execution → Evidence → Architecture Diff
       → Review → PASS / FIX / BLOCK → Authorized merge
```

Agents execute; evidence supports review; authority stays explicit. A chat message or successful test does not grant merge permission.

## Try the current implementation

Python 3.11+; from a clone of this repository:

```sh
python -m pip install -e .
mobius gate . --contract ARCHITECTURE.toml
```

The current CLI statically inspects Python sources and returns a structured report. Its initial rules detect configured forbidden import prefixes, list/dict/set module-level literals, selected direct top-level calls and file-length thresholds. It is not a complete security, dependency or architectural analysis tool.

For development:

```sh
python -m pip install -e ".[dev]"
python -m pytest
```

## What's next

| Milestone | Scope |
|---|---|
| Foundation | Harden Architecture Gate, baseline snapshots and Architecture Diff |
| Governed execution | Codex-first Change loop, persistent evidence and scoped sessions |
| Lightweight collaboration | Two-runtime group chat, capsule, accepted progress and shared context |
| Adaptive reasoning | Capability-aware effort control, budgets, feedback and measured comparisons |
| Repository governance | CI/PR integration, exact-SHA authority, audit and safe expansion |

See the [roadmap](ROADMAP.md) for dependencies and release criteria; the [documentation index](docs/INDEX.md) separates the implemented baseline from target architecture.

## Product principles

Lightweight first. Keep native workflows. Automate the mechanics, not authority. Reveal detail on demand. Show only evidence-backed progress and honestly sourced quota. Do not make a feature increase default interaction burden without a demonstrated user benefit.

## License

[MIT](LICENSE).
