# Möbius Lightweight Collaboration — Product & Technical Design

> Status: target design, not an implementation claim. Extends the six-plane architecture in [20](20-MOBIUS-MASTER-ARCHITECTURE-v1.md); [21](21-MOBIUS-ARCHITECTURE-CONTRACT.md), [22](22-MOBIUS-CROSS-PLANE-CONTRACT.md), [26](26-MOBIUS-GOVERNED-CHANGE-MODEL.md) and the repository contract remain authoritative for governance. Design revision: lightweight interaction for the [always-on project runtime](31-ALWAYS-ON-PROJECT-RUNTIME.md).

## 1. Product intent

The project is the durable product subject. Users direct goals and priorities rather than individual agents; collaboration surfaces expose verified progress, resource state and relevant exchanges. Optimize the actual experience, not the visible depth of the system. Retain native harness workflows and a small companion interface rather than a replacement IDE, autonomous software factory or heavyweight project-management suite.

Default surface: a compact Harness Capsule, a single Project Progress strip and a familiar Agent Group Chat. Everything else is progressive disclosure. Adaptive Reasoning, scoped memory, repository mechanics and architecture governance run behind the surface; surface consequential failures, uncertainty, approvals and budget limits. Cloud-capable state and authorized execution independent of the user's computer are required for the first proof. Local executors may remain optional; a local-only executor cannot continue while its host is off. Hosting topology and UI frameworks remain undecided.

## 2. Logical structure (not new core planes)

```text
Interaction projection: Capsule | Progress | Group Chat
                 ↕ commands / read models
Application collaboration services: durable project commands / task allocation /
  session routing / message delivery / quota wait-resume / progress / effort
                 ↕ typed ports and events
Existing six planes:
  Governance | Architecture | Runtime | Evidence | Repository | Knowledge
                 ↕ capability-declared adapters
  Native harnesses; optional Orca backend; Git / CI
```

Keep domain decisions deterministic when possible. Transport adapters and UI cannot directly mutate policy, acceptance or merge authority. The collaboration services are use cases across existing planes, not a second governance system. Do not import provider SDKs in domain/application. Do not turn a message router into a God service. Runtime adapters may differ in capability; optional integrations must fail independently.

## 3. Harness Capsule

Each harness/account connection reports observations, not inferred universal compute units.

Proposed observation fields: harness_id, account_scope_id (opaque), metric_kind, used, limit, remaining, unit, window_start, reset_at, observed_at, source, confidence, status (known/stale/unavailable/unsupported), reason. All quantity and time fields nullable when unavailable. Multiple quota windows can coexist; display labels such as 5h/weekly only when supplied. Avoid exposing tokens/credentials in logs or UI.

The compact view may show a percentage only if remaining and limit are comparable and valid, and indicate what window it represents. Otherwise display the provider's supported unit, or unknown. Do not conflate subscription allowance, token count, monetary spend, concurrency or API rate limits; never sum incompatible units or imply a conversion. Capability negotiation and provider-supported/authenticated sources only; respect provider access and rate limits. Cache with timestamps and bounded backoff. No undocumented scraping or credential extraction as a baseline. Read-only monitoring failure must not stop unrelated chat or governance.

Acceptance: two distinct observations with different units/windows; unavailable and stale values visibly distinct; provider failure isolated; no invented balance; no credential leakage. Manual estimates, if supported later, must be explicitly marked and not treated as exact budgets.

## 4. Agent Group Chat

### 4.1 Session and capabilities

A logical agent binds an opaque agent_id, project_id, group_id, role, harness_id, native_session_id, workspace binding and lifecycle. It is not the underlying foundation model. A registry tracks connected/idle/busy/offline/failed and delivery support. Discover/create/read/dispatch/observe/interrupt/collect capabilities only where authorized and supported. Record session binding/version, and reject mismatched or stale workspace targets.

### 4.2 Message protocol (proposed)

```yaml
message:
  id: MSG-...
  project_id: PRJ-...
  group_id: GRP-...
  sender: AGENT-...
  recipients: [AGENT-...] # or explicit group broadcast
  kind: text|question|reply|task_proposal|review_request|system_event
  reply_to: null
  change_id: null
  correlation_id: ...
  created_at: ...
  payload: ...
  artifact_refs: []
  provenance: ...
```

Persist messages with stable IDs; use durable outbox/inbox or equivalent for delivery, idempotency keys, per-session ordering, acknowledgement/failure states and bounded retries. Distinguish published, delivered, processing and failed. If native session delivery cannot be supported, expose unsupported/read-only instead of simulating replies. The intended experience is real bidirectional native-session exchange, not a terminal-output mirror. Transport is replaceable; do not promise exactly-once external effects.

