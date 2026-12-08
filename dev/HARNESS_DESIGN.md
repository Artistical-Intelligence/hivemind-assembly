# Harness design: Hivemind Assembly combined with the unattended session runner

**Status: a design, not an implementation. CHECKS PENDING.** Written 7 December 2026 at the owner's request ("Ultimately,
HA is going to combine with my current REW runner and to form a new harness. Use a Fable agent to design the
combination and update the agent files."). It changes no code, workflow or schedule. **HA development remains
PAUSED** (`AGENTS.md`); nothing here lifts the pause, and no wave below starts before the owner says so (decision 1).

**Extended 8 December 2026** at the owner's request ("Look at this for HA. Some good features, and having an AI as
the runner for other AI might be good. https://github.com/ichikuruma22-star/agent-hub  Also look into the lessons
from freehand"): sections 3.10 (an AI supervisor lane), 3.11 (features taken from agent-hub) and 3.12 (scaffolding by
model strength, from Microsoft's Freehand), with their rows in sections 4, 5 and 7 and decisions 12 to 18. Still a
design only, checks pending.

**Revised 8 December 2026 (second time)** at the owner's request: "Pretty sure all of those 5 features are already
in my runner. Learn my runner and improve your suggestions. I want the bash stuff from freehand in there. 12. No, it
should be optional with no shadow mode. 13. Could be local or Frontier. 15. Less generic harness instructions, sure.
But they need to use data to back decisions." A reader mapped the runner at its newest version, and this document
was corrected from that map: section 1.2 credits what the runner has; 3.11 says, per feature, what the runner has
and what remains; 3.12 adds Freehand's shell-first lane and the data behind each decision; 3.13 (machine care and
restart policy) is new; decisions 12, 13 and 15 are answered, 14 and 16 to 18 are reworded as plain choices, and 19
is added. Still a design only, checks pending.

Terms, once: a **session** is one long-lived assistant conversation working on one project; the runner calls a session
slot a **lane**. A **turn** is one request and the assistant's reply to it. A **wake** is anything that starts a new
turn. The **test host** is a machine that runs queued tests without an assistant. The **runner** is the owner's
private program that keeps assistant sessions working unattended; its code is not in this repository and is described
here in this document's own words only. The **process supervisor** is the application process that starts lanes
(code, section 3.1); the **AI supervisor** is a lane whose assistant runs other lanes (section 3.10). They are
different things.

## 1. What each side brings

### 1.1 Hivemind Assembly (this repository, `_app/hivemind_assembly`)

| Strength | Where | What it gives the harness |
|---|---|---|
| Durable state | `core.store`, `core.controller`, operation journal | One SQLite authority; every operation has an identity, so a retry is recognised and an uncertain write is reconciled instead of repeated |
| Writer epochs and revision fences | `core.controller`, `core.broker` | A stale writer (an old session, a parked lane, a crashed process) is refused at the moment it tries to write |
| Execution broker | `core.broker`, `core.execution`, `core.jobs` | One checked route for operations that change a project, with leases, result artifacts and completion rules |
| Independent acceptance | `core.acceptance`, `automation.checking` | Task contracts, a checker that is never the writer's conversation (another provider when one has usage left), retained evidence |
| Provider and surface routing | `automation.providers`, `automation.surfaces`, `automation.policy` | The exact configured provider, surface, model, mode and effort; allowance windows read from the provider's own controls |
| Native browser sessions | `automation.native`, `automation.sessions`, `automation.webmcp` | Conversations through the providers' own pages, created and renewed so that a crash can be reconciled |
| Events and effects | `automation.event_inbox`, `core.durable_effects`, `automation.progress_watchdog` | Durable, scoped event admission; one delivery per owner; fenced outbox; a deterministic "is this still progressing" check |
| Standing goals | `core.goals` | One root goal per project, a shared budget, reservations that survive restarts |
| Learning | `learning.*` | Knowledge, procedures and executable workflows, promoted only after independent holdouts and regressions |
| Reverse engineering | `domains.reverse_engineering` | Complete Ghidra and REA foundations, P-code execution, differential verification, scoped proofs |
| Application shell | `application.*`, `integrations.remote_access`, `integrations.mcp` | One launcher, a dashboard, private remote access with revocable device pairing, MCP in both directions |

### 1.2 The runner and its tools (private; described, not copied)

