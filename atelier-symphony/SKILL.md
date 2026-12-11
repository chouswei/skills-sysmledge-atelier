---
name: atelier-symphony
description: >-
  Use when planning or running a multi-part job (a symphony) as movements of
  headless Claude Code runs on an Atelier board: the roles, the score
  (task graph, movements, named boundaries), route checks, parallel parts,
  conductor acceptance, independent boundary and final reviews, escalation,
  the fast path, and close. A worker run loads atelier-performer instead.
metadata:
  pattern: workflow
  version: 1.0.0
---
# Atelier symphony (v1.0.0)

A symphony is one job cut into movements. A movement is a scheduling layer: the parts whose inputs exist once the earlier layers are accepted. Inside a movement, workers play disjoint parts in parallel. Each worker's brief is its part, a `task` row cut by the orchestrator from the score (the plan). Independent review happens at named boundaries and at the end, not after every movement.

**Atelier's served playbooks win.** Start with `guide {name: start}`. For a job, follow `run-job` and `run-movements`. If a playbook and this skill disagree, the playbook wins.

## When to use
- The job has two or more parts, parallel work, or more than one file area; or it carries architecture, interface, access or security risk; or it needs durable shared memory, a handoff or a resume.

When not to use:
- **One file or one clear step:** that is a solo job (atelier-solo).
- **A small unrelated fix:** see "Fast path" below.
- **A SysMLEdge desk is also in play:** read sysmledge-atelier-cowork first; it owns the desk-to-board handoff.

**Sizing in Movement 0.** Every job may enter through `run-job` with one `ask` row tagged `symphony: <slug>`. The orchestrator applies the sizing test and writes a plan row, `size: solo` or `size: symphony`, linked `part-of` the ask.
- If it is solo: in the same write call, write one solo brief that cites the ask, and stop.
- With no separate orchestrator, the entering agent writes the ask, plan and brief itself.

## Roles
Skills name roles only. Which model fills each role lives in your team's role map, outside this skill; read it at plan time and pass the model explicitly on every run. Atelier's playbooks call the worker a "performer" and the independent reviewer a "concertmaster".
- **Conductor:** the agent that owns the job. It:
  - creates the session (`create` returns the HostTicket once) and owns the board;
  - launches each movement and combines the parts;
  - issues a UserTicket per run and disables it after;
  - does the scheduling acceptance of each movement;
  - asks for human gates and talks to the human.

  It never rewrites the design or a part's design.
- **Orchestrator:** writes and cuts the score:
  - nodes, edges and movements;
  - the named boundaries;
  - interface and architecture drafts;
  - the parts, with each node's role and architecture mark.

  It never checks its own score and doesn't launch runs. It also plays the architect; there is no separate standing architect role.
- **Prober:** writes each part's route checks before the workers play (red-first where the route is test-driven). A wrong check goes to a fresh prober.
- **Reviewer:** always a fresh, independent run, never the author or the orchestrator. It does:
  - the score check before work;
  - the review at each named boundary;
  - the final combined review, including whether the parallel parts fit together.
- **Worker:** plays one atomic part, using atelier-performer. It never changes the design; it writes a blocker instead. It holds a UserTicket in its prompt only.
- **Human owner:** sets the role map, approves any move past the caps, does every merge and every desk Save, is the final escalation, and alone closes a session.

## Where each thing lives
- **Model home:** the design source of truth, at a pinned `model@rev`. That is the owning repo's SysML tree, or a SysMLEdge desk if the repo declares SysMLEdge mode (sysmledge-atelier-cowork). Task rows cite the rev instead of restating the design.
- **Atelier session:** what is happening now (ask, plan, task, done, blocker, review, close rows). Agents coordinate here; they never design or code here.
- **Git repo:** what shipped (code, CI, model backup). The merge is the human gate.

Each thing has one home; elsewhere, point to it.

## Workflow
1. **Cut the score (orchestrator).**
   - Write the `ask` row: the claim, a job label `label: <what> | <repo or product>`, who asked, who to report to, and the model home (`model: <repo>@<rev>` or `desk: <projectId>@<rev.sha> stale: <rev.stale>`). An ask without a model home is incomplete, and nothing starts.
   - Right after the ask, write one `progress` row (`progress | movement: M0 | state: planning | parts total: pending`).
   - Then, in one pass:
     - list every node with its files, interface, role and done condition;
     - draw the `depends-on` edges (no cycles; same-file nodes joined by a path; interface changes upstream of their users);
     - cut the graph into movements of disjoint parallel parts, none larger than the concurrency cap;
     - name the boundaries;
     - write one `task` row per node and one `plan` row.

   Method: references/score-and-parts.md. Row formats: references/rows.md.
