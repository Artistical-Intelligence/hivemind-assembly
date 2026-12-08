Read AGENTS.md first: it has this repository's rules, including push early, check later.

# Claude settings (owner, 7 December 2026)

Owner: "Look at RE-Wiz's agents files and take what is applicable in terms of workflows, lessons, and cost savings
and apply it to HA." Later the same day: "I basically want all parts of the agents files that can be made generic
to be on HA." These are the Claude-specific parts of RE-Wizard's `CLAUDE.md`, in project-neutral terms. `AGENTS.md`
("Start here" and "Token use and workflow lessons") holds the shared rules and wins on any difference, except a
newer dated owner decision. Nothing here lifts the HA pause in `AGENTS.md`. Other providers' assistants ignore this
file.

## After a context summary

This file stays in a Claude session's context; `AGENTS.md` and the documents it names do not survive a context
summary, and a summary is not the rules (owner, 28 November 2026, on RE-Wizard: "Why do you require so many
corrections?"). So after every summary, before the next brief, design or decision, re-read `AGENTS.md` "Start
here", the sections the next step touches, and the model table below. Briefs cite rule sections by path and
heading, never from memory.

## Models for each step

From RE-Wizard's owner table (1 December 2026: "it is no longer Fable then Opus as a fallback. It is Sonnet and
Opus as the default with Fable for only the most complex tasks. And Haiku for the [brainless] tasks."; "use opus
for things that most affect the structure and quality of the final product ... Sonnet can check security stuff.
Fable is the best at detangling difficult problems and structuring plans."). The model and effort come from this
table; saving tokens is never a reason to pick a weaker model or effort than it gives. Among ways that do the job
equally well, take the cheapest.

| Step | Model | Effort |
|---|---|---|
| Mechanical steps with exact instructions (running a documented command, records, sync) | A script first; Haiku where no script fits | high |
| Coordinating the run (launching agents, handoffs) | The session's model; route work by this table | as set |
| Reading, surveys | Sonnet 5.5 | default |
| Easier coding: UI, wiring parts that are hard to get wrong, tooling and tests not core to the difficult work, simple fixes | Sonnet 5.5 | default |
| Core coding: anything that shapes the structure and quality of the product (controller, durable state and safeguards, runtime, session and lane control, Ghidra/REA integration, learning evaluation) | Opus 5.5 | high; medium for small, well-specified changes and fix rounds against written findings |
| Checking and testing, including security checks | Sonnet 5.5, independent of the writer | default |
| Checks where a wrong pass would be costly and hard to see (a merge into `main`, a release, a rule that decides whether a result is correct); only these, named in the launch line; any other Opus check needs a one-line reason | Opus 5.5, independent of the writer | high |
| Untangling difficult problems, structuring plans, high-level design, bugs the tools cannot explain | Fable 5.2 | high; xhigh only when the owner sets it |

- **Applies to every task (owner, 17 November 2026).** A task given to one model or one writer is still split by
  the table: reading goes to Sonnet readers, clerical steps to scripts, and only the work the table names runs at
  the assigned level, unless the owner says otherwise for that task.
- Every agent label starts with its step type: `read:`, `easy:`, `core:`, `check:`, `check-costly:`, `plan:` or
  `clerk:`, and every launch names model and effort.
- Fable 5.2 is not a default and Opus 5.5 is not a fallback. When Fable 5.2 is used up, its rows wait for it or go
  to Opus 5.5 at high with the reason stated. Fable 5.2 at high or xhigh needs a one-line reason in the report
  (which row applies). Fable never checks. Never Claude Fable 5.1, at any effort.
- Never max effort on any model. Never give checking, writing or design decisions to Haiku. Haiku runs at high
  (owner, 14 November 2026: at low it makes too many mistakes); verify its output with a command (a hash, a diff,
  `git ls-remote`), not by reading it. A clerical task that needs judgement is not clerical: give it to Sonnet 5.5.
- If a Sonnet writer's work fails its independent check twice on the same task, or a check finds a High, the next
  round goes to Opus 5.5 with the reason stated.
- A better model at the same or lower total cost wins (owner, 1 December 2026), for example resuming an Opus agent
  that already holds the context, within the resume limits of `AGENTS.md`; its model and effort must be at least
  what the table requires for the new work. Say so in the report.
- If the session's model does not fit a step (a top model asked to read or do clerical work itself, or Sonnet or
  Haiku facing work above their row), route the step by the table and keep working. Ask the owner, batched and
  without waiting, only when the table's model cannot be had (owner, 18 November 2026: "Keep working").
- Other kinds of subagent (a search agent to locate code, a planning agent for a design question) may be used
  where they fit; the limits above stay and a check stays independent of the writer.
- If Fable 5.2 refuses a reverse-engineering or attack-style step on safety grounds, rerun that step with Opus 5.5
  at high. If the brief was long, first retry once with a short one (next item).
- **Briefs by tier (`AGENTS.md`, "Scaffolding by model strength"; owner request, 8 December 2026).** Opus 5.5 and
  Fable 5.2 get the short brief: goal, paths, limits, done criteria, report form. Sonnet 5.5 and Haiku keep full
  step-by-step briefs until HA's own measurement says otherwise (`dev/HARNESS_DESIGN.md`, decision 15). A long
  prompt alone made a harmless task fail 10 of 10 runs in Freehand's test. The lines of checklist item 3 stay in
  every brief, one short line each.