| Strength | What it does today |
|---|---|
| Unattended sessions | Keeps one command-line coding assistant process alive per session, sends the next turn by itself, delivers owner messages at the turn boundary or as a real interrupt, and survives restarts by resuming the saved conversation |
| End-of-turn word | The assistant ends each turn with one word that tells the runner what to do next: continue at once, wait a number of minutes, watch, or wait for the owner |
| Watch mode with token-free wakes | The assistant writes a watch list once (work-queue plans, branches, log heartbeats); a script checks it every few minutes without any model call and wakes the assistant only on a change or at a deadline. A strict wake code lets trusted tools ask for a wake; repeats are suppressed |
| Lanes | A supervisor process starts one process per session, each with its own project, account and files; a limit on sessions at once; a memory check before each start; the last session is parked when memory stays low |
| Account rotation | A numbered table of accounts in tiers (subscriptions first, then optional metered keys, then a second provider's plan); the first usable account that no other session holds is taken; an out-of-usage mark is shared; the runner returns to a better tier at a safe boundary; a lease stops two sessions from using one account unless the owner allows it. One conversation can be resumed under any account. On a model limit it first falls back to another model on the same account. Account problems are closed states (sign-in needed, key refused, confirmation due), each setting the account aside for a fixed time |
| Key holder | Metered keys are held by a separate program under a different operating-system user, entered by the owner from his own account. Sessions never see a key: a local forwarder accepts a few request kinds, adds the key itself, logs each request without its content, and works only while the owner's confirmation stands that automatic reload is off and no credit is bought (withdrawn by deleting it). Refusals are closed codes; a credit refusal sets the account aside for a day |
| Update hold | A marker with an end time, written by the coordinator while its agents work, defers the runner's self-update; it always expires and never blocks stop, hand-off or wakes. The update itself swaps a fixed file set all or nothing, at a turn boundary, and never leaves the supervisor and the lanes on different versions |
| Hand-off | A button or a file asks a session to save, write its notes and report ready or busy; when idle the runner closes the conversation and opens a fresh one that reads the notes; a give-up time means nothing is ever cut off |
| Phone page | A small installable page reachable only on the owner's private network: sign-in with remembered devices and a lockout after wrong tries, a check of the requested host name, the assistant's recent replies, a message box with attachments (type checked by content, size and total quota limits, stored outside projects, protected against folder swaps, never opened or run by the page), a session strip, buttons for stop, pause, interrupt, hand-off and update, the assistant's context size after each turn |
| The owner question line | Before a turn that ends "wait for the owner", the assistant writes one line saying what the owner should do. The page shows it as a banner, sends it once as a phone notification that opens on it, and falls back to the reply's last paragraph when the line is missing. Notices for a session waiting for an account, a failed session and a parked session are sent the same way |
| Crash-loop and restart policy | A helper session that ends in error several times in a short window is left stopped until the owner starts it. The main session is never stopped for good: it restarts after a delay that doubles up to a ceiling and resets after a long clean run or the owner's start. A second copy that finds a live one steps aside |
| Disk and self-healing | A disk job that measures what grows and removes only what a pushed copy already holds; partial work folders by default, removed once pushed; a watchdog on a timer (main checkout, unattended run, save loop, disk, test-worker health) that repairs what is safe and wakes a session only for a problem that persists; cleanup of orphaned processes of its own kinds only |
| Usage records | Usage windows per account, read from the assistant's own limit events; a monthly cost estimate for metered accounts; a report made afterwards from the assistant's session logs, with the share of requests that missed the cache. No row per turn and no meter shown to the model |
| Projects | Switches a session between projects after a save turn; makes a new project folder and, on request, a new private repository through the machine's own sign-in, never through an assistant account |
| Save loop | A background saver commits and pushes unfinished work from every work folder every few minutes to a work-in-progress branch, under one lock, with a list of what could not be saved. The snapshot is built from a temporary index, so no branch or staging area is touched, and is never forced. Lanes on independent private projects are also saved after every turn, and only after the repository is read back as private |
| Work queue for the test host | Test rows pinned to an exact commit and exact file hashes, queued for a separate worker on a test machine; receipts keyed by file hashes so an identical run is never repeated; held and ready states; a standing low-priority backlog |
| Run slots | A machine-wide queue so heavy runs never overlap, plus detached start and bounded wait so no assistant call runs long |
| Guarded release | One tool merges a checked branch, runs the named tests on the result, pushes only if the target has not moved, and reads the result back |
| Guards | Deny rules that keep a session out of folders it does not own, away from the screen-control tools and from creating or deleting repositories; a clean environment for each session and a refused launch when a credential or provider override is set; strict folder names; a clone guard; a self-check script for the common mistakes. The guards are static rules and tools the writer runs; none asks a controller |

### 1.3 Where the two overlap or disagree

| Topic | HA today | Runner today | Resolution in this design |
|---|---|---|---|
| State | SQLite store with fenced transactions | JSON and marker files under locks | The store is the authority; marker files stay only as an input edge (section 3.4) |
| Session transport | The providers' web pages | Command-line assistants on the owner's sign-ins | Both, behind one transport interface (section 3.2); decision 2 |
| Metered API keys | Forbidden ("No model API fallback ... or overage") | Optional accounts, off by default | Not carried over unless the owner changes HA's rule (decision 3) |
| Usage and accounts | `UsagePolicy` windows and presets | Account table, tiers, leases, return rule | One account model inside `automation.policy` (section 3.3) |
| Waiting | Event inbox, progress watchdog | Watch list and wake code | The watch becomes an event source for the inbox (section 3.5) |
| Fresh context | `context_reset` at a turn boundary | Hand-off with save turn, busy and give-up | One hand-off state machine (section 3.6) |
| Remote view | Dashboard with device pairing | Phone page with its own sign-in | One dashboard, one sign-in (decision 8) |
| Updates | Checked releases, drop-in ZIP | Pulls a file set from a branch, restarts at a turn boundary | Checked releases with the runner's hold and turn-boundary restart (section 3.8; decision 9) |
| Saving | Push to `main` at once with pending marks | Work-in-progress branch; unfinished work never on `main` | A per-project saving policy (decision 6) |
| Cost records | "Do not add operational performance records for these practices" (push-early rule 10, read literally) | Usage counted per step type | Allowed: rule 10 read literally (decision 7, answered) |
| Agent runtime | Hermes for browser sessions | The command-line assistant's own subagents and workflows | Each transport keeps its own inner runtime; the controller sees turns, not inner agents (section 3.2) |
| Restart after errors | Recovery of sessions and effects from the journal | Crash-loop stop for helpers, doubling delay for the main session | The runner's policy, with its state in the store (section 3.13) |
| Disk and machine health | None | Disk job, watchdog, orphan cleanup | Carried over as supervisor jobs (section 3.13) |
| What the model is told about cost | Nothing | Nothing (the owner sees context size and windows) | A meter line from per-turn usage rows (section 3.12) |
| Bounds on shell calls | The 240-second rule in `AGENTS.md` | The same rule, by prose and tools | A default set by data that a frontier lane may override (section 3.12; decision 16) |

## 2. Core architecture

The harness is HA's modular monolith with the runner's supervisor moved inside it. **The controller and store stay
the single authority for state, leases and acceptance; the runner's unattended session machinery becomes a set of
`automation` modules that ask the controller before they act.** A session is a lane: a child process that drives one
assistant through a transport, owns no state of its own that matters after a crash, and reaches projects and tools
only through the broker or through a work folder it holds the writer lease for.

```
application   dashboard (lanes, messages, uploads, accounts, hand-off, update), setup, remote access
     |
automation    lanes (supervisor)  turnloop  transports{browser, cli, loop}  accounts+policy
     |        watch (token-free)  handoff   team/checking (existing)  recovery (existing)
     |        supervisor (an optional AI lane with narrow tools, 3.10)
     |        scaffold profiles, shell-first lane and meter (3.12)  machine care (3.13)
     |
core          store  controller (epochs, fences, leases)  broker  jobs  workqueue  runslots  saver
     |        acceptance  goals  durable effects  publication journal
     |
domains       reverse_engineering (Ghidra, REA, P-code, verification): unchanged
learning      knowledge, procedures, workflows; reads lane traces and check verdicts as candidates
integrations  test-host queue client, GitHub project provisioning, MCP, remote access transport
```

Dependency rule (unchanged from `dev/ARCHITECTURE.md`): `core` imports nothing from `automation`, the domain or the
dashboard; `automation` receives a configured broker; `application` composes. The new modules follow it.

## 3. Module boundaries inside `_app/hivemind_assembly`

Names are proposals; each is a new file or package unless marked existing.

### 3.1 `automation.lanes` (from the runner's supervisor and lane rules)

- The application process is the supervisor. It starts one child process per lane, never runs a model turn itself,
  and is the only process that writes the store (lanes ask it over HA's existing local authenticated interface).
- A lane record (store): id, project, transport, account lease, wanted state (run, stop after saving, stop now,
  parked), actual state, process identity, last turn, "needs the owner".
- Admission: a limit on lanes at once and a free-memory check before each start; when memory stays low the last
  lane in the owner's order is parked after a save turn and returns by itself; memory for the test-host worker
  is reserved, and the main lane starts regardless. Figures are settings, not code.
- Restart after errors follows the runner's policy (section 3.13): helpers stop for the owner after repeated
  errors, the main lane restarts with a doubling delay.
- One lane per project may hold the project's writer lease (HA's existing lease). A second lane on the same project
  is a helper: its own work folder, tasks only from the owner or the lease holder, no coordinator role.
- Project profiles (data, not code) carry what was hard-coded in the runner: start prompt, instruction files to read
  first, which lane is the coordinator, whether the test host may be used, the saving policy. A profile with private
  paths or prompts lives outside this public repository (decision 4).

### 3.2 `automation.transports` (one interface, two implementations)

```
Transport: open(project, account, resume_id) -> conversation
           send(text, attachments, mode = at_turn_end | now) ; interrupt() ; close()
           events: turn_started, text, tool_activity, turn_ended(final_text), usage(window readings), limit_reached
           identity(): provider, surface, model, mode, effort, account   (read from the product, never from chat text)
```

- `transports.browser`: the existing `native`, `sessions`, `webmcp`, `providers` and `surfaces`, wrapped, not
  rewritten. Hermes stays its agent runtime.
- `transports.cli` (from the runner): one persistent command-line assistant process per lane, through the vendor's
  own agent interface; "send now" is a real interrupt; the conversation id is saved for resume. Its subagents and
  workflows are its own business: the controller records turns, messages and results, not the inner agents.
- `transports.loop` (later, decision 19): a loop the harness owns. It calls a model itself, gives it one shell
  tool, keeps the conversation as a file the model may edit, and sends the meter after every request (3.12). It
  is the only transport that can run a local model.
- The tool set a lane gets is part of its scaffold profile (3.12). In the shell-first profile it is one shell, with
  HA's operations behind one command-line client that carries the lane token and epoch.
- After a real interrupt the next prompt starts with a short note that the turn was cut and its agents paused, as
  the runner does.
- Both report the exact configuration they actually run with, so HA's rule ("exact configured provider, surface,
  model, mode, effort and allowance") holds for both. Fixtures and fakes never count as live acceptance.

### 3.3 `automation.accounts` (merged into the existing `automation.policy`)

- The account table (number, kind, tier, credential location by reference only) and the pure rules `usable` and
  `choose` come from the runner; allowance windows stay with `UsagePolicy`, which already reads them from the
  provider's own controls.
- The lease that stops two lanes sharing an account becomes a controller lease with an epoch, so a crashed lane's
  lease expires by rule instead of by a file's age. Out-of-usage marks are store rows seen by every lane.
- Return rule kept: go back to a better tier at the first turn boundary after an idle wait or after a set time of
  continuous work, after one save turn, never when the owner pinned an account.
- Credentials stay where they are now: sign-ins in each provider tool's own store, metered keys (if decision 3
  ever allows them) with the runner's separate key holder and its owner confirmation, which stays a separate
  program. The store holds references and salted fingerprints only. Other options: decision 18.
