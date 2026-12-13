# Möbius — Always-On Project Runtime

> Product definition: 2026-12-13. Target design, not shipped capability. This document supersedes the earlier local-first product positioning; the existing six-plane architecture, Change model, Architecture Contract and exact-SHA authority remain in force.

**The project stays online, not a particular agent or chat window.**

Möbius is a cloud-capable collaboration system that keeps software projects progressing across devices, harnesses and quota windows. Users direct the project from a phone or computer, even when their own computer is off. Continuous availability of project state and scheduling does not imply continuous inference: authorized execution requires an available executor, budget and satisfied dependencies.

## 1. Product definition

- Direct the project, not individual agents. A user command such as "verify event cancellation first; pause aesthetics" updates project priority and affected tasks. The user determines goals, acceptance criteria and important approvals; agents choose implementation within admitted authority.
- Allocate by task, context coupling, dependencies, capability and available quota, not permanent job titles. Keep tightly coupled work together; parallelize independent work; hand off or independently verify at clear acceptance boundaries. Single-agent execution is valid.
- Adapt reasoning effort per supported harness at safe boundaries. Use deterministic checks or low effort for routine work; escalate on concrete difficult blockers within a task budget. Missing logs or unavailable credentials mean wait, not more inference. Unsupported effort control uses the native default.
- Preserve project progress across agent replacement, device shutdown and quota exhaustion. Persist goals, task dependencies, commits, evidence and blockers, not entire chat histories. Continue independent eligible work, hand off safely where possible, or wait for recovery. Show the real reason when no executor or quota is available.

The capsule, chat, progress bar and targeted @mentions are optional observation/control mechanisms. The core is project continuity with minimal human intervention.

## 2. Minimal execution contract (proposed)

Keep the existing six planes. No new governance plane, mandatory manager model or Rasputin dependency.

- **Project state:** project ID, goal and priority/scope revision, admitted Change/task dependencies, acceptance criteria, budget policy, evidence references and blockers. Persist versioned events and recoverable snapshots outside a native chat.
- **Commands:** authenticated project-scoped commands, unique command ID, expected revision, priority/pause or approval action. Idempotent application, audit trail and conflict response; consequential scope/contract changes require existing admission/authority. Do not blindly interrupt in-flight work.
- **Attempts:** task/Change ID, revision, runtime and session binding, workspace/base SHA, lease/heartbeat, checkpoint and result/evidence references. Runtime dispatch remains capability-declared. Fence stale attempts from committing accepted state; reconcile actual repository/external effects before retrying. No exactly-once external effect guarantee.
- **Task states:** ready, running, validating, waiting, blocked, paused, accepted, cancelled (projections, not replacements for Change lifecycle). Record a waiting reason and next eligible check/event, including quota reset when observed, missing evidence, unavailable executor or approval. Restart replays durable state, reconciles attempts and resumes eligible work only.
- **Handoff:** persist minimal relevant context, current commit/worktree, changed files, tests, evidence, remaining acceptance criteria and known blockers. Reassign only after safe reconciliation and authority checks. If safe takeover is impossible, wait; unrelated tasks may continue.
- **Allocation:** dependency eligibility and authorization are hard constraints. Prefer existing context for tightly coupled work, otherwise select an available compatible executor by capability, context transfer cost, budget and load. Use deterministic routing, bounded @ exchanges and rule-based effort as the first baseline; no claim of optimality.
- **Safety:** isolate project workspaces, protect secrets, use provider-supported authentication, least privilege and explicit cloud execution authorization. Preserve repository/architecture gates and reviewed-SHA merge rules. No silent provider switch, budget overrun, secret copying or approval bypass. A local executor cannot run while its machine is off.

## 3. Deployment and user experience

A durable cloud-capable state store and scheduler plus two verified remote/cloud-callable harness adapters are the first target; a phone or computer is a command/read client, not the required execution host. A local executor is optional. Verify actual provider access terms, cloud support, quota observability, effort control and resumability before making integration claims. Hosted versus self-hosted topology, technology stack, pricing and operating model remain undecided. No guaranteed zero hosting or inference cost.

Show verified accepted progress, active work, waits and important approvals. Fold routine exchanges; expose supporting evidence on demand. Users can pause or reprioritize the project at supported safe boundaries. No new heavyweight dashboard.

## 4. First proof: Paddock

One real project, two verified cloud-callable harnesses, one authenticated mobile command entry. Use an authorized isolated repository/workspace and real event evidence; do not perform unauthorized production mutations or bookings.

1. Harness A repairs Muse delivery and produces a real event receipt with a stable event ID.
2. Harness B independently verifies the same event ID in the iOS Discover card, comparing event information and official booking status to sourced evidence. If the iOS test environment or evidence is unavailable, report the blocker rather than fabricate a result.
3. Mid-run simulate an executor becoming unavailable and turn off the personal Windows computer. Verify independent eligible work continues from cloud execution; prove safe handoff or explicit waiting, not duplicated unsafe execution.
4. From a phone change project priority to "verify cancellation sync first; pause aesthetics." Verify the durable priority revision, safe task transitions and acknowledgement; affected work pauses/reorders without silently discarding valid evidence.
5. Simulate quota recovery; confirm eligible work resumes from durable state with valid evidence and bounded retries. If no runtime can proceed, show an explicit wait. Complete agreed acceptance checks and retain receipts, commits, tests and the independent validation result.

Compare matched fixed-role allocation with context-aware dynamic allocation using equivalent task scope, harness/model versions, acceptance criteria and starting repository state where practical. Record final delivery correctness, duplicated/repeated work, human intervention count, review time, wall time and observed provider-specific usage if available. Distinguish unobservable usage; do not normalize incompatible quotas or claim cost savings without evidence. Preserve failures and experimental limitations. This is a planned experiment, not completed work.

## 5. Non-goals and current truth

No permanent frontend/backend Agent assignments, forced swarm, extra always-running coordinator model, universal production inference router, Rasputin integration, automatic release authority or guaranteed uninterrupted inference. Keep the product and UI lightweight. The current repository implements a narrow static Python Architecture Gate; cloud runtime, mobile commands, recovery, adapters and the Paddock experiment are future deliverables.

See [Master Architecture](20-MOBIUS-MASTER-ARCHITECTURE-v1.md), [Cross-plane contract](22-MOBIUS-CROSS-PLANE-CONTRACT.md), [Collaboration design](30-LIGHTWEIGHT-COLLABORATION-DESIGN.md) and [Roadmap](../ROADMAP.md).
