---
name: Agent-Driven Apps
description: Use when turning a product or service into an agent-supervised app instead of a traditional feature backlog — give it a goal and a charter, a human UI and an agent action layer over the same operations, supervise it with OpenCode /automation on a cadence, and defer platform/resource layers until contention appears. The reuper pattern.
---

# Agent-Driven Apps

Use when the owner wants a product to keep running and improving itself rather than
accumulating a feature backlog: "give it a goal and let it adjust, fix, improve."
Also use when deciding whether a new platform (Thoth, a broker, a scheduler) is
actually needed yet.

Do **not** use for one-off coding tasks, or for products with no observable state
(no feed, no job history, no metrics) — an agent without observability can only guess.

## The split

- **The product does the deterministic work.** Engine, API, ledger, invariants stay in
  code and tests. The agent never becomes the executor.
- **The agent supervises.** It reads state on a cadence, diagnoses anomalies, tunes
  configuration, adds sources, retries, fixes selectors/data, and reports.
- **Invariants are not the agent's job.** Idempotency, dedupe, retries, floors, and
  artifact lifecycle belong to code. An agent may decide; it must not be trusted to
  remember.

## Two surfaces, one action layer

An Agent-Driven App is not a chat box with automation behind it. It has:

- **a human UI** — status, feed, jobs, activity, configuration, approvals, history.
- **an agent surface** — API/CLI over the same operations.

Both call the **same action layer**, with the same validation, permissions, and
implementation. The agent never clicks through the UI; the UI never bypasses the
action layer. (This is the one principle worth borrowing from Agent-Native / A2App —
see Prior art.)

UI law for the agent-driven app:

- Object-centric screens, not form-under-stepper. Controls dispatch work to the agent
  and show progress and result on the object.
- The charter is visible in the UI: **editable** (agent may change), **approval**
  (needs a human), **read-only** (invariants).
- Every agent change appears in the journal and in the UI. The human can see what
  changed, why, and undo it.
- The UI is the human gate, not a dashboard ornament. If a control does nothing, it
  is a defect.

## Prerequisites — check before writing the automation

1. **Observability:** endpoints or files for feed/jobs/errors/metrics, plus a way to
   read the current configuration.
2. **A control surface:** API/CLI to change the things the charter allows — and a UI
   over it.
3. **A baseline:** current success rate, post rate, error codes, view stats — so
   "improve" is measured, not guessed.
4. **Reversibility:** every allowed change can be logged and undone.

## Charter template

Write it explicitly in the automation prompt and mirror it in the UI:

- **Goal** — the business outcome, e.g. "grow these channels by reposting from these
  sources to these destinations."
- **May change autonomously** — sources, floors, schedules, retries, selector fixes,
  captions, posting order.
- **Must ask the owner** — accounts, destinations, deleting history, spending money,
  architecture changes.
- **Must never** — double-post, rewrite ledger state, touch secrets, change unrelated
  config.
- **Report** — what changed, why, evidence, and one next action.

## Automation recipe

Two tiers, always:

1. **Probe (no model).** A Code Mode automation every N minutes reads state, compares
   against the baseline, stores its state between runs, and stays quiet unless a
   threshold is crossed (failure rate, zero posts, new error code, views collapse,
   queue growth).
2. **Escalate (agent).** On a crossed threshold, `send` a prompt to a session with the
   goal, the charter, the evidence, and the baseline delta. Ask for one bounded change
   plus a report — not a rewrite.

Cadence: supervision interval ≥ the product's own cycle; 15 minutes is typical for
reuper-like posting engines, hourly for slow feeds, business-hours cron if desired.
Never one agent turn per job — that is the expensive anti-pattern.

Record every escalation and every change in a journal the probe and the UI can read,
so the next run and the human see what the last one did.

## Stop conditions

The probe must escalate a human when: the same error repeats after a fix, success
rate stays below floor across N runs, the queue is starved, or the agent has made
three changes without measurable improvement. Otherwise the loop churns.

## Graduation

Defer platform layers until one of these is real:

- **Contention** — two workers want the same scarce resource (phone, browser profile,
  GPU).
- **Identity** — the same device/session/IP must persist across workers and time.
- **Multi-user** — non-technical operators need teaching, approvals, and a dashboard.

Then add a **resource broker** (inventory, leases, queue, identity ledger, reclaim),
not a whole platform. Thoth is the dashboard/teaching layer on top; the broker is the
machine half and can be a standalone service driven by automation.

## Prior art

- **CraftOS Agent-App** (`creator`, `operator` skills) — A2App adapter as the only
  agent surface; borrow the UI/agent parity, don't adopt the stack.
- **BuilderIO Agent-Native** (`turn-into-app` skill) — shared actions, data, and state
  between agent and UI; borrow the action-layer principle.
- **Paperclip** — managing agent teams from an app; prior art for the operator UI.

None is framework-agnostic supervision; this skill is the pattern, not a framework.

## Anti-patterns

- Agent rewrites code every run instead of tuning config.
- Agent executes jobs directly, paying a turn per job.
- Chat-only app: no UI, no approvals, no visible state.
- Agent clicking through the UI instead of using the action layer.
- No baseline, so every run "improves" blindly.
- Autonomy without a charter or a journal.
- Building the platform before contention exists.