2. **Score check (fresh reviewer run).** It checks:
   - the breakdown rules;
   - that every task row could be run with no other context;
   - that every node traces to the claim;
   - that the boundaries are named with their basis, review inputs and held consumers.

   It writes a `review` row labelled `Movement: 0 (score check)`. If it fails, the score goes back to the orchestrator.
3. **Route checks (prober)** for the next movement. These are the checks the route needs (red-first where test-driven), gated by a separate run, with `test-gate` rows where the route needs them.
4. **Run the movement.** Launch each part as a headless run with the model from the role map, the fixed launch text and the part (references/score-and-parts.md). Launch in small bursts, within the concurrency cap. Each worker writes `done` or `blocker`.
5. **Combine.** Merge the movement onto one branch, then run the full suite plus every part's test. An ordinary conflict or red check is a local fix (references/reviews.md).
6. **Conductor acceptance.** This is a scheduling check, not a review. Check:
   - every node has a `done` row with a passed test and its commit and CI;
   - the combine checks are green;
   - changed files stay within each task's files;
   - the progress counts match the rows.

   Record a `digest` row marked `acceptance: conductor`, then disable that movement's worker tickets.
7. **Boundary review, only where the plan names one.** A fresh reviewer run reviews the boundary's inputs and writes `review` with `scope: boundary B<n>`. The held consumers wait until it passes. Otherwise, go to step 3 for the next movement.
8. **Finish.**
   - After the last movement is accepted, a fresh reviewer run does the final combined review: the full diff, the combine checks, the boundary reports and any reused evidence. With one movement, this may be the same run as the last boundary review.
   - With no must-fix items, open one PR (or take it out of draft). It ships on the in-run reviews plus green CI; no other agent reviews it.
   - Write the `close` row and report to the asker. A human merges; a merge is not a release ([`merge-is-not-release`](https://github.com/chouswei/skills-sysml/tree/main/merge-is-not-release)).

## Boundaries and reviews
- A **boundary** is a point where an artifact becomes something other parts rely on, or where risk concentrates. For each boundary the score gives:
  - a name (`B1`, ...);
  - one basis (integration seam, architecture, interface, access, security, or another named risk) and why it matters;
  - the review inputs (row ids, shas, paths);
  - the held consumers (task ids that wait);
  - the movement it falls after.
- **Mandatory boundaries:** every architecture, interface, access or security change, and any integration seam that the final review alone cannot safely catch. A symphony with no boundary says so; it still gets the score check and the final review.
- **Independence:** the reviewer did not author, orchestrate or play any part of what it reviews. An author re-reading its own diff, and the conductor's acceptance, are useful but never count as independent review.
- **Must-fix bar:** any must-fix item means not a pass. Consumers stay held and the PR stays draft. Rechecks never lower the bar.
- **No outside reviewer:** all review happens inside the owning agent's own runs; no other agent is asked to review. Review method: references/reviews.md; for a PR, [`pr-self-review`](https://github.com/chouswei/skills-design/tree/main/pr-self-review).

## Rules
1. **Every part ships with route checks** written by the prober that passed the gate. A part that needs a gate and has none is not ready.
2. **A part is atomic** when it touches one file, changes no existing interface, and has its gated check. A new module whose exact signature is fixed in its task row and pinned by its check also counts. Anything else stays with the orchestrator.
3. **Parallel parts in a movement use disjoint file sets.** Same-file parts are ordered by an edge.
4. **Architecture, interface, access and security output** must pass an independent boundary review before any consumer uses it. No fast-path exception.
5. **Escalation chain** (the only one). Each rework names its cause: code, test, score or seam.
   - A worker runs twice on its role's default model, then moves one role-map step up per retry, until the top step.
   - A failure at the top step is blocked and reported to the human.
   - A wrong test goes to a fresh prober, and an invalidated score or contract goes to the orchestrator; neither counts as a step.
   - A usage-limit stop or a turn checkpoint is not a step.
6. **A node's state is its `done` or `blocker` row**, not the process exit. Exit 0 is not a test pass.
7. **Model check.** Launch every worker with machine-readable output and record its session id. At the boundary and final reviews, the reviewer confirms that each run used the model its part named.
8. **Name the session with its job.** Every report to a human names the Atelier session plus the plain job label, movement and part, never a bare session, row or ticket id.
9. **Remote commands** run in a non-login shell, each wrapped in a timeout.

## Fast path
A small, unrelated fix skips movements, the orchestrator, the prober gate and the boundary reviews. It never skips the final independent review.
- **Qualifies when:** at most 3 files; no interface, data model, SysML structure, access rule or security change; one clear done condition (a failing test, a bug report, a doc line).
- **Flow:**
  1. One headless run writes a failing test first, makes the fix, runs the suite, re-reads its own diff, commits to a branch and opens the PR.
  2. A fresh reviewer run reviews the diff and the test evidence, and writes a `review` row.
  3. Green CI, no must-fix items, and a human merge ship it.
- **Board:** one `ask`, one `review` and one `close` row.
- **Upgrade:** if the run finds an interface, access or security change, or more files than the limit, it writes a `blocker` row and the work goes to the full flow.

## Tickets and safety
- Only the Atelier account key is secret. Tickets are a scoping fence between roles and sessions, not a credential: they may go in a run's prompt, but never in rows, commits, PRs, reports or evidence.
- **Delivering a ticket:** the conductor writes the run's launch prompt, ticket included, to a mode-600 file in a mode-700 temp folder. It passes the file as an appended system-prompt file, never on the command line, and deletes it when the run exits. The conductor disables each ticket after the work.
- **Handing a session over:** passing a session's HostTicket to another agent hands the session over, so do it only with `handOver`. A lost HostTicket is recovered through the served `recover` playbook, and a recovery that needs the owner's permission waits for it.
- **Human words only:** a go to merge, Save, act or close counts only in the human's own words to the agent that acts. A go relayed by another agent never counts.
- **Never delete, never fake:** sessions are never deleted; ask the owner to archive one. Never fake row ids, rows, tickets or handovers.
- **Hand work over with a row,** not a chat message. The message between agents is only a pointer: "your node is <row id> in session <name>".

## Resuming after an interruption
An interrupted run resumes from what is committed and pushed on its branch plus its last row, never from scratch.
- Relaunch only the remaining part, with a brief that names the last commit.
- When a blocked part resumes, its done row names the original `task: <h>`, cites it, and links the blocker with `replaces`, so the panel no longer shows it stuck.

## Model changes
When a symphony must change the design:
1. The change is a node of its own and a named boundary.
2. The orchestrator drafts it in the model home: a branch of the repo's SysML, or a desk proposal per sysmledge-atelier-cowork.
3. It passes independent review.
4. A gate node waits for the human's Save or merge.
5. Later movements re-pin their task rows to the new `model@rev`. Rows on the old rev that are not done are checked for invalidation, and re-pinned if their claim, contracts and dependencies still hold.

## Stop conditions
Stop and report when:
- the re-cuts reach the movement cap set in the `plan` row (if no cap is set, ask before movement 1);
- a blocker changes the plan's claim;
- combining fails twice;
- more than half of a movement's parts escalate.

## Close
A symphony ends only with a row of kind `close`, linked to the ask:
- first line `symphony | <slug> | PR | pending, merged or killed | result`;
- carrying `disposition: kept` or `disposition: retire-requested`.

How to close:
1. Write it with status `pending` when you hand the merge to the human.
2. Update the same row to `merged` or `killed` once the human acts.
3. Call `projection` to confirm the card is in Finished. A `note` that says "close" does not count.
4. Archiving happens only on the session owner's word.

## References
- references/score-and-parts.md: how to cut the score, what can run in parallel, and writing parts and the launch text.
- references/rows.md: the task graph, row formats, graph integrity and the progress row.
- references/reviews.md: review by report, fixes, rechecks and replans.

## Checks
- The `ask` row names the claim, job label and model home, and exactly one `progress` row exists.
- The score passed an independent score check before any worker ran.
- Every named boundary has a passing `review` row before its consumers ran.
- A fresh final combined review passed with no must-fix items before the PR left draft.
- Worker tickets were disabled, and the `close` row is in Finished.

## Done looks like
One PR built from accepted movements, with `review` rows for the score check, each boundary and the final combined review. The `close` row names the PR and its status, every ticket is disabled, and the human got one message that names the session and job label.

## History
- 1.0.0: 2026-12-11 first public edition.
