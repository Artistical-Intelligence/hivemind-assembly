# Common mistakes checklist

Started 7 December 2026 (owner: "Look at RE-Wiz's agents files and take what is applicable in terms of workflows,
lessons, and cost savings and apply it to HA."). Modelled on RE-Wizard's `Research/Continuation/COMMON_MISTAKES.md`
(owner decision of 7 December 2026: "Any mistake made more than once should be added. Or any that were extremely
costly."). Pointer: `AGENTS.md` "Token use and workflow lessons", item "Fewer fix rounds".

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

Entries HA-01 to HA-13 were learned in RE-Wizard (RE-Wizard ID in the Source column) and apply to HA work as well.
Dates are 2026.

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
