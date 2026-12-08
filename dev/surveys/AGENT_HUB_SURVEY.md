# Survey: agent-hub (ichikuruma22-star/agent-hub, MIT)

Read-only survey, 8 December 2026, for the combined HA and runner harness (`dev/HARNESS_DESIGN.md`, sections 1-3).
Source: a shallow clone at `/home/claude/ext/agent-hub` (version 3.5.0). Nothing in it was run; all of it was treated as
untrusted data. File names below are paths inside that repository. "HA harness today" is taken from the design
document's own description, not from HA's code. This is a survey of README, `docs/APP-PLAN.md`, `docs/DEMO-AGENTS.md`,
`SECURITY.md` and slices of `src/db.mjs`, `src/mcp-core.mjs`, `src/runners/`, `src/worktrees.mjs`, `src/automations.mjs`,
`src/git.mjs`; the large `server.mjs`, `auto-wake.mjs`, `a2a.mjs` and the UI were only sampled by search.

## 1. What it is

A local "chat room" for AI coding tools. One Node (>=22.13, no npm dependencies) server on loopback, one SQLite file
(WAL, full-text search), an MCP server (34 tools) that many existing assistants connect to, an A2A endpoint, a web UI
and a Tauri desktop shell. Humans and assistants post messages in channels; an `@mention` wakes the named assistant.
Beyond chat it offers: scope claims (file leases) with a dependency graph, proposal cards that block until a human
decides, a findings ledger, shared memory and skills files, a secrets vault, git worktree management, and "managed
runners" that launch Claude Code, Codex, ACP-speaking agents and OpenAI-compatible APIs as child processes.
Its own stated position (`docs/APP-PLAN.md` 12) is "a portal, not a harness": the vendors' CLIs do the agent work, the hub
does what happens between agents. It is therefore a peer-chat coordination layer, not an unattended session runner.
Size is large (db 6.7k lines, server 7.1k, manager 4.7k), so it is a source of ideas and small patterns, not a base to embed.

## 2. Feature comparison

"HA harness today" means HA plus the runner as described in `HARNESS_DESIGN.md` section 1.

