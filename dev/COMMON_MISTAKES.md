# Common mistakes checklist

Started 7 December 2026 (owner: "Look at RE-Wiz's agents files and take what is applicable in terms of workflows,
lessons, and cost savings and apply it to HA."). Modelled on RE-Wizard's `Research/Continuation/COMMON_MISTAKES.md`
(owner decision of 7 December 2026: "Any mistake made more than once should be added. Or any that were extremely
costly."). Pointers: `AGENTS.md` "Start here" item 3 and "Token use and workflow lessons", item "Fewer fix rounds"; `CLAUDE.md`;
`CODEX.md`. Entries HA-14 to HA-25 were added the same day (owner: "I basically want all parts of the agents files
that can be made generic to be on HA."). Entries HA-26 to HA-29 (8 December, owner: "Also look into the lessons from
freehand") are measured cases from an outside study, not mistakes made here.

## Purpose

A mistake that a check finds twice should never need a third check. Each entry says what went wrong, what it cost
and what stops it. Where a script can catch it, the entry says so; HA has no self-check script yet, so for now every
entry is a rule for the writer and the checker.

## When to add an entry

- Any mistake made more than once, or any single mistake that was extremely costly (hours of work, a full disk, a
  stopped pipeline, lost work).
- The coordinator or any checker adds it; a writer may propose one in its report.
- Each entry: ID, date, what happened, cost, what prevents it, and the source. Keep entries short. Never delete an
  entry; mark it "fixed in the tool" once a tool makes the mistake impossible.

## How to use it

Writers read this list once per task before hand-in. Checkers look for these mistakes first and cite the entry ID.

## Entries

Entries HA-01 to HA-25 were learned in RE-Wizard (RE-Wizard ID in the Source column) and apply to HA work as well.
HA-26 to HA-29 come from Microsoft's Freehand study (arXiv 2612.02442); rules in `AGENTS.md`, "Scaffolding by model
strength". Dates are 2026.

| ID | Date | What happened | Cost | Prevented by | Source |
|---|---|---|---|---|---|
| HA-01 | 7 Dec (twice) | Writers introduced CRLF line endings into files that use LF. | Two fix rounds. | Keep each file's own line endings; check `git diff` for `\r` before hand-in. | RE-Wizard CM-01 |
| HA-02 | 7 Dec | Test output lost: a long run was piped only through `tail` or backgrounded, so its OK or FAILED line was never seen. | A rerun and a wasted check. | Write every run to a log file, then read the file's last lines; keep the log as the proof. | RE-Wizard CM-02 |
| HA-03 | 7 Dec | A check packet said "tests pass" without the run's OK line. | A check round on an unproven claim. | Quote the log's OK or FAILED line and name the log. | RE-Wizard CM-18 |
| HA-04 | 7 Dec | A test list was narrowed to turn a failure green. | A refused release step. | Never shrink a test list to pass; fix the failure or report it against a baseline. | RE-Wizard CM-03 |
| HA-05 | 6 Dec | A checker force-pushed its own branch. | A rule breach; history at risk. | Never force-push, not even your own branch; make a new commit. | RE-Wizard CM-04 |
| HA-06 | 14 Nov | A failed command left a variable empty, and `git push origin $C:refs/heads/...` deleted a branch on GitHub (restored within a minute). | A deleted branch. | Every push of a computed ref runs under `set -e` and checks the value is 40 hex characters first. | RE-Wizard CM-20 |
| HA-07 | 2-5 Dec | `reset`, `clean` or `sparse-checkout` run in a shared clone (in Git Bash, `/path` arguments were rewritten to `C:/Program Files/Git/path`) broke the clone other processes used. | Three days without unattended runs. | Never run those commands in a clone another process relies on; in Git Bash set `MSYS_NO_PATHCONV=1` for git commands with path arguments. | RE-Wizard CM-05 |
| HA-08 | 2 Dec | A killed git command left a stale `.git/index.lock`; every later save failed. | Part of the same outage. | Do not kill git commands; remove a stale lock only when no git process runs. | RE-Wizard CM-06 |
| HA-09 | 6-7 Dec | Full worktrees and an unbounded scratch clone filled the disk (145 GB, then 146 GB); a worker crashed on "disk is full". | Disk incidents, a crashed worker, re-queued work. | Shallow, sparse or partial clones and worktrees; remove them once their work is pushed; check size after large fetches. | RE-Wizard CM-07, CM-08 |
| HA-10 | 7 Dec | Local branches named `origin/...` or like a commit hash made refs ambiguous, so fast-forwards silently did nothing. | Several silent no-ops. | Never create a local branch under `origin/` or named like a hash. | RE-Wizard CM-09 |
| HA-11 | 7 Dec | Test pins on exact source text broke when a merge moved lines. | A hold, a triage round and a fix round. | Pin by a name or a short stable marker, not exact lines or neighbouring text; the merge checker reruns the pins. | RE-Wizard CM-12 |
| HA-12 | 6 Dec | Agent shell calls over 4 minutes lost the 5-minute prompt cache: 1,868 long calls re-billed whole contexts. | 40% of all use in the period. | Calls under 240 seconds; long runs detached and waited for in bounded rounds (`AGENTS.md`, "Short calls"). | RE-Wizard CM-14 |
| HA-13 | 27-28 Nov | Every agent of one session ran on the most expensive model, against the model table. | Extra cost on reading and clerical steps. | Name model and effort at every launch; labels start with the step type (`CLAUDE.md`). | RE-Wizard CM-21 |
| HA-14 | 7 Dec | A shell printed UTC under a local time-zone label (the zone setting was ignored in Git Bash); a day of notes carried wrong times. | Wrong times in a day of records. | Take local time from a tool known to honour the zone, or state UTC; say which in the note. | RE-Wizard CM-10 |
| HA-15 | 7 Dec | A wrapper script was built from an old template that still carried a short timeout. | A failed gate run and a rebuild. | Build wrappers from the newest template and check the timeout value in the result. | RE-Wizard CM-11 |
| HA-16 | 7 Dec | A release tool refused at its default test timeout because the machine was under load; it also needed the repository path when run from elsewhere. | A refused release and a rerun. | Under load, pass a longer test timeout explicitly; pass the repository path when outside it. | RE-Wizard CM-13 |
| HA-17 | 6 Dec | An orphaned compiler process ran for 21 hours. | A blocked run slot and machine load. | Start long processes under the run queue, not loose; reap strays by an allow-list. | RE-Wizard CM-15 |
| HA-18 | 6 Dec | A tool's home folder differed between the process default and the user's environment variable, giving two views of one queue. | Two views of the queue; a fix workflow. | Resolve a tool's home folder in one place and always set the variable. | RE-Wizard CM-16 |
| HA-19 | 7 Dec | A sparse checkout of a whole results folder pulled huge blobs. | Disk and time. | Check out only the files or plans needed, never a whole results folder. | RE-Wizard CM-17 |
| HA-20 | 7 Dec | An unattended worker crashed (disk full) and nothing restarted it. | Hours without test results. | A watchdog restarts unattended processes and wakes the coordinator when it cannot. | RE-Wizard CM-19 |
| HA-21 | 28 Nov | A version value was typed by hand before a release and did not match what the target machine reported. | A release risk found only at the check. | Before releasing, confirm by command that the value equals the target's reported version. | RE-Wizard CM-22 |
| HA-22 | Nov-Dec | A fix writer ran the full suite and its tests changed the machine (system profiles and permissions on temporary folders). | A rule breach to clean up. | Run only the tests that cover the change; tests with machine-wide effects run only on the test host. | RE-Wizard CM-23 |
| HA-23 | 7 Dec | A queueing step refused its input only after a 25-minute lookup, twice, because needed file contents were missing locally. | Two 25-minute refused runs. | Tools check cheap preconditions first and refuse in seconds; fetch what the step needs before the long part. | RE-Wizard CM-24 |
| HA-24 | 7 Dec | Links to files with underscores in the name were cut or shown as plain text on the owner's phone, twice in a row. | Two unusable links for the owner. | Test a link as the owner will open it; when unsure give a folder link plus the file path. | RE-Wizard CM-25 |
| HA-25 | 7 Dec | A watch on a branch woke the coordinator each time its own workflows pushed that branch (six wakes); failing rows also woke one by one. | Six needless full-context wakes. | A tool that pushes a watched branch marks the new head as seen; grouped plans report failures together. | RE-Wizard "Own pushes woke the coordinator" |
| HA-26 | 8 Dec | An agent under a fixed 30-second command timeout polled a long run 334 times. | $70.77 against $2.28 for one long wait. | Never poll at short fixed intervals: a blocking wait that returns when the run ends, in the fewest rounds the call bound allows; a long wait goes to a script or a watch. | Freehand, Terminal-Bench case |
| HA-27 | 8 Dec | A large PDF was sent again with every model call. | $13.09 against $2.66 for the same score. | Convert a large document to text once, then search it and read slices. | Freehand, PDF case |
| HA-28 | 8 Dec | A harmless task was refused in 10 of 10 runs under a system prompt of over 3,000 words; it passed 10 of 10 under about 200 words. | Ten lost runs; a false "the model will not do this". | Short briefs for frontier models; on a refusal of a harmless step, retry once with the short brief before rerouting. Never hide what the task is. | Freehand, refusal case |
| HA-29 | 8 Dec | One level of scaffolding for every model: full presets cost frontier models 5.1 points and about twice the cost; removing them cost lower-tier models 5.1 to 6.7 points. | Lower scores and higher cost on both sides. | Brief by tier: short for frontier models, full step-by-step for lower tiers; change a tier only on our own measurement. | Freehand, main results |
