# Möbius

**The Always-On Project Runtime.**

Your computer sleeps. Your project doesn't have to.

Möbius is a cloud-capable collaboration system designed to keep software projects moving across coding harnesses, devices, sessions and quota windows. Direct the project from your phone or computer; authorized cloud executors can continue when your personal computer is off. **The project stays online, not a particular agent or chat window.**

[简体中文](README.zh-CN.md) · [Always-on project runtime](docs/31-ALWAYS-ON-PROJECT-RUNTIME.md) · [Collaboration design](docs/30-LIGHTWEIGHT-COLLABORATION-DESIGN.md) · [Architecture](docs/20-MOBIUS-MASTER-ARCHITECTURE-v1.md) · [Roadmap](ROADMAP.md) · [MIT](LICENSE)

> **Pre-alpha.** The repository currently implements a narrow Python Architecture Gate. Cloud execution, durable project state, mobile commands, multi-harness collaboration, quota-aware recovery and adaptive reasoning are planned, not shipped. Always-on means durable availability and eligible execution, not guaranteed uninterrupted inference.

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
  Direct your project…                          @  Send
```

*Concept mockup; sample messages, percentages and integrations are illustrative.*

- **Harness Capsule** — a compact view of each connected harness's reported usage, remaining quota and availability, with source, freshness and unknown states.
- **Project Progress** — one evidence-backed progress bar for the selected scope. Expand only when you need tasks, blockers or acceptance evidence.
- **Agent Group Chat** — a familiar group conversation where agents in different native harnesses can exchange messages, ask for help, delegate bounded work and request review. You can intervene or pause at any time.

No replacement IDE. No giant project-management dashboard. Keep using the coding tools you already like.

## How it works

1. **Direct the project, not each agent.** Say "verify event cancellation first; pause aesthetics." Update the project's priority revision and affected work at safe boundaries. You set goals, acceptance criteria and consequential approvals; agents choose implementation within admitted scope.
2. **Allocate by task and context, not job title.** Keep tightly coupled work with one agent. Parallelize independent tasks and use another harness for a bounded handoff or independent verification when beneficial. Select by dependencies, context, capability, availability and budget; do not claim globally optimal allocation.
3. **Adapt reasoning effort.** Use deterministic checks or low effort for routine work; escalate at a concrete blocker within the task budget. Wait for missing logs instead of guessing with more compute. Map each harness's supported settings separately; otherwise use its native default.
4. **Preserve progress across interruption.** Persist goals, dependencies, commits, test evidence and blockers outside individual chats. If a harness hits its quota, continue independent eligible work; hand off only when safe, otherwise wait and resume after verified availability. If no executor or budget is available, show the actual waiting reason.

Targeted `@mentions` remain an optional collaboration mechanism, not a reason to wake every agent. No resident manager model, mandatory Rasputin dependency or extra control plane. The capsule, chat and progress strip are views and intervention surfaces, not the product's core.

## First proof: Paddock

One real project, two verified cloud-callable harnesses, one mobile command entry point. Have one harness repair Muse event delivery and produce a real event receipt; have the other independently verify the iOS Discover card's event data and official booking status using the same event ID. Simulate executor unavailability, turn off the Windows client, then reprioritize cancellation-sync verification from a phone.

Compare against fixed-role allocation using matched tasks and acceptance criteria: correct delivery, duplicated work, human interventions, and observed resource use where available. This is a planned experiment, not a completed result. See the [runtime design and acceptance plan](docs/31-ALWAYS-ON-PROJECT-RUNTIME.md).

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
| Lightweight collaboration | Two cloud-capable runtimes, durable project state, mobile reprioritization, safe resume and thin UI |
| Adaptive reasoning | Context-aware allocation, capability-aware effort, budgets and Paddock comparison |
| Repository governance | CI/PR integration, exact-SHA authority, audit and safe expansion |

See the [roadmap](ROADMAP.md) for dependencies and release criteria; the [documentation index](docs/INDEX.md) separates the implemented baseline from target architecture.

## Product principles

Lightweight first. Keep native workflows. Automate the mechanics, not authority. Reveal detail on demand. Show only evidence-backed progress and honestly sourced quota. Do not make a feature increase default interaction burden without a demonstrated user benefit.

## License

[MIT](LICENSE).
