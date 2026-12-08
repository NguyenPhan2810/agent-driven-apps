---
name: Agent-Driven Apps
description: Use when turning a product or service into an agent-driven app: pursue the goal directly until it can be handed to automation, then supervise via anomaly-only escalation. Covers goal and charter, one action layer for UI and agent, agent identity, journal/undo, approvals, and handover criteria. Framework-agnostic; OpenCode-native automation.
---

# Agent-Driven Apps

Use when the owner wants a product to keep running and improving itself rather than
accumulating a feature backlog: "give it a goal and let it adjust, fix, improve."
Also use when deciding whether a new platform (a broker, a scheduler, Thoth) is
actually needed yet. The skill covers both phases: the agent drives the app directly
to the handover point, then supervises the automation loop.

Do **not** use for one-off coding tasks, or for products with no observable state
(no feed, no job history, no metrics) — an agent without observability can only guess.

Examples below (reuper, MagazineExtractor) are illustrations from the author's
projects, not assumptions about yours.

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
action layer. This is the one principle worth borrowing from Agent-Native / A2App
(see Prior art).

### Action contract — the minimum

Every Agent-Driven App exposes these operations once, to both surfaces:

- `state()` — feed, jobs, errors, metrics, current config, baseline.
- `configure(patch)` — charter-scoped writes; rejects anything outside the charter.
- `approve(id)` / `reject(id)` — human-only decisions.
- `journal()` — every write: actor, what, why, before/after, undo handle.
- `undo(change_id)` — reverses a journaled change.

Invariants:

- One implementation per operation. UI and agent are clients, never copies.
- Same validation and permissions on both paths.
- Every write is attributed and journaled; reads are cheap and side-effect free.
- No agent-only backdoors and no UI-only shortcuts.
- Approval operations require human identity. The agent requests; it does not approve.

## UI law

- Object-centric screens, not form-under-stepper. Controls dispatch work to the agent
  and show progress and result on the object.
- The charter is visible in the UI: **editable** (agent may change), **approval**
  (needs a human), **read-only** (invariants).
- Every agent change appears in the journal and in the UI. The human can see what
  changed, why, and undo it.
- The UI is the human gate, not a dashboard ornament. If a control does nothing, it
  is a defect.

## Security and attribution

- The agent has **its own identity and a scoped credential** — never the human's
  session. The scope is the charter.
- Journal attribution distinguishes human from agent. Secrets stay server-side;
  neither the UI nor the agent sees or logs secret values.
- Approval actions are human-only. Irreversible actions require approval; reversible
  ones may be autonomous.
- The probe runs with the least privilege needed to read state; escalation uses the
  agent credential.

## Drive to handover — you are the first driver

The app starts as a goal with gaps. Do not audit and stop. Pursue the goal directly
until the app can be driven by automation:

1. Define the goal and its metric in `state()`; if the metric is missing, add it.
2. Audit the action contract and build what is missing: agent identity, journal/undo,
   approvals, charter UI, baseline.
3. Fix the product where the goal is blocked — sources, selectors, config, UI — with
   tests.
4. Capture the baseline and run the verification recipe.
5. Only when the handover checklist passes, create the probe and escalation automation.
6. After handover, remain the escalation responder and keep driving on anomaly.

If the checklist fails, keep driving the app — not the automation. Agent-driven means
two phases: direct drive to handover, supervised drive after.

## Agent tooling — script your own work

The agent owns its own speed. Any procedure it repeats more than twice — gathering
evidence, restarting the engine, retrying a class of jobs, driving a device — becomes
a script or tool, not another manual turn.

- Recurring scripts live in the repo (`scripts/`), not `/tmp`; ad-hoc ones under
  `/tmp/opencode/` and promoted when they recur.
- Each script states what it changes, is idempotent where it writes, and prints
  evidence the agent can verify.
- Read-only scripts are preferred; write scripts take explicit inputs and refuse
  unsafe states.
- The script is the handover artifact: the automation calls the script, and the
  agent is woken only when the script reports an anomaly.
- The agent does not ask permission to build its own tools; repo conventions and
  the charter still apply.

Anti-pattern: the agent retypes the same shell pipeline every escalation instead of
scripting it.

## Handover checklist — the gate for automation

1. `state()` covers the goal metric and the non-regression constraints.
2. `configure()` covers exactly the charter's allowed set and rejects the rest.
3. The agent has its own scoped identity; approvals are human-only.
4. `journal()` and `undo()` work for every reversible write.
5. The UI shows state, charter, journal, and approvals.
6. Baseline recorded; verification passes.
7. The verification recipe is a script the automation can run, not a sequence the
   agent remembers.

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

This recipe is OpenCode-native (`/automation` Code Mode actions). On another harness,
map the two tiers to its scheduler and agent API.

1. **Probe (no model).** A Code Mode automation every N minutes reads state, compares
   against the baseline, stores its state between runs, and stays quiet unless a
   threshold is crossed (failure rate, zero posts, new error code, views collapse,
   queue growth).
2. **Escalate (agent).** On a crossed threshold, `send` a prompt to a session with the
   goal, the charter, the evidence, and the baseline delta. Ask for one bounded change
   plus a report — not a rewrite.

Cadence: supervision interval ≥ the product's own cycle; 15 minutes is typical for
posting engines (reuper), hourly for slow feeds, business-hours cron if desired.
Never one agent turn per job — that is the expensive anti-pattern.

Record every escalation and every change in a journal the probe and the UI can read,
so the next run and the human see what the last one did.

## Verification — test the loop before trusting it

1. **Dry run.** Force thresholds with writes disabled; confirm the probe stays quiet
   and side-effect free.
2. **Inject an anomaly** (bad job, new error code, zero posts); confirm the escalation
   carries evidence, baseline delta, and the charter.
3. **Confirm the change** appears in the journal with agent identity and in the UI.
4. **Confirm undo** restores the previous state.
5. **Confirm approval** blocks a must-ask change until a human approves.
6. Run N cycles in a sandbox before enabling the loop on the real product.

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

- [CraftOS Agent-App](https://github.com/CraftOS-dev/Agent-App) (`creator`,
  `operator` skills) — A2App adapter as the only agent surface; borrow the UI/agent
  parity, don't adopt the stack.
- [BuilderIO Agent-Native](https://github.com/BuilderIO/agent-native)
  (`turn-into-app` skill) — shared actions, data, and state between agent and UI;
  borrow the action-layer principle.
- [Paperclip](https://github.com/paperclipai/paperclip) — managing agent teams from
  an app; prior art for the operator UI.

None is framework-agnostic supervision; this skill is the pattern, not a framework.

## Anti-patterns

- Agent rewrites code every run instead of tuning config.
- Agent executes jobs directly, paying a turn per job.
- Agent retypes the same manual commands every escalation instead of scripting them.
- Chat-only app: no UI, no approvals, no visible state.
- Two action implementations — UI and agent drift apart.
- Agent running with the human's credentials.
- Agent clicking through the UI instead of using the action layer.
- No baseline, so every run "improves" blindly.
- Autonomy without a charter or a journal.
- Stopping at a plan instead of driving to handover.
- Installing automation before the handover checklist passes.
- Enabling the loop without the verification steps.
- Building the platform before contention exists.