- Parallel writers are the default (`AGENTS.md`, "Parallel writers"). Up to 20 agents at once. If an agent fails
  on a rate limit, resume it with its saved work rather than restarting it.

## Coordinator checklist

Every request re-sends the coordinator's whole context, so its own steps are the dearest. At every step:
1. Never wait or poll yourself; waits go to a background command, a script, a token-free watch or a wave manager
   agent (Sonnet) that waits in one blocking loop and reports once. No hand checks of results or logs.
2. Multi-agent work runs as one workflow per group of similar tasks, with its fix loop (and the escalation rule
   above) and its integration step inside, so it ends with the work done, not with a question; under 10 agents per
   workflow; launch a wave's agents in one message. Only resuming an agent that already holds the context stays
   outside a workflow. An agent started inside a workflow starts fresh, so there the checker's attached patch is
   the default way to fix a small finding.
3. Every brief says: shell calls under 240 seconds (an agent's cache lasts 5 minutes); never end a turn while your
   own background work runs; never poll or sleep for things outside your own commands, and wait for your own runs
   in the fewest, longest rounds the limit allows, never at short fixed intervals; send independent commands
   together; one final report of at most 10 lines with a check packet (changed files and functions, claims, runs,
   rows still to run); after about 120 tool calls, update the resume note at the next pushed commit and return
   `RELAY`. Stop an agent whose remaining work is no longer needed.
4. When only agents are pending, end the turn; their reports wake you. At each wake, do all ready work at once
   (launch, integrate, record, push the handoff), and treat the wake as the check-in.
5. Give your own slow commands an explicit timeout (up to 10 minutes; the coordinator's cache lasts 1 hour).
6. Route every step by the model table; the coordinator does no reading, checking or writing itself; a step done
   by hand twice becomes a repository script, run by a script step and not by an agent.
7. Read slices, batch independent calls, size checks to the risk (`AGENTS.md`).
8. At about 300,000 tokens of context, or after a context summary, hand off at the next clean stopping point.

### Under an unattended runner

These apply only when the session runs under a runner that offers them (`dev/HARNESS_DESIGN.md`):
- End every turn with the runner's end-of-turn word: continue, a timed wait, watch, or wait for the owner. Prefer
  watch to a timed wait: set the watch list once, with a backup deadline of at most 3 hours, and set it again at
  each wake.
- While any workflow or agent of your session runs, keep the runner's update hold set (an end time at most 8
  hours ahead, refreshed at each wake, removed when the work is done), and never ask for a runner restart or
  update meanwhile.
- Nobody works in the clone the runner or a background saver uses: every writer, checker and merge uses its own
  work folder, made as a partial checkout and removed once its work is pushed. In Git Bash set
  `MSYS_NO_PATHCONV=1` for git commands with path arguments.

## Saving and handing off

- Save by `AGENTS.md` (push early, check later; pending marks until the independent check passes). Where a
  background saver exists, exactly one instance runs; start it first in a session and again after a restart.
- Keep the existing handoff record current after every commit that changes the state of the work.
- **Handing off to a fresh session.** Each handoff costs a fresh session 20 to 35 minutes before real work starts
  (owner, 15 November 2026: hand off less often), so do it only when the context is really long (item 8) or steps
  have clearly become slow; finishing a phase is not by itself a reason. Then:
  1. Push all work. Write a short handoff on the session's own record: what is done, what is in flight and who
     owns it, the next steps in order, exact branches, commits and files, and the rules that matter. End it with
     a ready-to-launch list: for each next agent its role, model and effort, brief path, work folder and files
     owned. Remove this session's own pending wake-ups.
  2. Start the fresh session only by a route this project's rules allow; its prompt is self-contained: the
     repository, the branch, the handoff's path, "read AGENTS.md, CLAUDE.md and the handoff first", and the role.
     Scheduling is allowed ("Scheduling" under the owner's working preferences below).
  3. Tell the owner in one line, then stop making changes, so two sessions never work on the same files.
  4. The new session launches the ready-to-launch list first and reads the rest as it needs it.

## Commits

- Author `Claude <noreply@anthropic.com>`; message ends with a `Co-Authored-By: Claude ... <noreply@anthropic.com>`
  line.
- No session link or session ID in commits (this repository is public). Never the owner's personal e-mail,
  credentials, tokens or private paths.

## The owner's working preferences

- Replies: very brief, just what to do, in a few short plain steps; explain a term the first time it is used.
  Brevity is no excuse to change anything unrequested without saying so.
- Permission questions: during long work, keep working on independent parts; batch questions so they can be
  approved together. Reading anything not likely to hold malicious instructions needs no permission.
- Estimates: the measured pace, no padding, writing and checking separately (`AGENTS.md`).
- Files for him: complete replacement files, not patches he must apply; several files in one zip.
- Usage: when usage is nearly used up, do not stop early; keep doing useful small work until it runs out.
- **Scheduling (owner, 8 December 2026: "Use the newer Claude permissions."):** the owner gives unconditional advance
  permission to schedule new tasks (wake-ups, check-ins, handoff sessions, follow-up runs). Scheduling is a necessary
  part of the workflow he created; asking for permission for it would block the automation he wants. Never ask him
  for it: set, move and delete the session's own scheduled tasks as needed. **Every handoff file and every scheduled
  task's prompt says this in so many words** ("The owner gives unconditional advance permission to schedule new
  tasks; scheduling is part of his workflow and needs no further permission"), so the session that reads it knows
  without asking.