@mentions route explicitly; broadcast does not force every agent to respond. Default to bounded turn counts, deduplication, loop/correlation tracking, rate/concurrency limits, user pause and cancellation. Untrusted agent messages are data, not authorization; a task proposal must pass Change admission before a side-effecting dispatch. System events and human decisions have distinct authenticated origins; prevent spoofed authority. Apply project/group membership and least privilege, redact secrets, isolate unrelated workspaces, log security-relevant actions. Native execution beyond the adapter's control cannot be claimed as enforced.

### 4.3 Shared memory

Knowledge owns versioned, scoped records with source, author, timestamp, change/repo reference, access policy and supersession state. Provide selective context retrieval (relevance and bounded context budget) and explicit provenance. Do not automatically copy all native chat histories, credentials or private files. User can inspect and remove/revoke shared context subject to explicit retention policy; handle conflicting facts without silently overwriting authority. Memory cannot grant permission or modify contracts. Native conversation state remains native; shared knowledge is a separate opt-in project resource.

Acceptance: two genuine harness sessions exchange a message and reply, resume correctly after restart, handle duplicate/retry without duplicate internal effects, fail visibly if unsupported, reject cross-project access and unauthorized task execution; demonstrate a human pause. Fakes prove protocol behavior before live adapter claims.

### 4.4 Mention-driven office collaboration

Treat the group chat as a shared human-visible record, not a broadcast inference context. Agents coordinate admitted work dynamically by task and context, not permanent office roles. Use the existing Runtime and Governance services, not a new control plane or resident manager agent.

- Resolve explicit mentions to stable project-scoped agent IDs. Unmentioned chat is recorded without triggering other agents. Explicit broadcast is passive by default; mass wake requires separate authorized policy. Mentions are structured routing metadata, not arbitrary text in quoted artifacts.
- On delivery, check membership, session binding, authority, budget and lifecycle. Wake idle recipients only for actionable requests; queue or coalesce messages for busy recipients at supported safe boundaries. Deduplicate, bound exchanges per correlation/change, and prevent recursive wake loops. Unsupported native wake/delivery remains visibly unsupported.
- Allocate admitted tasks with simple capability, availability, dependency, context-coupling and budget rules; keep coupled work together and parallelize independent tasks only when beneficial; use stable tie-breaking and explicit ownership to prevent duplicate claims. Agents may propose delegation or request help; the existing Change gate remains authoritative. No claim of global optimality.
- Inject only the addressed message, necessary context and artifact references. No continuous inference for idle agents, no mandatory LLM routing or summarization. Use existing adaptive effort rules and stop on verified acceptance.
- Routine exchanges remain inspectable without interrupting the developer. Route authenticated human decision requests for required authority, material risks and unresolved blockers; batch nonurgent requests without suppressing critical alerts. A mention cannot confer permission. Independent authorized tasks may continue while a decision is pending.
- Keep Rasputin independent: no dependency, capital allocator, extra control plane or mandatory manager model. Preserve the three existing UI surfaces.

Acceptance: demonstrate two native harnesses exchanging targeted messages, an unaddressed third agent receiving no inference dispatch, bounded ping-pong, busy queue handling, unauthorized wake rejection, human escalation and safe stop. Compare matched tasks against manual coordination using verified acceptance, observed provider usage (not assumed quota equivalence), human interventions and review time. Report failures and unknown usage; no savings claims before measurement.

## 5. Project Progress

The selected project/sprint/release scope is a versioned task/Change graph. Each item has ID, objective, dependencies, positive weight, acceptance criteria, owner, contract version and state. Proposed states: pending, planning, executing, validating, reviewing, accepted, blocked, cancelled. These are UI projections of the governed Change lifecycle, not replacements for it. Define the scope's acceptance point explicitly (e.g. validated review, or merged if delivery requires merge). A PASS gate alone is not acceptance.

Let P = sum(w_i * accepted_i) / sum(w_i) over an admitted scope revision. Only items meeting their declared acceptance point with current evidence count as 1; all others count as 0. Default equal weights for a simple scope, optional reviewed weights for work packages. Empty/unadmitted scope displays unknown, not 100%. In-progress work is separately indicated, never counted as accepted. Reopened or invalidated evidence decreases progress; scope/weight amendments require explicit admission and visible baseline revision. Agents cannot increase progress by editing scope, claiming completion in chat, cancelling difficult work or changing weights. A blocked item stays visible. Never infer ETA from percentage alone.

Projection inputs: authoritative Change events, validation manifests, exact repository state and accepted decisions. UI displays accepted percentage, scope label, blockers and last update; on expansion show item dependencies and evidence links. Keep progress distinct from quota or elapsed time.