- Kept from the runner: closed account-problem states with a fixed set-aside time each; a usage window whose reset
  time has passed counts as reset; one conversation resumable under any account; a fall back to another model on
  the same account at a model limit before the account is changed.

### 3.4 `automation.turnloop` (from the runner's turn loop)

- After each turn it reads the assistant's end-of-turn word and acts: continue, wait N minutes, watch, wait for the
  owner. A missing or malformed word falls back to a long timer, never to a busy loop.
- The owner question line is kept: before "wait for the owner" the lane writes one line saying what the owner
  should do; it becomes the item's text on the owner's list (3.11) and the notification; without it the last
  paragraph of the reply is used.
- Before each message to a lane the turn loop adds the meter line (3.12), built from the usage rows.
- Owner messages, tool notes and wake lines enter through `automation.event_inbox` (existing), which already gives
  one delivery per owner and explicit acknowledgement. Delivery mode "now" maps to `interrupt()`.
- The runner's marker files (stop, pause, interrupt, update now, update hold, hand-off request and cancel, inbox
  lines) remain as a compatible input edge during migration: a small reader turns each into a store event, checks
  that the file is a plain file in its own folder, and removes it. After cutover the dashboard and tools write
  events directly and the edge is retired (wave 5).

### 3.5 `automation.watch` (from the runner's token-free watch)

- A watch list is data with closed item kinds only: work-queue plans, git refs, log heartbeats, wake requests.
  Nothing in it is ever run as a command. The check is a deterministic function run on a timer by the supervisor at
  low priority; it never calls a model.
- A result (`changed: ...`, `same`, `deadline`, error) becomes an inbox event. A wake policy decides whether an
  event starts a turn: one wake per change; grouped plans wake once when all are done; a failure, a hold or a
  stopped unattended process wakes at once; a repeat of the same blocking problem at most hourly and of a minor one
  at most every six hours; a problem must persist across two checks before a false-alarm-prone source may wake.
- Every watch has a backup deadline, so a missed change still wakes the session. A tool that itself pushes a watched
  ref marks that head as seen, so a session is not woken by its own work.
- `automation.progress_watchdog` (existing) becomes one more watch source instead of a parallel mechanism.

### 3.6 `automation.handoff` (the runner's hand-off; absorbs `automation.context_reset`)

- States, journaled in the store: requested, saving, busy (with the minutes the session reported), ready, switched,
  cancelled, gave up, aborted. A request comes from the dashboard, from the assistant itself, or from policy
  (context size, a context summary).
- The switch closes the conversation only at a completed turn boundary with no update hold and no running background
  work, then opens a fresh conversation whose first prompt names the hand-off notes. The old lane epoch is retired at
  the switch, so a late write from the old conversation is refused by the fence.

### 3.7 `core.workqueue`, `core.runslots`, `core.saver`

- `core.workqueue`: rows that pin a commit and every input file by hash, with states held, ready, running, done;
  receipts with closed result codes; reuse of a receipt when the same hashes were already run. Executors: `core.jobs`
  on this machine, the existing cloud worker, and an external test-host worker reached through
  `integrations.testhost`. The test-host worker itself stays a small separate program with its own release
  process; the harness is only its queue client. A run killed by the machine is recorded NOT RUN, never FAIL.
- `core.runslots`: machine-wide slots for heavy runs (operating-system file locks, released when the holder dies),
  and detached start with bounded wait, so no assistant call exceeds the short-call limit in `AGENTS.md`.
- `core.saver`: the background save as a controller job with one lock and a per-project policy: where unfinished
  work goes (a work-in-progress branch, or the default branch with pending marks), what is never saved
  (secret-named and oversized files), and a list of what could not be saved. For a public repository the saver
  additionally refuses paths the project profile marks private.

### 3.8 `application` and `integrations`

- Dashboard: a lane strip, each lane's messages and replies, attachments (the runner's checks kept in full: type by
  content, size limits, storage outside projects, never opened or run), accounts and their order, hand-off, stop,
  pause, interrupt, update. Phone notifications when a lane needs the owner, carrying its one-line ask and
  opening on it. The page's other protections are carried over case by case (private network only, host-name
  check, lockout after wrong sign-ins, upload quota). One sign-in through `integrations.remote_access` device
  pairing.
- Update: only a checked release is installed (push-early rule 5). Every lane ends at its next turn boundary, the
  files are swapped all or nothing, a version that has worked once becomes the rollback target, and the update waits
  while any lane holds an update hold. The hold always expires.
- Project provisioning: a new folder, and on request a new repository through the machine's own sign-in, private
  unless the owner types the name again to make it public; the visibility is read back. Lanes cannot create or
  change repositories.

### 3.9 What joins the two halves

- **Tools with fences for command-line lanes.** A CLI lane reaches HA's broker operations (Ghidra and REA included)
  through HA's MCP interface. Every call carries the lane's epoch and the project revision, so the same checks apply
  as for browser sessions. Git work in a lane's own folder is fenced differently: exclusive folder ownership, one
  integration and saving owner per project, and pushes guarded by the expected head.
- **Independent checks across providers.** `automation.checking` already picks a checker from another provider when
  one has usage left. With two transports it can check a CLI lane's check packet from a browser session, or the
  reverse, without sharing the writer's conversation.
- **Goals and budgets.** A lane turn is one reservation against the project's goal budget in `core.goals`; retries
  reuse the reservation.
- **Learning.** Lane traces, check verdicts and hits on the common mistakes list are candidate material for
  `learning`; a self-check rule becomes an executable workflow only through the existing evaluation with holdouts.
- **Model routing as data.** The step-type table of the provider files becomes policy presets keyed by step type,
  checked before a launch, instead of prose the coordinator must remember.

### 3.10 `automation.supervisor`: the AI supervisor lane (owner, 8 December 2026)

Owner: "having an AI as the runner for other AI might be good." agent-hub itself has none: all its supervision is
code, and a person decides (`dev/surveys/AGENT_HUB_SURVEY.md`, section 3). What follows is HA's own design.

**What it is.** One lane whose assistant does, across lanes, what the owner does by hand today: it reads the lanes'
reports, plans what comes next, assigns ready work to a lane, answers a lane's routine question from the written
rules, asks for a hand-off or a park, and puts what only the owner can decide on the owner's list (3.11). To the
controller it is an ordinary lane: a child process with a lane token, an epoch and a budget. It holds no project
writer lease and has no project work folder. The runner has nothing like it: there the owner and one coordinator
do this by hand, which is also why the runner never needed a guard against lanes driving each other (3.11).

**The split: the AI chooses among allowed actions; code keeps every limit.**

| Stays deterministic controller code | The AI supervisor decides |
|---|---|
| Lane admission, the memory check, the parking order | Which ready item goes to which lane, and in what order |
| Leases, writer epochs, revision fences, folder ownership | Whether a report means continue, fix, check or ask the owner |
| Budgets, caps, hop ceiling and rate cap (3.11); the pause at a cap | How a goal splits into tasks with prerequisites (as a proposal) |
| Account choice, tiers, out-of-usage marks | When to ask a lane for a save, a hand-off, a park or a resume |
| Acceptance: the independent checker and `core.acceptance` | Which wake a closed action answers and which needs a coordinator |
| Owner-only decisions, pauses, rule files, project profiles | What goes on the owner's list, with a recommendation |
| Merge, push, release, update, repository creation | |
| The turn loop, the watch and the saver, which run with or without it | |

**Tools: the whole list.** Each is a controller call that carries the lane token and epoch and is journaled.
- Read: lane records; each lane's final turn texts and check packets; the work queue and its ready list; watch
  results; the owner's list; usage rows and meters (3.12); goal budgets; pending checks.
- Act: send a message to a lane; assign a ready task to a lane; propose a plan (tasks, prerequisites, owners);
  request a save turn, a hand-off, a park or a resume; set watch items; queue test rows for a pushed commit; request
  an independent check (the controller picks the checker); add an item to the owner's list; record a decision with
  its reason.
