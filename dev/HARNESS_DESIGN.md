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
| Account rotation | A numbered table of accounts in tiers (subscriptions first, then optional metered keys, then a second provider's plan); the first usable account that no other session holds is taken; an out-of-usage mark is shared; the runner returns to a better tier at a safe boundary; a lease stops two sessions from using one account unless the owner allows it |
| Update hold | A marker with an end time, written by the coordinator while its agents work, defers the runner's self-update; it always expires and never blocks stop, hand-off or wakes |
| Hand-off | A button or a file asks a session to save, write its notes and report ready or busy; when idle the runner closes the conversation and opens a fresh one that reads the notes; a give-up time means nothing is ever cut off |
| Phone page | A small page on the owner's private network: sign-in with remembered devices, the assistant's recent replies, a message box with attachments (strict type and size checks, stored outside projects, never opened or run by the page), a session strip, buttons for stop, pause, interrupt, hand-off and update, phone notifications when the assistant needs the owner |
| Projects | Switches a session between projects after a save turn; makes a new project folder and, on request, a new private repository through the machine's own sign-in, never through an assistant account |
| Save loop | A background saver commits and pushes unfinished work from every work folder every few minutes to a work-in-progress branch, under one lock, with a list of what could not be saved |
| Work queue for the test host | Test rows pinned to an exact commit and exact file hashes, queued for a separate worker on a test machine; receipts keyed by file hashes so an identical run is never repeated; held and ready states; a standing low-priority backlog |
| Run slots | A machine-wide queue so heavy runs never overlap, plus detached start and bounded wait so no assistant call runs long |
| Guarded release | One tool merges a checked branch, runs the named tests on the result, pushes only if the target has not moved, and reads the result back |
| Guards | Deny rules that keep a session out of folders it does not own; a clone guard; a watchdog; a self-check script for the common mistakes |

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

## 2. Core architecture

The harness is HA's modular monolith with the runner's supervisor moved inside it. **The controller and store stay
the single authority for state, leases and acceptance; the runner's unattended session machinery becomes a set of
`automation` modules that ask the controller before they act.** A session is a lane: a child process that drives one
assistant through a transport, owns no state of its own that matters after a crash, and reaches projects and tools
only through the broker or through a work folder it holds the writer lease for.

```
application   dashboard (lanes, messages, uploads, accounts, hand-off, update), setup, remote access
     |
automation    lanes (supervisor)  turnloop  transports{browser, cli}  accounts+policy
     |        watch (token-free)  handoff   team/checking (existing)  recovery (existing)
     |        supervisor (an AI lane with narrow tools, 3.10)  scaffold profiles and meter (3.12)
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
  lane in the owner's order is parked after a save turn and returns by itself. Figures are settings, not code.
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
- Credentials stay where they are now: in the provider's own sign-in store or a separate key holder. The store
  holds references and salted fingerprints only.

### 3.4 `automation.turnloop` (from the runner's turn loop)

- After each turn it reads the assistant's end-of-turn word and acts: continue, wait N minutes, watch, wait for the
  owner. A missing or malformed word falls back to a long timer, never to a busy loop.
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
  pause, interrupt, update. Phone notifications when a lane needs the owner. One sign-in through
  `integrations.remote_access` device pairing.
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
writer lease and has no project work folder.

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
- It is optional. With the supervisor stopped, out of usage or wrong, every lane works as in 3.1 to 3.6 and the
  owner's list still fills from store queries. Nothing is built to wait for it.

**Relation to the coordinator.** The coordinator of the provider files works inside one project lane: it holds that
project's writer lease, launches the transport's inner agents, integrates and saves. The AI supervisor works between
lanes and never inside a project. That gives three levels: the AI supervisor, one coordinator per project lane, and
each lane's inner agents. The expected gain is cost and the owner's attention: a wake that a closed action answers
(queue the next rows, ask for the check, park an idle lane) is handled in the supervisor's small context and not in
a coordinator's large one, and the owner reads one list, not every lane. This is a hypothesis. The harness measures
it: tokens per wake handled by each, wakes passed on to a coordinator, and supervisor decisions the owner or a
coordinator reversed. Whether coordinators later shrink into workers that take tasks straight from the supervisor is
decision 14.

**Model tier.** A top tier. Assignment and next-step decisions shape the whole product, a wrong one is costly and
hard to see, and this lane runs with the least scaffolding, which is where lower tiers lose (3.12). Proposed for
Claude: Opus 5.5 at high as the standing supervisor, and a plan it cannot untangle goes to Fable 5.2 as a `plan:`
step under the existing table; for Codex, the coordination tier of `CODEX.md`. Never a clerical tier (decision 13).

**Stages (decision 12).** (1) Shadow: it reads and records what it would do; nothing acts; the record is compared
with what the owner and the coordinators did. (2) Closed actions: the Act list, with plan release gated as above.
(3) Fewer coordinators, only by a later owner decision.

### 3.11 Taken from agent-hub (survey of 8 December 2026)

Patterns only, rewritten for HA's controller; no code of agent-hub (MIT) is copied. Reasons and source files are in
`dev/surveys/AGENT_HUB_SURVEY.md`, whose claims are still unchecked.

| Feature, as adapted | Module | Wave |
|---|---|---|
| **Runaway-chain guard.** Every message between lanes carries a hop count kept in the store event, not in the text. At a ceiling the chain stops, one notice goes on the owner's list with the leases the stopped lane holds, and only the owner resumes it. A rate cap per lane (turns started by other lanes per minute, queue length) backs it | `automation.turnloop`, `automation.event_inbox` | 2a |
| **Per-turn checkpoints.** After each turn the lane's work folder is saved as a commit on a hidden ref, built with a temporary index, so no branch and no staging area is touched; a lane or the owner can rewind its own folder to a turn. Checkpoints stay local and are pruned (decision 18) | `core.saver` | 2c |
| **Store snapshots.** SQLite's own online copy into a new file, on a timer and before every schema change; lane tokens excluded | `core.store` | 1g |
| **Guards that ask the controller.** A pre-commit hook in every lane work folder, and a pre-edit hook where the transport has one, ask the controller whether this lane may change these paths. In a lane folder they refuse when the controller cannot be reached; an existing foreign hook is never replaced | `automation.lanes`, `transports.cli` | 4a |
| **The owner's list ("needs you").** One list built from store queries: owner questions, proposals, lanes paused at a cap, at the hop ceiling or on a sign-in error, leases about to expire, unmerged work folders, failed saves. An owner decision has three outcomes: approved, changes requested (with a note), rejected | store queries in `core`; dashboard | 1f view, 3a actions |
| **Lane tokens.** One token per lane, bound to lane id and epoch, stored hashed, given once to the lane process; a lane cannot act as another | `automation.lanes` | 2a |
| **Secret references with an allow-list and a log.** Values stay in the operating system's credential store; the store holds, per secret, which lanes may read it and a row for every read. Environment files are never copied into work folders | `automation.accounts` | 1b |
| **Pause at a cap, with an alert.** A lane that reaches its budget share stops at the turn boundary and goes on the owner's list. Caps are in plan terms (allowance windows, tokens), since HA has no metered keys (decision 3) | `core.goals`, `automation.lanes` | 4c |
| **One usage row per turn:** lane, model, tokens in (cached and not), tokens out, duration, whether it ended well. The meter (3.12) and the usage report read it | store; `automation.turnloop` | 1b |
| **Sign-in errors stop the lane.** An authentication failure is not retried; the lane stops and goes on the owner's list. Another account is tried only if the failed turn had produced no output yet | `automation.transports`, `automation.accounts` | 1a, 1b |
| **Clean child environment.** A lane started from inside another assistant session gets none of that session's variables; stopping a lane ends its whole process tree | `automation.lanes` | 2a |
| **Leases renew on progress, not presence:** a journal entry, a finished turn or a pushed commit, not a live process | `core.controller` | 2b |
| **Ready list.** A task is ready when all its prerequisites are done; a prerequisite that would close a circle is refused when it is added | `core.workqueue` | 1e |
| **Work-folder safety.** Strict folder-name check, containment under one root, the main checkout is never removed, a merge that conflicts aborts itself | `core.saver`, release step | 2c |
| **Protected actions as a backstop.** Push, publish and release are refused for lanes by operation (no credential, no route); a command-text pattern list is only a second line, since patterns miss routes | `transports.cli` | 3 |
| **Redacted replay** of a lane's turns for the owner and as `learning` input | dashboard, `learning` | 4d |

Not taken: the chat room and mention routing (other agents' text would become instruction), its lease table (HA's
fences are stronger), long-poll wakes (the watch is better unattended), fallback to another model inside a turn (a
different model is a different route under `automation.policy`), timed routines, injected memory files, blind
comparison, invite links, outside webhooks, auto-approve modes, the agent-to-agent protocol endpoint.

### 3.12 Scaffolding by model strength (lessons from Microsoft's Freehand)

Source: the Freehand project page (microsoft.github.io/FreeHand) and paper (arXiv 2612.02442). Its rule: "give the
model a shell, its own memory, and a meter—and let it decide everything else"; "As models grow stronger, the best
harness is the one that decides the least." What it kept: a runtime prompt of about 200 words with no workflows,
behaviour rules or reminders; one shell tool whose timeout the model sets per command; the conversation as a file
the model prunes itself; one meter line after each turn. Reported results: on frontier models it beat each vendor's
own harness in all 11 settings, by 5.1 points on average at 49% lower cost; on lower-tier models the vendors'
harnesses won by 5.1 to 6.7 points. Limits of the evidence: some cases are single runs, costs are list prices, and
the page says nothing about sandboxing. HA takes the lessons as hypotheses to measure, not as results.

**What "decides the least" does not cover.** Scaffolding is help with *how* to work: steps, reminders, presets,
fixed timeouts, forced compaction. Authority is *what a lane may affect*: fences, leases, caps, owner-only
decisions, privacy, the untrusted-text rule, independent acceptance. This section thins the first for strong models
and leaves the second alone. A rule the controller enforces needs no prompt text; that is the preferred way to
shorten a prompt.

- **Scaffold profiles (data, beside the model routing presets of 3.9).** Each model tier has a profile:
  - *Frontier tier* (assumed: the tiers the provider files give core coding, planning and coordination; decision
    15): a short runtime prompt saying only how the harness works (end-of-turn word, where notes and the meter are,
    how to ask for a hand-off); no injected reminders; briefs that give the goal, the paths, the limits, the done
    criteria and the report form, with rules cited by path; the lane sets its own waits, pruning and hand-off.
  - *Lower tiers*: as today. Step-by-step briefs, checklists, fixed call bounds, hand-off at a fixed context size.
  - A tier moves between profiles only on HA's own measurement (same tasks, both profiles, checked results).
- **Prompt budgets.** The harness counts the tokens of each lane's static prefix (runtime prompt, rule files read at
  start, tool descriptions) and of each brief, records them per turn and shows them in the usage report. Budgets are
  settings; proposed start: runtime prompt at most 300 words, a frontier brief at most 400 words plus paths.
  Freehand measured a static prefix of about 0.35K tokens against about 15.1K for a vendor harness, and a benign
  task refused in 10 of 10 runs under a prompt of over 3,000 words that passed 10 of 10 under the short one. HA's
  own rule files are the largest part of its prefix (decision 17).
- **The meter.** After each turn `automation.turnloop` adds one line to the next message it sends the lane: turn
  number, context size and how much of it was read from cache, tokens in and out so far, share of the allowance
  window, time elapsed, length of the last call. It comes from the transport's usage events and the usage row (3.11).
  HA shows plan usage, not money, while decision 3 stands. The transport's inner agents get a meter only where the
  transport exposes one.
- **Waits set by the model, bounded by measurement.** `core.runslots` gives a blocking wait that returns the moment
  the run ends; the lane chooses the bound up to a ceiling in its profile. The ceiling follows from the cache
  arithmetic below, not from a fixed number.
- **Context managed by the model.** A frontier lane sees its context size and cost in the meter and decides when to
  drop stale output or ask for a hand-off; a hard ceiling stays as a backstop. Honest limit: a command-line
  transport does not let the assistant edit its own transcript, so there "pruning" means a hand-off with notes the
  lane wrote, or the vendor's own compaction when the lane asks. A transcript the lane edits as a file needs a
  transport whose loop the harness owns (decision 15).
- **Documents.** A large document is converted to text once, in the lane's own folder, and searched; it is never
  re-sent with every call (Freehand: $13.09 against $2.66 for the same score). The dashboard still never opens or
  runs an attachment; the lane converts it.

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
altogether. The existing rule (rounds of at most 230 seconds, stop after 10 and let a script wait) sits just under
the break-even and stays the default for agents on a 5-minute cache. What changes in the harness: the bound is the
lane's measured cache lifetime less a margin, not a constant; a lane may choose one long call when its expected wait
is past the break-even and no token-free wait exists (decision 16).

To decide, the harness measures per transport and account: the real cache lifetime (cached against uncached input
on the first request after a gap of known length); how a cache write and a cached read count against the allowance
window; the context size at each wait; the tokens each round adds; and how long each kind of run takes (work-queue
receipts already hold durations). The meter shows a lost cache on the next line, so a lane sees the cost of its own
long call.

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
| Runner metered-key accounts and key holder | Not carried over (decision 3); the key holder stays a separate private program either way |
| Run slots, work queue, save loop, guarded release | Rebuilt as `core.runslots`, `core.workqueue`, `core.saver` and a release step; the private tools keep running until cutover |
| Test-host worker | Stays separate; the harness is its client |
| Project-specific names, paths, prompts and roles in the runner | Become project profiles (data) |
| The owner as the only one who reads every lane and assigns work | Kept as the authority; routine triage and assignment may go to the AI supervisor lane (3.10), which is optional |
| The coordinator role of the provider files | Kept, one per project lane, under the AI supervisor (decision 14) |
| agent-hub | Not embedded; sixteen patterns rewritten for the controller (3.11) |
| Fixed 240-second call bound; hand-off at a fixed context size; long briefs for every model | Kept for lower tiers and as the default until measured; per-tier scaffold profiles, a measured call bound and the meter for frontier lanes (3.12; decisions 15, 16) |

## 5. Migration order

Nothing starts before decision 1. Each wave runs as: fix the joining interfaces, then one writer per part at the same
time, an independent check of each part as it lands, a pre-flight on Windows, one check of the joined result. The
runner's existing tests (it has fakes for both assistants and its page) are the behaviour baseline: each merged
module must pass the equivalent cases before it replaces anything.

| Wave | Content | Can run in parallel | Depends on |
|---|---|---|---|
| 0 | Owner decisions; interface texts for Transport, lane record, account lease, watch item, work row, usage row, meter line, scaffold profile, owner's-list item and the AI supervisor's tool list; store schema plan; list of baseline cases | The interface texts, by different writers | Decision 1 |
| 1 | (a) `transports.cli` with a fake assistant, sign-in errors stop the lane; (b) accounts merged into policy, secret allow-list and read log, the usage row; (c) `automation.watch` and the wake policy; (d) `core.runslots` with the blocking wait; (e) `core.workqueue` contract, receipts and ready list; (f) read-only lane views and the owner's list in the dashboard; (g) store snapshots | All seven | Wave 0 |
| 2 | (a) `automation.lanes` and `turnloop`, with lane tokens, clean child environment, hop ceiling and rate cap, the meter and scaffold profiles; (b) store records, leases renewed on progress, and the marker-file input edge; (c) `core.saver` with per-turn checkpoints and work-folder safety; then (d) `automation.handoff` | a, b, c together; d after a | Wave 1 a, b |
| 3 | (a) dashboard actions (owner decisions with three outcomes), attachments, notifications; (b) update with hold and rollback; (c) project provisioning; (d) `transports.browser` wrapper | All four | Wave 2 |
| 4 | (a) broker tools over MCP with epochs for CLI lanes, and the pre-commit and pre-edit guards; (b) cross-provider checks of lane work; (c) goal budgets per lane turn, pause at a cap; (d) learning intake from traces and redacted replay; (e) the AI supervisor lane in shadow stage | All five | Waves 2 and 3 d |
| 5 | Cutover on the owner's machine: the harness runs a second, non-coordinating session beside the old runner; then takes the main session; the old runner stays installed as the way back until a set number of clean days; then the input edge and the old page are retired | No | Wave 4, a live acceptance on Windows |
| 6 | The AI supervisor's closed actions (3.10, stage 2), after an independent check of its shadow record; the measured call bound and frontier scaffold profiles replace the fixed ones where HA's own measurements support it | The two parts | Wave 5; decisions 12, 15, 16 |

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
12. **AI supervisor.** Add the AI supervisor lane of section 3.10? If yes, start it in shadow stage (it only records
    what it would do) and give it the closed actions after its record is checked (assumed), or let it act from the
    start?
13. **Its model.** Opus 5.5 at high as the standing supervisor, with hard plans sent to Fable 5.2 as a plan step
    (assumed), or Fable 5.2 itself? For Codex, the coordination tier (assumed).
14. **Coordinators.** Keep one coordinator per project lane under the supervisor (assumed), or aim for the supervisor
    to assign tasks straight to workers once stage 2 has a clean record?
15. **Less scaffolding for strong models.** May frontier-tier lanes run on a short runtime prompt and short briefs
    and set their own waits, pruning and hand-off, with every authority rule unchanged (assumed yes, each tier moved
    only on HA's own measurement)? Which models count as frontier tier (assumed: Fable 5.2, Opus 5.5 and GPT-6
    Astra; Sonnet 5.5 and below keep full briefs until measured)? And is a transport whose transcript the lane can
    edit worth building (assumed: not before wave 6)?
16. **Call bound.** Replace the fixed 240 seconds by each lane's measured cache lifetime less a margin, and allow one
    long call when the expected wait is past about 12 rounds and nothing token-free can wait (assumed yes, once
    measured; until then the 240-second rule stands unchanged)?
17. **Shorter rule files.** `AGENTS.md` is about 950 lines and every session reads all of it; much of it is records
    (District Manager, hourly workforce, bootstrap). May the record sections move to a records file that is read only
    when needed, so the live rules fit a prompt budget (assumed yes; it needs a change to the instruction contract
    test, so it was not done here)?
18. **Checkpoints and secrets.** Per-turn checkpoints stay on this machine and are pruned (assumed), or are pushed
    to a private place? Secret values in the operating system's credential store (assumed)?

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
  Mitigation: shadow stage first; plan release gated by an independent check or the owner; hop ceiling, rate cap
  and budget pause are code; it can never accept work, merge or decide an owner item; it is optional.
- **The supervisor is steered by what it reads.** Lane reports and repository text are data, but a model can still
  be misled. Mitigation: it holds no grants, its Act list is closed, and its messages never carry the owner's
  authority.
- **Less prompt, fewer rules followed.** RE-Wizard's history is of rules forgotten after context summaries; Freehand
  argues for fewer reminders. Mitigation: move a rule into code before taking it out of a prompt, change one tier at
  a time, and compare checked results, not impressions.
- **Borrowed numbers.** Freehand's results are another team's benchmarks, partly single runs, at list prices; the
  cache ratios in 3.12 are list ratios. Mitigation: every figure there is a setting and a thing to measure.
- **Hooks and checkpoints in work folders.** A hook that fails closed can stop a lane when the controller is down; a
  hidden ref can keep a file that should not have been saved. Mitigation: the hooks fail closed only in lane
  folders, checkpoints stay local, are pruned and obey the saver's never-save list.
- **Windows-only behaviour.** Background sessions, file locks, path rules and line endings differ from Linux. Every
  wave has a Windows pre-flight (`AGENTS.md`, "Windows pitfalls").

## 8. What this document is not

Not an implementation, not evidence that any part works, not a release plan and not permission to start. It was
written from HA's source and documents and from a reading of the runner's documentation and code structure; no code
of the runner, no private path, account name or task identifier is reproduced here. The additions of 8 December
2026 were written from the agent-hub survey (not from a fresh reading of its code) and from the Freehand project
page; none of agent-hub's code is reproduced, and none of Freehand's figures has been reproduced by HA.
