# Möbius System Boundaries

> Status: **Canonical scope boundary**

Möbius governs software-development change. It is deliberately not the universal control plane for all AI execution.

## 1. Möbius owns

- development-time architecture governance;
- repository-aware change planning;
- Architecture Contracts;
- Plan Gates and Architecture Gates;
- engineering evidence collection;
- repository/worktree/PR governance;
- coding-runtime adapters;
- durable project goals, priority revisions, task dependencies and interruption recovery;
- authorized cloud execution and remote project commands, independent of a user's device;
- task/context-aware allocation and quota-aware waiting, safe handoff and resumption;
- architecture-debt and ADR memory;
- exact-state review and merge authorization workflows;
- lightweight cross-harness session/message collaboration and shared project context;
- provider-specific quota observation and evidence-backed project progress projections;
- bounded development-time adaptive reasoning effort policy.

## 2. Möbius does not own

- frontier-model intelligence;
- generic production inference routing (development-time effort control within admitted Changes is in scope);
- organization-wide AI policy outside software development;
- computational-capital allocation across arbitrary workloads;
- cross-organization trust/transaction protocols;
- financial-domain logic;
- acquisition/monitoring product logic;
- learning/mastery domain logic.

## 3. Rasputin boundary

Rasputin is the broader runtime sovereign control and trust plane.

```text
Rasputin
  governs AI execution at runtime:
  authority / policy / computational capital / tools /
  verification / audit / inter-org trust

Möbius
  governs software change at development time:
  architecture / change contracts / evidence / repo /
  agent engineering workflows / merge authority
```

Rasputin remains independent and is not a runtime dependency of Möbius.

## 4. FlowTracer boundary

FlowTracer owns monitoring/acquisition product behavior. Möbius may govern how FlowTracer code evolves, but must not absorb FlowTracer business logic.

## 5. Gallop boundary

Gallop owns learning evidence, progression, mentorship, and mastery logic. Möbius protects Gallop architecture but cannot become the learning engine.

## 6. FinTerminal boundary

FinTerminal owns financial application behavior. Möbius can detect architecture debt and coordinate refactoring without becoming the financial application kernel.

## 7. Execution-runtime boundary

Codex, Claude Code, Astra, Hermes, and future coding agents are execution runtimes.

They may:

- inspect code;
- propose plans;
- implement admitted changes;
- run validations;
- report evidence.

They may not implicitly:

- rewrite Architecture Contracts;
- waive violations they introduced;
- redefine merge/release authority;
- convert passing tests into architecture approval.

## 8. Product identity

Möbius should be described as:

> **The Always-On Project Runtime: persistent, governed cross-harness software engineering.**

not as:

- a multi-agent swarm;
- a Codex thread manager;
- an autonomous software factory;
- a generic model router;
- a replacement for Git/CI/IDEs.

Project continuity is the product definition; multi-agent communication and lightweight management are interaction surfaces. No mandatory hosted service, unlimited inference, provider credential bypass or promise of uninterrupted execution. Orca may be evaluated as an optional execution backend; T3 Code is UX inspiration. Neither is a required dependency or an implemented integration. The three default surfaces and their technical boundaries are defined in [30](30-LIGHTWEIGHT-COLLABORATION-DESIGN.md).