- A scratch shell in its own empty folder, without credentials, project folders or network, to script over what it
  has read.
- Not on the list, and refused by the controller by whatever route it is tried: deciding its own proposals or any
  owner item; raising a cap, budget or ceiling; reading a secret; merging, pushing, releasing or updating; editing
  project files, rule files or profiles; changing accounts; accepting work; lifting a pause; changing its own tools,
  prompt or model.

**Rules of the lane.**
- Its messages carry the supervisor's identity, never the owner's. A lane takes them as assignment and coordination
  inside the written rules; whatever needs the owner still needs the owner.
- What it reads from lanes, tools and repositories is data. It holds no grants, so a lane that talks it into
  something gains only what the Act list allows.
- A plan that would start lanes, or spend more than a set share of a budget, is released by the controller only
  after an independent check of the plan or the owner's decision (approved, changes requested, rejected: 3.11).
- It never checks work. Reading a report is triage; acceptance stays where it is.
- It wakes only on events (the ready list changed, a lane reported, the owner's list changed, a watch result, a
  deadline) and costs nothing in between. It reads store queries and final reports, never transcripts, so its
  context stays small.
- It is optional (decision 12): a setting the owner turns on or off, off until he turns it on. With the
  supervisor off, stopped, out of usage or wrong, every lane works as in 3.1 to 3.6 and the owner's list still
  fills from store queries. Nothing is built to wait for it.
- Lanes start messaging each other only through it, so the hop ceiling and rate cap of 3.11 are built with it.

**Relation to the coordinator.** The coordinator of the provider files works inside one project lane: it holds that
project's writer lease, launches the transport's inner agents, integrates and saves. The AI supervisor works between
lanes and never inside a project. That gives three levels: the AI supervisor, one coordinator per project lane, and
each lane's inner agents. The expected gain is cost and the owner's attention: a wake that a closed action answers
(queue the next rows, ask for the check, park an idle lane) is handled in the supervisor's small context and not in
a coordinator's large one, and the owner reads one list, not every lane. This is a hypothesis. The harness measures
it: tokens per wake handled by each, wakes passed on to a coordinator, and supervisor decisions the owner or a
coordinator reversed. Whether coordinators later shrink into workers that take tasks straight from the supervisor is
decision 14.

**Model (decision 13, answered).** Owner: "Could be local or Frontier." The supervisor's model is a setting.
- *A frontier model* on any transport: the least scaffolding (3.12) and the best judgement on assignment, paid for
  from the allowance. For Claude that is Opus 5.5 at high, with a plan it cannot untangle sent to Fable 5.2 as a
  `plan:` step under the existing table; for Codex, the coordination tier of `CODEX.md`.
- *A local model* on the owner's machine: costs no allowance, so it can answer every wake. It needs
  `transports.loop` (decision 19) and, as a lower tier until measured, the fuller scaffold profile: a step list
  per kind of wake and the same closed tools. What it cannot settle it puts on the owner's list or passes to a
  coordinator.
- Either way the limits are the controller's, not the model's. Which model does better is read from the data:
  tokens per wake, wakes passed on, and decisions reversed (3.12).

**No shadow stage (decision 12, answered).** Owner: "No, it should be optional with no shadow mode." When turned
on, the supervisor acts through the Act list from its first wake. What stands in for a trial run: every action is
journaled with its reason; plan release stays gated as above; assignments, parks and hand-off requests can be
undone by the owner or a coordinator, and each reversal is counted; and the owner can turn it off at any time
without stopping a lane. Fewer coordinators only by a later owner decision (decision 14).

### 3.11 Agent-hub features, against what the runner already has (revised 8 December 2026)

Patterns only, rewritten for HA's controller; no code of agent-hub (MIT) is copied. Reasons and source files are in
`dev/surveys/AGENT_HUB_SURVEY.md`, whose claims are still unchecked.

Owner, 8 December 2026: "Pretty sure all of those 5 features are already in my runner. Learn my runner and improve
your suggestions." A reader then mapped the runner at its newest version against each feature (searches and reads
of the relevant parts, not every line). The result, stated plainly so the owner can judge: **none of the five is
fully there; each has a related part that the harness extends, and a part that is new.** Where the map is wrong,
the row is wrong, and the owner's knowledge of his runner wins.

**The five features.**

| Feature | The runner has today | What remains | Verdict |
|---|---|---|---|
| 1. Runaway-chain guard (hop ceiling, rate cap per lane, owner-only resume) | A crash-loop stop: a helper session that ends in error several times in a short window stays stopped until the owner starts it. Wake requests from tools are limited to one per reason per hour. A limit on sessions at once. Nothing counts hops or turns: only one coordinator sends messages to other sessions, by hand, so a chain could not form | A hop count on messages between lanes and a cap on turns started by other lanes. Needed only once lanes message each other by themselves, which happens with the AI supervisor (3.10); built with it, not before | **New** (crash-loop stop and wake limits: has) |
| 2. Per-turn checkpoints on hidden refs; store snapshots | The technique: a snapshot commit built from a temporary index, so no branch or staging area is touched, chained to the previous snapshot, never forced, secret-named and oversized files left out. It goes to a visible work-in-progress branch that is pushed to a private repository: after every turn for lanes on independent private projects, on a five-minute timer for the rest. No rewind command. No database, so no database snapshot; its own state files have no backup copy | Hidden refs in place of a visible branch; per turn for every lane; a rewind to a turn; snapshots of HA's store (the runner has no store to snapshot). Where checkpoints go is decision 18 | **Partly** (snapshot technique and push: has; hidden refs, rewind, store snapshots: new) |
| 3. Pre-commit and pre-edit guards that ask a controller | Static deny rules given to the assistant (folders a session does not own, screen-control tools, repository creation and deletion). A hook that refuses over-long shell calls by agents is written but, by its own note, not installed, and it lets the call through when it fails. Self-check, save and release tools that refuse bad commits, but only when the writer runs them. No git hook; nothing asks a controller | Hooks that are installed by the harness, ask the controller whether this lane may change these paths, and refuse when it cannot be reached | **New** (deny rules and self-check tools: has) |
| 4. One owner's list; "changes requested" as a third outcome | The pieces: a per-session "needs the owner" state with a one-line ask written by the assistant, shown as a banner and sent once as a phone notification that opens on it; notices (a session waiting for an account, a failed session, a session parked for memory); a watchdog's attention list shown as a banner (clone, unattended run, save loop, disk, test worker); account states. Owner answers are free text plus buttons | One list from store queries that merges these and adds what none of them shows (leases about to expire, unmerged work folders, proposals); a recorded decision with three outcomes | **Partly** (asks, notices, banners, notifications: has; one list and the three-outcome record: new) |
| 5. Lane tokens; secrets with an allow-list and a read log; pause at a cap with an alert | Lane identity is a folder and a lock that checks the holding process; no token is bound to a lane. Metered keys sit with a separate key holder under a different operating-system user; lanes reach them only through a local forwarder that accepts a few request kinds, adds the key itself, needs the owner's standing confirmation, and logs every request by key slot (not by lane). Usage windows per account; at a limit the session moves to the next usable account or waits without tokens, and the owner is told when a session waits for an account. A monthly cost estimate for metered accounts. No owner-set cap and no share per lane | Lane tokens (the harness needs them because lanes call the controller). A per-lane allow-list and read log only if the harness ever holds a secret a lane must use: under decision 3 it holds none. Budget shares per lane, off unless the owner sets one: he has chosen to use all available usage, so the default cap is the plan's own limit, which the runner already handles | **Partly** (key holder, request log, window handling, alert: has; lane tokens, per-lane shares: new) |

**The other patterns of the survey.**

