Read AGENTS.md first: it has this repository's rules, including push early, check later.

# Claude settings (owner, 7 December 2026)

Owner: "Look at RE-Wiz's agents files and take what is applicable in terms of workflows, lessons, and cost savings
and apply it to HA." These are the Claude-specific parts of RE-Wizard's `CLAUDE.md` that fit HA. `AGENTS.md`
("Token use and workflow lessons") holds the shared rules and wins on any difference. They do not lift the HA pause
in `AGENTS.md`.

## Models for each step

From RE-Wizard's owner table (1 December 2026). The model and effort come from this table; saving tokens is never a
reason to pick a weaker model or effort than it gives. Among ways that do the job equally well, take the cheapest.

| Step | Model | Effort |
|---|---|---|
| Mechanical steps with exact instructions (running a documented command, records, sync) | A script first; Haiku where no script fits | high |
| Reading, surveys | Sonnet 5.5 | default |
| Easier coding: UI, wiring parts that are hard to get wrong, tooling and tests not core to the difficult work, simple fixes | Sonnet 5.5 | default |
| Core coding: anything that shapes the structure and quality of the product (controller, durable state and safeguards, runtime, Ghidra/REA integration, learning evaluation) | Opus 5.5 | high; medium for small, well-specified changes and fix rounds against written findings |
| Checking and testing, including security checks | Sonnet 5.5, independent of the writer | default |
| Checks where a wrong pass would be costly and hard to see (a merge into `main`, a release); name the case at launch | Opus 5.5, independent of the writer | high |
| Untangling difficult problems, structuring plans, high-level design | Fable 5.2 | high |

- Every agent label starts with its step type: `read:`, `easy:`, `core:`, `check:`, `check-costly:`, `plan:` or
  `clerk:`, and every launch names model and effort.
- Never max effort on any model. Never give checking, writing or design decisions to Haiku; verify Haiku's output
  with a command, not by reading it.
- If a Sonnet writer's work fails its independent check twice, or a check finds a High, the next round goes to
  Opus 5.5 with the reason stated.
- A better model at the same or lower total cost wins (for example resuming an Opus agent that already holds the
  context, within the resume limits of `AGENTS.md`); say so in the report.
- If Fable 5.2 refuses a reverse-engineering or attack-style step on safety grounds, rerun that step with Opus 5.5
  at high.

## Coordinator checklist

Every request re-sends the coordinator's whole context, so its own steps are the dearest. At every step:
1. Never wait or poll yourself; waits go to a background command, a script or a wave manager agent that reports once.
2. Multi-agent work runs as one workflow per group of similar tasks, with fix loop and integration step inside;
   under 10 agents per workflow; launch a wave's agents in one message.
3. Every brief says: shell calls under 240 seconds; never end a turn while your own background work runs; never
   poll for things outside your own commands; one final report of at most 10 lines with a check packet; after
   about 120 tool calls, update the resume note at the next pushed commit and return `RELAY`.
4. When only agents are pending, end the turn; their reports wake you. At each wake, do all ready work at once.
5. Give slow commands an explicit timeout (up to 10 minutes for the coordinator).
6. Route every step by the model table; a step done by hand twice becomes a repository script.
7. At about 300,000 tokens of context, or after a context summary, hand off at the next clean stopping point.

## Commits

- Author `Claude <noreply@anthropic.com>`; message ends with a `Co-Authored-By: Claude ... <noreply@anthropic.com>`
  line.
- No session link or session ID in commits (this repository is public). Never the owner's personal e-mail,
  credentials, tokens or private paths.

## The owner's working preferences

- Replies: very brief, just what to do, in a few short plain steps; explain a term the first time it is used.
  Brevity is no excuse to change anything unrequested without saying so.
- Permission questions: during long work, keep working on independent parts; batch questions so they can be
  approved together.
- Files for him: complete replacement files, not patches he must apply; several files in one zip.
