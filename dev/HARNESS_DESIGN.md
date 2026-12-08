# Harness design: Hivemind Assembly combined with the unattended session runner

**Status: a design, not an implementation. CHECKS PENDING.** Written 7 December 2026 at the owner's request ("Ultimately,
HA is going to combine with my current REW runner and to form a new harness. Use a Fable agent to design the
combination and update the agent files."). It changes no code, workflow or schedule. **HA development remains
PAUSED** (`AGENTS.md`); nothing here lifts the pause, and no wave below starts before the owner says so (decision 1).

Terms, once: a **session** is one long-lived assistant conversation working on one project; the runner calls a session
slot a **lane**. A **turn** is one request and the assistant's reply to it. A **wake** is anything that starts a new
turn. The **test host** is a machine that runs queued tests without an assistant. The **runner** is the owner's
private program that keeps assistant sessions working unattended; its code is not in this repository and is described
here in this document's own words only.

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

## 5. Migration order

Nothing starts before decision 1. Each wave runs as: fix the joining interfaces, then one writer per part at the same
time, an independent check of each part as it lands, a pre-flight on Windows, one check of the joined result. The
runner's existing tests (it has fakes for both assistants and its page) are the behaviour baseline: each merged
module must pass the equivalent cases before it replaces anything.

| Wave | Content | Can run in parallel | Depends on |
|---|---|---|---|
| 0 | Owner decisions; interface texts for Transport, lane record, account lease, watch item, work row; store schema plan; list of baseline cases | The interface texts, by different writers | Decision 1 |
| 1 | (a) `transports.cli` with a fake assistant; (b) accounts merged into policy; (c) `automation.watch` and the wake policy; (d) `core.runslots`; (e) `core.workqueue` contract and receipts; (f) read-only lane views in the dashboard | All six | Wave 0 |
| 2 | (a) `automation.lanes` and `turnloop`; (b) store records and the marker-file input edge; (c) `core.saver`; then (d) `automation.handoff` | a, b, c together; d after a | Wave 1 a, b |
| 3 | (a) dashboard actions, attachments, notifications; (b) update with hold and rollback; (c) project provisioning; (d) `transports.browser` wrapper | All four | Wave 2 |
| 4 | (a) broker tools over MCP with epochs for CLI lanes; (b) cross-provider checks of lane work; (c) goal budgets per lane turn; (d) learning intake from traces | All four | Waves 2 and 3 d |
| 5 | Cutover on the owner's machine: the harness runs a second, non-coordinating session beside the old runner; then takes the main session; the old runner stays installed as the way back until a set number of clean days; then the input edge and the old page are retired | No | Wave 4, a live acceptance on Windows |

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
- **Windows-only behaviour.** Background sessions, file locks, path rules and line endings differ from Linux. Every
  wave has a Windows pre-flight (`AGENTS.md`, "Windows pitfalls").

## 8. What this document is not

Not an implementation, not evidence that any part works, not a release plan and not permission to start. It was
written from HA's source and documents and from a reading of the runner's documentation and code structure; no code
of the runner, no private path, account name or task identifier is reproduced here.