| Pattern, as adapted | The runner has today | What the harness adds | Module | Wave |
|---|---|---|---|---|
| **One usage row per turn** | Context size after each turn; usage windows per account; a monthly cost estimate for metered accounts; a report made afterwards from the assistant's own session logs (by day, model and role, with the share of requests that missed the cache); one line per finished agent. No per-turn row; nothing is shown to the model | The per-turn row in the store (lane, model, tokens in cached and not, tokens out, duration, ended well), read by the meter (3.12) and the usage report | store; `automation.turnloop` | 1b |
| **Sign-in and key errors** | Closed account states (sign-in needed, key refused, confirmation due, key holder down); the account is set aside for a fixed time and the session moves to the next usable account | Kept as the runner does it. Added: the item goes on the owner's list, and a turn that had already produced output is not replayed on the next account | `automation.transports`, `automation.accounts` | 1a, 1b |
| **Clean child environment** | Metered-account sessions get a short fixed variable list; a launch is refused when settings or the environment carry a credential or provider override; the second provider's sessions start without inherited keys; project-specific variables are removed for unrelated projects; stopping a session ends its whole process tree | Carried over. Added: a lane started from inside another assistant session gets none of that session's variables | `automation.lanes` | 2a |
| **Leases** | Account leases follow the holding process (identity and start time), not progress | Account leases stay the runner's way (a live process holds them, with the controller's epoch added). Only the project writer lease renews on progress (a journal entry, a finished turn, a pushed commit), as HA's lease does now | `core.controller` | 2b |
| **Ready list** | Held rows, and release of rows once a named row has passed | A prerequisite graph: a task is ready when all its prerequisites are done; one that would close a circle is refused when added | `core.workqueue` | 1e |
| **Work-folder safety** | Has it: strict names, containment under one root, the main checkout and unpushed or changed folders never removed, merges in a temporary folder that refuse conflicts, partial checkouts by default | Carried over case by case; nothing new | `core.saver`, release step | 2c |
| **Protected actions as a backstop** | Deny rules; one release tool as the only merge-and-push route, by rule; sessions may push their own branches | Push, publish and release refused for lanes by operation (no credential, no route); patterns stay a second line | `transports.cli` | 3 |
| **Redacted replay** | The assistant's recent final replies on the private page, not redacted; no export | A redacted replay of a lane's turns for the owner and as `learning` input | dashboard, `learning` | 4d |

Count over the sixteen surveyed patterns: one the runner has in full (work-folder safety), nine it has in part,
six are new to it (chain guard, store snapshots, controller-asking guards, lane tokens, a progress-renewed lease,
redacted replay).

Not taken: the chat room and mention routing (other agents' text would become instruction), its lease table (HA's
fences are stronger), long-poll wakes (the watch is better unattended), fallback to another model inside a turn (a
different model is a different route under `automation.policy`; the runner's own fallback on a model limit, on the
same account, stays), timed routines, injected memory files, blind comparison, invite links, outside webhooks,
auto-approve modes, the agent-to-agent protocol endpoint.

### 3.12 Scaffolding by model strength, and the shell-first lane (Microsoft's Freehand)

Source: the Freehand project page (microsoft.github.io/FreeHand) and paper (arXiv 2612.02442). Its rule: "give the
model a shell, its own memory, and a meter—and let it decide everything else"; "As models grow stronger, the best
harness is the one that decides the least." What it kept: a runtime prompt of about 200 words with no workflows,
behaviour rules or reminders; one shell tool whose timeout the model sets per command; the conversation as a file
the model prunes itself; one meter line after each turn. Reported results: on frontier models it beat each vendor's
own harness in all 11 settings, by 5.1 points on average at 49% lower cost; on lower-tier models the vendors'
harnesses won by 5.1 to 6.7 points. Limits of the evidence: some cases are single runs, costs are list prices, and
the page says nothing about sandboxing. HA takes the lessons as hypotheses to measure, not as results.

**Owner, 8 December 2026 (decision 15, answered):** "Less generic harness instructions, sure. But they need to use
data to back decisions." And: "I want the bash stuff from freehand in there." So frontier-tier lanes get less
generic instruction and the shell-first lane below; every choice the harness or a lane makes in place of a fixed
rule is backed by named data (table at the end of this section).

**What "decides the least" does not cover.** Scaffolding is help with *how* to work: steps, reminders, presets,
fixed timeouts, forced compaction. Authority is *what a lane may affect*: fences, leases, caps, owner-only
decisions, privacy, the untrusted-text rule, independent acceptance. This section thins the first for strong models
and leaves the second alone. A rule the controller enforces needs no prompt text; that is the preferred way to
shorten a prompt.

**What the runner does today on these points.** Its own start prompts are already short (about 220 to 280 words),
but they tell the session to read rule files of about 20,000 words first, so the real fixed prefix is long. It
leaves the assistant's shell tool alone: the model already sets a timeout per command, and the bounds come from
rules (short calls, detached start with bounded waits) and not from the runner. It records the context size after
each turn and shows it to the owner, sets no compaction threshold of its own, and hands off by rule at a fixed
size. It shows the model no meter. Waiting by end-of-turn word and token-free watch is exactly Freehand's "no model
waits" case and is kept.

- **Scaffold profiles (data, beside the model routing presets of 3.9).** Each model tier has a profile:
  - *Frontier tier* (assumed: the tiers the provider files give core coding, planning and coordination): the
    shell-first lane below; a short runtime prompt saying only how the harness works (end-of-turn word, the
    one-line ask, where notes and the meter are, how to ask for a hand-off); no injected reminders; briefs that
    give the goal, the paths, the limits, the done criteria and the report form, with rules cited by path.
  - *Lower tiers*: as today. Step-by-step briefs, checklists, a hard call bound, hand-off at a fixed context size.
    A local model counts as lower tier until measured.
  - A tier moves between profiles only on HA's own data (table below), never on Freehand's figures alone.
- **Prompt budgets.** The harness counts the tokens of each lane's static prefix (runtime prompt, rule files read at
  start, tool descriptions) and of each brief, records them per turn and shows them in the usage report. Budgets are
  settings; proposed start: runtime prompt at most 300 words, a frontier brief at most 400 words plus paths.
  Freehand measured a static prefix of about 0.35K tokens against about 15.1K for a vendor harness, and a benign
  task refused in 10 of 10 runs under a prompt of over 3,000 words that passed 10 of 10 under the short one. The
  rule files are the largest part of the prefix (decision 17).
- **Documents.** A large document is converted to text once, in the lane's own folder, and searched; it is never
  re-sent with every call (Freehand: $13.09 against $2.66 for the same score). The dashboard still never opens or
  runs an attachment; the lane converts it.

**The shell-first lane.** Five parts, each with its place in the harness.

1. **One shell tool** (`automation.transports`). In the frontier profile a lane's tool set is one shell. On
   `transports.cli` that is the vendor's own shell tool with the vendor's other tools switched off where the vendor
   allows it; fewer tool descriptions also shorten the static prefix. HA's operations reach the lane as one
   command-line client run from that shell (name to be chosen): broker operations (Ghidra and REA included), the
   work queue, run slots, watch items, the meter, the one-line ask, a hand-off request. Each call carries the lane
   token and epoch from the lane's environment, so the controller applies the same checks as over MCP; MCP stays
   for transports without a shell. Because a shell can try anything, no limit rests on the tool list: limits are
   the lane's operating-system rights, folder ownership, missing credentials for protected actions (3.11) and the
   controller's refusals.
2. **The model sets each command's timeout** (`automation.transports`, `core.runslots`). No fixed harness timeout
   in the frontier profile. A command without one gets the default bound: the lane's measured cache lifetime less
   a margin, and 240 seconds where nothing is measured yet. The lane may set a longer one when its meter shows
   that is cheaper (rules after the cost table below; decision 16). The lower-tier profile and a transport's inner
   agents keep a hard bound, enforced by a pre-call hook that the harness installs and that refuses when it fails.
   `core.runslots` gives detached start and a blocking wait that returns the moment the run ends.
3. **The model writes its own scripts and tools** (lane work folder; `learning`). The runtime prompt says so in one
   sentence. Scripts live in a tools folder inside the lane's work folder, under the same ownership and limits as
   any file there; nothing a script does gets rights the lane lacks. The transport's tool-activity events show which
   scripts a lane runs; one used across several turns or by two lanes is offered to `learning` as a candidate
   procedure and becomes a shared workflow only through the existing evaluation with holdouts. This turns "a step
   done by hand twice becomes a script" from a reminder into a count.