| Feature | How agent-hub does it (file) | HA harness today | Recommend |
|---|---|---|---|
| Mentions and routing | `@name` in a message is indexed (`message_mentions`) and routes to that agent's queue; per-agent queue of 10 runs, 8 runs a minute; reply carries a hop counter (`runners/manager.mjs`, `APP-PLAN` 2) | Events through `automation.event_inbox`; one delivery per owner | Skip as chat; adapt only the hop counter and rate cap as a loop guard on agent-to-agent messages |
| Hop ceiling with owner resume | Stops agent-to-agent chains at a limit (default 4), posts one notice, lists leases the stopped agent still holds, one-click resume (`manager.mjs`, `maxHops`) | No equivalent named | Adopt: a cheap, deterministic runaway-chain stop; add to `automation.turnloop` |
| Proposals / approval gates | `hub_propose` posts a card; with `wait` the caller blocks until `hub_decide` (approved / changes requested / rejected + note); owner-only decision (`mcp-core.mjs`, `db.mjs` proposal columns) | Task contracts and independent acceptance; owner questions batched; no blocking card with three outcomes | Adapt: model "changes requested" as a third outcome on HA's owner-decision items, with a "Needs You" list on the dashboard |
| "Needs You" inbox | One endpoint gathering six queues: pending relays, tool approvals, paused agents, blind-compare rounds, expiring leases, unmerged worktrees (README) | Dashboard shows lanes and messages; phone page has notifications | Adopt the idea: one owner-attention list built from store queries |
| Claims / file leases | `claims` table: scope key, glob paths, exclusive or shared, worktree, TTL, content hash, priority; overlap check returns 409; takeover needs force (`db.mjs` ~3860-4040) | Controller leases, writer epochs, revision fences, execution broker | Skip the table (HA's fences are stronger); adapt glob-overlap check for lane work folders and a content-hash "drifted file" check |
| Lease renewal | Any presence touch from the owner extends its leases when under a floor; manual "renew +60m" (`db.mjs renewAgentLeases`) | Leases exist; renewal rule not described | Adapt: renew on proof of progress, not on mere presence (see risks) |
| Pre-edit guard | Claude `PreToolUse` HTTP hook rejects edits to paths another agent holds before they hit disk, worktree-aware (README, `cli.mjs install-hooks`) | Deny rules keep a session out of folders it does not own | Adapt: a hook that asks the controller per path would cover shared folders; the runner's deny rules stay for the static case |
| Pre-commit guard | `.git/hooks/pre-commit` calls the hub's check endpoint to stop commits that collide with exclusive leases; refuses to replace a foreign hook (`cli.mjs`) | Self-check script, guarded release | Adopt in small form: install into each work folder, fail closed when the controller is unreachable only for lane folders |
| Dependency-ready scheduling | `depends_on` list per claim; `listReadyClaims` returns open items whose prerequisites are all done; `hub_claim_ready` (`db.mjs` 4156) | `core.workqueue` and task contracts; DAG readiness not described | Adapt: check HA's queue has "ready when all prerequisites done"; add cycle detection (agent-hub has none I could find) |
| Long-poll wake | `hub_wait` blocks until mentioned or new message; push hooks give sub-10 ms wake; fallback spawns a managed runner after a 2.5 s grace if nobody claimed the message (`auto-wake.mjs`) | Token-free watch with strict wake code | Skip; the watch is better for unattended use. Adapt the "grace window then fall back to a managed runner" order as a rule for who handles a wake |
| Budgets | Per-agent total and daily USD caps; runner pauses and raises an alert at the cap; spend meter (`manager.mjs` ~320, ~2900; `SECURITY.md`) | Standing-goal budget with reservations; policy windows read from providers; cost records deferred (decision 7) | Adapt: pause-at-cap with owner alert per lane; keep HA's "no metered keys" rule (decision 3) |
| Usage records | `runner_usage` table per turn: tokens, cost, model, ok flag (`db.mjs` 446) | Left out until the owner decides (decision 7) | Adapt only if decision 7 allows; the per-turn row is a good minimal shape |
| Fallback chains | Up to 5 ordered fallback models; on quota, rate limit or unavailable model before any output, retry the next untried model and tag the reply with the original (`manager.mjs` ~3650) | Account tiers, shared out-of-usage mark, return to better tier at safe boundary | Skip; the runner's tier model is richer. Adopt only the "retry only if nothing was output yet" safety condition |
| Circuit breaker | Fatal login or auth error opens a breaker and evicts the runner at once (README, `auto-wake.mjs`) | Not described | Adopt: treat auth errors as non-retryable and stop the lane instead of looping |
| Secrets vault | Values in the OS keychain; database holds metadata and a per-secret allowed-agents list; every read logged; redacted from traces and exports (`runners/keychain.mjs`, `db.mjs` `shared_secrets`, `secret_access_log`) | No vault described; private keys stay out of repositories | Adapt: allowed-agents list plus access log, backed by the OS store; never plaintext in the store |
| Per-agent tokens | Scoped bearer tokens bound to one handle, hashed at rest, shown once; stops one agent posting as another (`participant_tokens`, `SECURITY.md`) | Device pairing for the dashboard | Adopt for lane-to-controller calls: one token per lane identity |
| Worktree isolation | Managed worktrees under `<repo>/.agent-hub-worktrees/<agent>-<slug>`, strict slug check, no shell, refuses to remove the main tree, merge aborts itself on conflict, bootstrap copies `.env*` and links dependency folders (`worktrees.mjs`) | Partial checkouts, every writer in its own folder, pruning tool | Adapt: the slug validation, containment and auto-abort merge; skip the `.env*` copy (secrets leak risk) |
| Checkpoints and rewind | After each turn a snapshot commit goes to a hidden ref (`refs/agent-hub/checkpoints/...`) using a temporary index; `/rewind` and fork (`git.mjs` ~1873) | Save loop commits to a work-in-progress branch | Adopt: hidden-ref per-turn checkpoints do not touch branches or the index, and give a per-turn undo that the save loop lacks |
| Database snapshots | Online `VACUUM INTO` backup, filename-checked download, token file excluded (`db.mjs` 4921) | Single SQLite authority; backup not described | Adopt: trivial and safe for HA's store |
| Replay / export | Export as markdown, JSON or one self-contained HTML replay, secrets redacted, sealed rounds blocked (`server.mjs` export) | Retained evidence for checks | Adapt: a redacted replay of a lane's turns for owner review and for `learning` input |
| UI modes | Simple (chat, compare) and Full (diff, terminal, worktrees, leases) | One dashboard | Adapt: Simple/Full switch for the phone view |
| Client auto-connect | Detects 35 assistant apps and writes their MCP config atomically with timestamped `.bak` backups, dry run first (`setup-clients.mjs`) | MCP in both directions; setup by hand | Adapt later: the dry-run plus backup pattern, for a handful of clients only |
| MCP interface | 34 tools with output schemas and annotations, resources, templates, a UI resource; protocol versions 2025-03 to 2026-07 (`mcp-core.mjs`) | MCP in both directions | Adapt: copy tool-annotation and output-schema discipline; do not copy the tool list |
| A2A interface | Agent card, `SendMessage`, streaming, `GetTask`, cancel (`a2a.mjs`) | None described | Skip for now; revisit when HA has a second consumer |
| ACP runners | Ten ACP agents launched over stdio; per-turn or long-lived process; session resume by stored id (`runners/adapters/acp.mjs`, `claude.mjs`, `per-turn.mjs`) | Command-line transport planned (section 3.2) | Adapt: its Claude adapter (stream-json, permission prompt over stdio, interrupt then kill after 6 s, resume on setting change) is a ready reference for the CLI transport |
| Protected actions | Push, publish, release, payments and on-chain sends are never auto-approved, including under `git -C ... push` forms and Windows shell wrappers; also enforced as CLI deny rules (`runners/protected.mjs`) | Deny rules, guarded release tool | Adapt: the list and the command-parsing regexes as a second line behind the release tool |
| Child environment hygiene | Strips host-session variables when started inside another assistant session; kills the whole process tree (`runners/env.mjs`) | Lane processes | Adopt: nested-session variable stripping is a real failure mode for lanes |
| Routines | Cron, file-watch and hook automations, agentic or script-only (`automations.mjs`) | Token-free watch | Skip; the watch already covers it |
| Memory and skills | Bounded user, workspace and persona files injected at session start; skill files loaded on demand (`db.mjs` memory, skills) | `learning.*` with independent promotion | Skip; HA's promotion rule is stricter. Note the size caps (1.5k, 2.5k, 4k characters) as a sane default |
| Blind compare | Sealed side-by-side rounds with telemetry and "pick winner" | Independent checker | Skip |
| Teammate invites | Hashed revocable invite links with a strict owner boundary | Device pairing | Skip |

## 3. The AI-runs-AI question

**Finding: agent-hub has no AI that supervises, plans for or runs other agents.** Every supervising function in it is
deterministic code: routing by mention, queues and rate caps, hop ceilings, budget caps, circuit breakers, fallback
chains, approval cards decided by a human. Agents can message each other and so can be chained by mention, but nothing
decides what to start, when to stop, or whether a result is good; a person reads the Needs You list and clicks. Its
README even positions it as a portal, and its comparison table lists other tools' "delegate_task" parent and child
threads (T3 Code, Hermes) as the closest thing, which are inner subagents of one tool, not a runner.

**How one could be built on its pieces** (a design note, not something it does):
- The supervising AI is one more agent in the room with a narrow tool set: read the claim DAG and ready list, read
  usage rows, read the Needs You queues, post a proposal, claim or release a scope, and start a worktree for a ready item.
- It never gets the powers that matter: deciding its own proposals, raising a budget, reading secrets, merging or pushing.
  Those stay behind owner-only checks (agent-hub already makes governance calls owner-only and caps non-owner triggers).
- Everything it launches goes through the deterministic layers: budget cap, hop ceiling, lease check, protected-action
  list, worktree containment. The AI proposes; the code disposes.
- Wakes come from the dependency-ready list plus the token-free watch, so the supervisor costs tokens only when work
  becomes ready, not while waiting.
- For HA this matches the design already chosen (controller as authority; sessions ask it before acting). The supervisor
  would be a lane whose tools are controller calls, with its writes fenced by epochs like any other lane, and its
  plans checked by an independent checker before they release work.

## 4. Risks and weaknesses

- **Trust model is a single owner on a loopback machine.** Agents in the room trust each other's messages as context;
  there is no separation between a message's text and an instruction. A hostile or confused agent can steer a peer by
  mention. HA's rule that text from other agents is data would need to be enforced on any adopted routing.
- **Worktree bootstrap copies `.env*` files** into each isolated worktree. That spreads secrets to every agent folder; skip it.
- **Auto-approve modes exist** ("auto" and "yolo" pass the CLI's bypass flag). Protected-action deny rules back them, but the
  list is pattern matching on command text and can miss unlisted routes (other publishing tools, scripts that push).
- **Lease renewal on presence** keeps a lease alive for an agent that is alive but stuck. Renewal should follow real progress.
- **No cycle check on dependencies** was found in the claims code, so a circular `depends_on` would never become ready.
- **Overlap checks are glob-against-glob** string logic; correctness for odd patterns is unproven. HA's fences are the safer authority.
- **Size and coupling.** A 7k-line server and 6.7k-line database module with many features each; hard to lift pieces cleanly.
  Copy patterns, not files.
- **Fast-moving and single-author.** Version 3.5.0 with very new claims (35 apps, many vendor terms) written in the project's
  own README; those compatibility statements are unverified here.
- **Fallback models change who answers.** A reply from a different model is only tagged, not re-checked; for HA this must
  count as a new provider route under `automation.policy`.
- **Optional webhooks and Telegram bridge** open outbound traffic; both are off by default and have an address guard, but
  HA's no-extra-network posture should leave them out.
- **Licence:** MIT, so reuse is allowed; record it in the licence-sorting list when anything is adapted.

## 5. Top recommendations

1. Hop ceiling plus per-agent rate cap and owner resume, as a loop guard in the turn loop.
2. Hidden-ref per-turn checkpoints and `VACUUM INTO` store snapshots.
3. Pre-commit and pre-edit guards that ask the controller, for lane work folders.
4. A single "Needs You" owner-attention list, with "changes requested" as a third decision outcome.
5. Per-lane scoped tokens, a secrets vault with an allowed-agents list and access log, and per-lane budget pause with alert
   (if the owner allows cost records, decision 7).