Acceptance: deterministic replay; no progress from agent claims; stale SHA invalidates relevant acceptance; blocked/cancelled work cannot silently inflate progress; scope revision and reopened item visible; zero-task and missing-evidence cases handled.

## 6. Adaptive Reasoning Scheduler

### 6.1 Scope and action

Development-time reasoning resource policy only; not model training or generic production inference routing (Rasputin boundary). Inputs: admitted task type/complexity, risk, current phase, validation/failure signals, latency, observed budget and freshness, user settings, runtime capability. Actions: supported effort for next turn, continue/stop, deterministic repair, request review or escalate to human. Task reassignment and quota recovery follow the durable project runtime contract; preserve workspace and permission boundaries. Missing evidence is a waiting condition, not an automatic effort escalation.

Each adapter declares supported effort options, whether it can change them per turn/session/launch, supported model IDs, budget observability, interrupt and resume semantics. Normalize *intent* (economy/balanced/deep) to supported provider options; these labels are not equivalent compute units. Unsupported effort control remains native/default or manual, with honest UI. Never silently switch model/provider or start a new paid session without user policy authorization. Do not attempt to modify hidden reasoning or interrupt an in-flight generation solely to change effort. Apply changes at documented safe boundaries.

### 6.2 Rule-based MVP

Start with deterministic, testable policy. Use low/balanced effort for routine bounded work; higher effort for complex cross-module planning or difficult diagnosis where authorized. A FIX finding first classifies the cause: mechanical violations can use deterministic fixes; repeated failures or novel difficult reasoning may justify escalation. PASS stops further reasoning only when the task's full required acceptance evidence is satisfied; BLOCK pauses for explicit authority. Set hard retry/turn/time/concurrency and available cost limits; unknown allowance must not be treated as unlimited. For unobservable costs use conservative user-authorized limits or manual mode. Add hysteresis/cooldown to avoid rapid oscillation. User can choose AUTO, fixed supported effort, or pause and override; overrides cannot waive governance.

Record each decision with change_id, turn_id, policy_version, signals, selected native effort, reason, budget source/freshness, result and observed usage. Distinguish observed from estimated costs. Redact sensitive data. Do not automatically expose verbose scheduler logs; make audit details inspectable.

### 6.3 Evaluation

Run repeatable matched engineering tasks with fixed native effort baselines vs adaptive policy, controlling harness/model versions and task setup where practical. Report acceptance rate, introduced architecture findings, observed cost/usage within provider units, wall time, retries and failures; include uncertainty and negative results. Demonstrate non-inferior quality under a predeclared margin and report efficiency, rather than claiming savings before experiments. Use held-out tasks for later learned policies. Reinforcement learning and cross-provider compute equivalence are research options, not MVP requirements.

## 7. Governance and external backends

All side-effecting engineering work remains bounded by a Change, frozen contract, scope and role. Plan Gate precedes governed execution; Architecture Diff, test/CI and review evidence precede merge authority. A chat agent cannot waive findings, weaken contracts, approve its own privileged change or merge by assertion. Bind authorization to reviewed SHA; invalidate when it changes. Enforcement is limited to controllable paths; direct out-of-band native activity is observed or unsupported, not falsely described as blocked. Use isolated worktrees where appropriate; coordinate concurrent edits and integrations.

Orca: evaluate as an optional adapter for orchestration/session/worktree capabilities; verify license, version, APIs, permission model and real bidirectional messaging before committing to it. Native adapters remain independent; no fork or dependency commitment here. T3 Code: reference for lightweight interaction and developer workflow only, not an implemented integration. Do not reproduce a full IDE or orchestration platform.

## 8. Minimal delivery & exit criteria

1. Harden existing Architecture Gate and baseline/diff evidence.
2. Establish a persistent Change/event store, bounded Codex adapter, acceptance projection and fake runtime for deterministic tests.
3. Prove the durable cloud project loop with two verified cloud-callable harnesses, mobile commands, safe handoff/wait/resume and Paddock evidence. Add thin observation surfaces and test targeted delivery, unknown quota, pause and restart. No complex dashboard.
4. Add AUTO effort at supported turn boundaries for at least one verified runtime; record policy, budgets and comparison experiment before claiming efficiency.
5. Harden Git/PR/CI exact-SHA authority before automated merges. Expand runtimes, memory and optional Orca backend only after conformance and useful evidence.

No public claim of a capability until the corresponding acceptance test is demonstrated. Current code is only the narrow static Python gate; all new contracts here are proposed implementation targets. See [Roadmap](../ROADMAP.md).