4. **The model manages its transcript** (`automation.turnloop`, `automation.handoff`). The harness applies no
   fixed-threshold compaction to a frontier lane; a hard ceiling stays as a backstop. What "pruning" can mean
   depends on the transport:
   - `transports.cli`: the assistant cannot edit its own transcript. The lane's means are to keep output out of
     the context (commands write to a log and print one line), to ask the vendor's compaction with its own
     keep-list, and to ask for a hand-off with notes it wrote (3.6). The lane chooses when; the meter gives it
     the figures.
   - `transports.loop` (a transport whose loop the harness owns; decision 19): the conversation is a file in the
     lane's state folder and the model edits it through the shell. Before the next request the harness checks the
     file is well formed and records its size change. The unpruned turns stay in an append-only journal that the
     lane cannot edit, so replay, audit and acceptance evidence never depend on what the model kept.
5. **The meter** (`automation.turnloop`). One line, added to the next message the lane receives and readable at any
   time through the client:

   `meter: turn 41 | context 212k, 96% cached | total 3.4M in, 61k out | cost 0.84 units, 12% of window | 2h10m | last call 38s, cache held`

   - Fields: turn number; context size and the share read from cache; cumulative tokens in and out; cost; time
     elapsed; the last call's length and whether the cache survived it. (Turn, context size, cumulative tokens,
     cost and elapsed are Freehand's fields as reported to this design; its page names the meter without listing
     them, so check against the paper.)
   - Sources: the per-turn usage row (3.11), the transport's context reading, and the cache measurements below.
     Nothing in it is estimated from chat text.
   - Cost is in plan terms while decision 3 stands: weighted tokens (weights for cached reads, cache writes,
     output and model are settings, measured against the allowance window) and the share of the window used.
     Money appears only on a route that is really metered.
   - A turn of a command-line assistant holds many model requests that the harness does not see one by one. Where
     the transport offers a hook after each tool call, the line is attached there too; otherwise the lane reads it
     through the client when it wants it. On `transports.loop` it follows every request, as in Freehand.
   - The transport's inner agents get a meter only where the transport exposes their usage.

**Long calls or bounded rounds: the 240-second rule and Freehand's long waits.** Both are right, for different
waits. `AGENTS.md` limits an agent's shell call to 240 seconds because the agent's prompt cache lasts 5 minutes: a
longer call lets it expire, and the next request pays for the whole context again as a cache write. Freehand's case
is the opposite mistake: a fixed 30-second timeout made an agent poll 334 times ($70.77) where one call that waited
up to 24 minutes cost $2.28 in total. The arithmetic, with C the context size, a cached read costing about 0.1 of the
input price and a cache write about 1.25 (list ratios when written; settings, to be measured):

| Way of waiting | Cost of the wait | Wins when |
|---|---|---|
| One call inside the cache lifetime | one cached read, 0.1 C | The wait fits: under about 4 minutes on a 5-minute cache, under about 55 minutes on a 1-hour cache |
| Bounded rounds, each just inside the cache lifetime | 0.1 C per round, plus what each round adds to the context | The wait is longer than one bound but under about 12 rounds (about 45 minutes at 230 seconds) |
| One long call past the cache lifetime | one cache write, 1.25 C, whatever the length | The wait is longer than about 12 rounds and nothing token-free can do the waiting |
| No model waits: the turn ends and a watch, a script or the work queue wakes the lane | one request at the wake (a cache write, or a read if the cache still holds) | Any long or unknown wait where the harness offers it; never worse than the long call, and the lane can do other work |
| Polling at short fixed intervals | 0.1 C times a large number | Never: at 30 seconds it passes the cost of one cache write after about 6 minutes |

The ratio does not depend on C: the break-even is about 12 rounds for any context. What C sets is how much is at
stake. For a small context (tens of thousands of tokens) the difference is cents and one long call is simplest; for
a large one (hundreds of thousands) every round is dear and a cache write dearer, so the wait should leave the model
altogether.

**The 240-second rule becomes a default the data sets and the model may override (decision 16).**
- Default: the lane's measured cache lifetime less a margin; 240 seconds until a lifetime is measured for that
  transport and account. The existing rule (rounds of at most 230 seconds, stop after 10 and let a script wait)
  sits just under the break-even and stays as it is for lower tiers and for every agent on a 5-minute cache.
- Override, frontier profile only: the lane sets a longer timeout on its own command when the meter's figures show
  one long call is cheaper than the rounds it replaces and no token-free wait fits. The harness does not refuse it.
- Every override is recorded with what the alternative would have cost (rounds at the measured context size
  against one cache write), and the next meter line shows a lost cache, so the lane sees the price of its own call.
- The overrides are the data: if a tier's overrides turn out dearer than the default more often than a set share,
  that tier's profile returns to the hard bound.

To decide, the harness measures per transport and account: the real cache lifetime (cached against uncached input
on the first request after a gap of known length); how a cache write and a cached read count against the allowance
window; the context size at each wait; the tokens each round adds; and how long each kind of run takes (work-queue
receipts already hold durations).

**Which data backs which decision (decision 15).** A choice with no data yet stays at today's default and is shown
as "not measured"; single runs move nothing; the smallest sample that counts is a setting.

| Decision | Data it uses |
|---|---|
| Which scaffold profile a model tier gets | The same tasks under both profiles: independent-check verdicts, fix rounds, and cost per accepted task from the usage rows |
| How long a runtime prompt or brief may be; taking a rule out of a prompt | Static-prefix and brief token counts per turn; refusals of harmless steps; check verdicts and hits on the common mistakes list before and after; whether code now enforces the rule |
| The default call bound, and whether overrides stay allowed | Measured cache lifetime per transport and account; context size at each wait; tokens added per round; run durations from receipts; the recorded overrides and what each alternative would have cost |
| When to prune or hand off; the hard context ceiling | Context size and cached share per turn; cost per turn against context size; the measured cost of a hand-off (tokens and minutes before the first useful step) |
| Which model and effort a step type gets | Check failures and fix rounds per step type and model; cost per accepted item |
| Whether the AI supervisor earns its place, and on which model (3.10) | Tokens per wake handled by it and by a coordinator; wakes passed on; its decisions reversed by the owner or a coordinator, per model |
| Hop ceiling, rate caps, memory and lane limits | Observed chain lengths and turns per hour; memory readings on the real machine |

### 3.13 Machine care and restart policy (from the runner; missing from the first version of this design)

The runner already does all of this; the harness carries it over as deterministic jobs under the process
supervisor and adds only the store records. None of it calls a model.

- **Restart policy** (`automation.lanes`). A helper lane that ends in error several times within a short window is
  marked failed and stays stopped until the owner starts it, with one notice. The main lane is never stopped for
  good: after an error it restarts after a delay that doubles up to a ceiling; a long clean run or the owner's
  start resets the delay; the next restart time is shown. A second copy of a lane that finds a live one holding the
  lane's lock steps aside. Figures are settings.
- **Disk guard.** A job measures free space and what is growing, removes only what is already held in a pushed copy
  (finished work folders first), never unsaved work, and raises an item when space is low or dropping fast. Work
  folders are partial checkouts by default and are removed once their work is pushed. Repository upkeep is limited
  to safe steps (leftover temporary files, incremental repacking).
- **Watchdog.** On a timer it checks the main checkout, the unattended test run's heartbeat, the save loop, the
  disk and the test-host worker's health; it repairs what is safe (a stale lock) and wakes a lane only for a
  problem that persists across two checks, at most once per set period. A stopped unattended run, a checkout it
  cannot repair and failed test rows wake at once. Its findings go on the owner's list.
- **Orphan cleanup.** Leftover processes are ended only when they are on an allow-list of the harness's own kinds.
- **Recovery after a stop.** A snapshot of every work folder's state after a restart, and saved work with restart
  notes for tasks that a usage limit stopped.

## 4. Kept, merged, retired

| Piece | Fate |
|---|---|
| HA core (store, controller, broker, acceptance, goals, effects) | Kept as the authority; gains lane, account-lease, watch, hand-off and work-queue records |
| HA reverse-engineering domain, learning | Kept unchanged; gain new callers |
| HA native browser transport, Hermes | Kept, wrapped as `transports.browser` |
| HA `context_reset` | Merged into `automation.handoff` |
| HA `progress_watchdog` | Merged as a watch source |
| HA `UsagePolicy` | Merged with the runner's account table and rotation |
| HA dashboard and remote access | Kept; gains the phone page's views and actions |
| HA Chat Mode scheduling pool (`shift_window`, Chat Mode profile, conductor documents) | Unchanged by this design; whether it is still live is decision 5 |
| Runner supervisor, lanes, turn loop, CLI session driving | Merged into `automation.lanes`, `turnloop`, `transports.cli` |
| Runner watch and wake code | Merged into `automation.watch` and the event inbox |
| Runner hand-off and update hold | Merged into `automation.handoff` and the update step |
| Runner phone page server and its sign-in | Retired after its features are in the dashboard |
| Runner JSON state files | Retired as authority at wave 2; kept as an input edge until wave 5 |
| Runner self-update from a branch | Retired in favour of checked releases, unless decision 9 keeps a fast lane |
| Runner metered-key accounts and key holder | Not carried over (decision 3); the key holder, with its owner confirmation and closed refusal codes, stays a separate private program either way |
| Runner crash-loop stop, restart delay, memory parking | Merged into `automation.lanes` with the same behaviour (3.13) |
| Runner disk job, watchdog, orphan cleanup, recovery snapshots | Carried over as supervisor jobs (3.13); the private tools keep running until cutover |
| Runner owner question line, notices and phone notifications | Merged into the turn loop and the owner's list (3.4, 3.11) |
| Runner snapshot technique (temporary index, never forced) | Kept in `core.saver`; per-turn checkpoints and rewind added (3.11; decision 18) |
| Runner usage windows, context reading and after-the-fact usage report | Kept; the per-turn usage row and the meter are added on top (3.11, 3.12) |
| Runner deny rules, clean environment, launch refusal, folder-name checks | Carried over; controller-asking hooks and lane tokens added (3.11) |
| Run slots, work queue, save loop, guarded release | Rebuilt as `core.runslots`, `core.workqueue`, `core.saver` and a release step; the private tools keep running until cutover |
| Test-host worker | Stays separate; the harness is its client |
| Project-specific names, paths, prompts and roles in the runner | Become project profiles (data) |
| The owner as the only one who reads every lane and assigns work | Kept as the authority; routine triage and assignment may go to the AI supervisor lane (3.10), which is optional, has no shadow stage, and runs on a local or a frontier model (decisions 12, 13) |
| The coordinator role of the provider files | Kept, one per project lane, under the AI supervisor (decision 14) |
| agent-hub | Not embedded. Of sixteen surveyed patterns the runner has one in full and nine in part; the harness extends those and adds six (3.11) |
| The assistant's many built-in tools, for frontier lanes | One shell and one command-line client in the shell-first profile; MCP kept for transports without a shell (3.12) |
| Fixed 240-second call bound; hand-off at a fixed context size; long briefs for every model | Kept for lower tiers and as the default until measured; per-tier scaffold profiles, the shell-first lane, the meter, and a call bound set by data that a frontier lane may override (3.12; decisions 15, 16) |

## 5. Migration order

Nothing starts before decision 1. Each wave runs as: fix the joining interfaces, then one writer per part at the same
time, an independent check of each part as it lands, a pre-flight on Windows, one check of the joined result. The
runner's existing tests (it has fakes for both assistants and its page) are the behaviour baseline: each merged
module must pass the equivalent cases before it replaces anything.

| Wave | Content | Can run in parallel | Depends on |
|---|---|---|---|
| 0 | Owner decisions; interface texts for Transport, lane record, account lease, watch item, work row, usage row, meter line, scaffold profile, the lane's command-line client, owner's-list item and the AI supervisor's tool list; store schema plan; list of baseline cases; the measurement plan (which rows and readings each decision in 3.12 needs) | The interface texts, by different writers | Decision 1 |
| 1 | (a) `transports.cli` with a fake assistant and the account-error states; (b) accounts merged into policy, the usage row and the cache measurements; (c) `automation.watch` and the wake policy; (d) `core.runslots` with the blocking wait; (e) `core.workqueue` contract, receipts and ready list; (f) read-only lane views and the owner's list in the dashboard; (g) store snapshots; (h) machine care (3.13) carried over as jobs | All eight | Wave 0 |
| 2 | (a) `automation.lanes` and `turnloop`, with the restart policy, lane tokens, clean child environment, the one-line ask, the meter, scaffold profiles and the shell-first lane on `transports.cli`; (b) store records, the two kinds of lease, and the marker-file input edge; (c) `core.saver` with per-turn checkpoints, rewind and work-folder safety; then (d) `automation.handoff` | a, b, c together; d after a | Wave 1 a, b |
| 3 | (a) dashboard actions (owner decisions with three outcomes), attachments, notifications; (b) update with hold and rollback; (c) project provisioning; (d) `transports.browser` wrapper | All four | Wave 2 |
| 4 | (a) broker tools through the lane's client and over MCP, with epochs, and the pre-commit and pre-edit guards; (b) cross-provider checks of lane work; (c) optional budget shares per lane; (d) learning intake from traces, lane scripts and redacted replay; (e) the AI supervisor lane, optional, with its closed actions, the hop ceiling and the rate cap, on a frontier model | All five | Waves 2 and 3 d |
| 5 | Cutover on the owner's machine: the harness runs a second, non-coordinating session beside the old runner; then takes the main session; the old runner stays installed as the way back until a set number of clean days; then the input edge and the old page are retired | No | Wave 4, a live acceptance on Windows |
| 6 | (a) the data-set call bound and frontier scaffold profiles replace the fixed ones where HA's own data supports it; (b) `transports.loop` with the model-edited transcript, and with it a local model for the supervisor or a lane | The two parts | Wave 5; decisions 16, 19 |

No time estimate is given: there is no measured pace for this kind of work in HA yet (`AGENTS.md`, "Never pad time
estimates").

## 6. Open decisions for the owner

1. **Pause.** ANSWERED, 8 December 2026: lifted by the owner for the 7-8 December 2026 chat only, not in general. Owner, 7 December 2026, 19:24 ET: "it is unpaused now, for this chat." The pause text in `AGENTS.md` is unchanged.
2. **Native sessions.** Do command-line assistant sessions on your own subscription sign-ins count as "native
   autonomous sessions" under HA's rule? (The design assumes yes.)
3. **Metered keys.** HA forbids a model API fallback and overage; the runner has optional metered-key accounts. Keep
   them out of the harness (assumed), or change HA's rule?
4. **Public and private.** HA is public and the runner is private. Should the harness code be public in HA, with
   private project profiles kept elsewhere (assumed)? And may the runner's own code be moved here after a privacy
   review, or must it be rewritten from this description?
5. **Chat Mode roles.** ANSWERED, 8 December 2026: the continuously scheduled low-intelligence hourly team is retired as a way of working. Owner: "The part that was deprecated was the ability to have infinite Claude web usage through scheduling. That has now changed. The hourly team would previously run continuously with low intelligence for small edits." Earlier the same day he said the structure "still kind of exists". The `AGENTS.md` sections are records except their security, privacy, source-access and independent-review sentences; ChatGPT Chat Mode stays available as one route. Old role -> replacement table: `AGENTS.md`, "Start here".
6. **Saving.** HA pushes unfinished work straight to `main` with pending marks; RE-Wizard keeps unfinished work off
   `main`. One rule for the harness, or a setting per project (assumed)?
7. **Cost records.** ANSWERED, 8 December 2026: owner, "Yes, just interpret it literally for now. I don't remember why that rule exists." Rule 10 covers only records about the push-early/check practice itself; the harness may keep usage, token and cost records and a usage report per step type (`AGENTS.md`, "Token use and workflow lessons").
8. **One sign-in.** Replace the phone page's own sign-in with HA's device pairing (assumed)?
9. **Updates.** Install only checked releases (assumed), or also keep a fast lane for small urgent patches, checked
   after release with rollback, as the runner's worker has?
10. **Scheduling.** ANSWERED, 8 December 2026: owner, "Use the newer Claude permissions." The advance permission to schedule tasks now stands for Claude sessions here (`CLAUDE.md`, "Scheduling").
11. **Codex settings.** `CODEX.md` has no row of yours for easier coding; which model and effort?
12. **AI supervisor.** ANSWERED, 8 December 2026: owner, "No, it should be optional with no shadow mode." The AI
    supervisor lane (3.10) is a setting the owner turns on or off. There is no shadow stage: when on, it acts
    through its closed action list from the start; when off, nothing waits for it.
13. **Its model.** ANSWERED, 8 December 2026: owner, "Could be local or Frontier." The supervisor's model is a
    setting: a local model on the owner's machine or a frontier model. (A local model needs the harness-owned
    loop of decision 19.)
14. **Coordinators.** With the AI supervisor on, does each project lane keep its coordinator? (a) Yes, one
    coordinator per project lane (assumed). (b) No, the supervisor assigns tasks straight to workers. (c) Per
    project, by the data in 3.12 (tokens per wake, reversed decisions).
15. **Less scaffolding for strong models.** ANSWERED, 8 December 2026: owner, "Less generic harness instructions,
    sure. But they need to use data to back decisions." Frontier-tier lanes get the short runtime prompt, short
    briefs and the shell-first lane (3.12); authority rules are unchanged. Each such decision names its data
    (table in 3.12); no data means today's default. Still assumed, until that data says otherwise: frontier tier
    is Fable 5.2, Opus 5.5 and GPT-6 Astra; Sonnet 5.5 and below, and local models, keep full briefs.
16. **Call bound.** May a frontier lane run a shell call past the default bound (240 seconds until measured) when
    its meter shows that is cheaper? (a) Yes, freely, each override recorded and scored (assumed). (b) Yes, up to a
    ceiling you set. (c) No, the bound stays hard for every tier.
17. **Shorter rule files.** May the record sections of `AGENTS.md` (District Manager, hourly workforce, bootstrap)
    move out of the file every session reads? (a) Yes, to a records file read only when needed, with the
    instruction contract test changed in the same commit (assumed). (b) No, keep one file. (c) Keep the file and
    add a short rules-only file for briefs and helper lanes.
18. **Checkpoints and secrets.** Where do per-turn checkpoints go? (a) Local hidden refs, pruned; the saver's
    regular push stays the copy that survives a lost disk (assumed). (b) Pushed to a visible work-in-progress
    branch of a private repository, as the runner does (not possible in this public repository). (c) Pushed to
    hidden refs on a separate private remote. (d) Local, plus a second local copy on another drive.
    Where do secret values live? (a) Only in each provider tool's own sign-in store, the harness keeping a
    fingerprint, as the runner does for sign-ins (assumed; enough while decision 3 stands). (b) Under a different
    operating-system user behind a local forwarder that adds the key, as the runner does for metered keys.
    (c) The operating system's credential store under the same user (any lane of that user can read it).
    (d) An encrypted file whose key sits in the operating system's store or in hardware.
19. **A loop the harness owns.** Build `transports.loop` (the harness calls the model itself: one shell tool, a
    transcript the model edits, a meter after every request)? (a) Yes, for local models first, in wave 6
    (assumed; it takes that a local model is not the "model API fallback" HA forbids). (b) Only if decision 3
    allows metered keys. (c) No; the vendors' assistants only.

## 7. Risks

- **Two authorities during migration.** If the old runner and the harness both drive the main session, a message can
  be sent twice or an account used by both. Mitigation: wave 5 starts with a non-coordinating second session, account
  leases are shared from the first day, and the main session moves once, with a way back.
- **Fences do not reach direct file edits.** A command-line assistant edits its work folder itself. The broker's
  epoch checks cover store and project-database operations only; git work relies on folder ownership and guarded
  pushes. A design check must confirm this split before wave 4.
- **Private details in a public repository.** Paths, account names, prompts and queue contents must stay in private
  profiles. Mitigation: the saver's private-path refusal, a pre-publication scan in the self-check, and decision 4.
- **Provider changes.** Web pages, command-line assistants and their usage reports change without notice, and each
  provider's terms and limits for unattended use are the owner's to confirm. Mitigation: discovery reads only the
  product's own controls and stops admission when one is missing; fakes never count as live acceptance.
- **Remote surface.** The dashboard takes over message and file intake from a hardened page. Its checks (sign-in
  before any body is read, content-type checks, storage outside projects, folder-swap protection on Windows) must be
  carried over case by case, with the full independent check.
- **Update can strand the machine.** Mitigation: all-or-nothing install, a rollback target, a hold that always
  expires, turn-boundary restarts.
- **One writer for SQLite.** Several lane processes must not write the store directly. Mitigation: the supervisor is
  the only writer; lanes send requests.
- **Small machine.** Memory admission and parking are settings measured on the real machine, not guesses.
- **Scope.** Reverse engineering stays HA's primary goal. The harness is infrastructure for it; it is not a universal
  plugin system and not a port to another assistant. Mitigation: each wave must leave the specialist tools and their
  checks untouched and measurably no slower.
- **The AI supervisor multiplies a mistake.** A wrong assignment reaches several lanes before anyone reads it.
  There is no shadow stage (decision 12). Mitigation: it is off until the owner turns it on and can be turned off
  without stopping a lane; plan release is gated by an independent check or the owner; hop ceiling and rate cap
  are code; every action is journaled and its reversals counted; it can never accept work, merge or decide an
  owner item.
- **A local model as supervisor decides worse.** Lower tiers lose without scaffolding (3.12). Mitigation: the
  fuller profile, the same closed tools, and the reversal count per model as the data that keeps or removes it.
- **One shell reaches everything the lane's user can.** A tool list is no limit once there is a shell, and a
  model-written script is code nobody checked. Mitigation: limits sit in operating-system rights, folder
  ownership, missing credentials for protected actions and the controller's checks; scripts stay in the lane's
  folder and become shared only through `learning`'s evaluation; lower tiers keep the vendor's tools and bounds.
- **A model that overrides the call bound can guess wrong, and a pruned transcript can lose what was needed.**
  Mitigation: each override is scored against its alternative and a tier that loses keeps the hard bound; the
  unpruned turns stay in a journal the lane cannot edit.
- **The supervisor is steered by what it reads.** Lane reports and repository text are data, but a model can still
  be misled. Mitigation: it holds no grants, its Act list is closed, and its messages never carry the owner's
  authority.
- **Less prompt, fewer rules followed.** RE-Wizard's history is of rules forgotten after context summaries; Freehand
  argues for fewer reminders. Mitigation: move a rule into code before taking it out of a prompt, change one tier at
  a time, and compare checked results, not impressions.
- **Borrowed numbers.** Freehand's results are another team's benchmarks, partly single runs, at list prices; the
  cache ratios in 3.12 are list ratios. Mitigation: every figure there is a setting and a thing to measure.
- **Hooks and checkpoints in work folders.** A hook that fails closed can stop a lane when the controller is down; a
  hidden ref can keep a file that should not have been saved; a checkpoint that exists only on one disk is lost
  with it (the runner's own disk incident is why it pushes). Mitigation: the hooks fail closed only in lane
  folders; checkpoints obey the saver's never-save list and are never pushed to a public repository; the saver's
  regular push stays the durable copy (decision 18).
- **This design's picture of the runner can be wrong.** It rests on one reader's map, made by search and partial
  reading. Mitigation: the owner's correction wins; the runner's own tests are the baseline for every merged part.
- **Windows-only behaviour.** Background sessions, file locks, path rules and line endings differ from Linux. Every
  wave has a Windows pre-flight (`AGENTS.md`, "Windows pitfalls").

## 8. What this document is not

Not an implementation, not evidence that any part works, not a release plan and not permission to start. It was
written from HA's source and documents and from a reading of the runner's documentation and code structure; no code
of the runner, no private path, account name or task identifier is reproduced here. The additions of 8 December
2026 were written from the agent-hub survey (not from a fresh reading of its code) and from the Freehand project
page; none of agent-hub's code is reproduced, and none of Freehand's figures has been reproduced by HA.
The second revision of 8 December 2026 was written from a reader's map of the runner at its newest version; the
map was made by searching and reading parts, not every line, and is not itself checked. The runner is described
here by what it does, in this document's own words.
