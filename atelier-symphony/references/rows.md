# Rows and the task graph

Part of atelier-symphony; its SKILL.md rules govern. Row rules are also served by Atelier's `rows` playbook; the playbook wins on a conflict.

## The task graph
The plan is a directed acyclic graph, not a list.
- Nodes are task rows. Edges are `depends-on`: if B depends on A, A's `done` row (with its test passed) must exist before B launches.
- A movement is one scheduling layer: every node whose dependencies are all done. Recompute the next movement from the board after each acceptance, and after any boundary review the movement completes.
- **File rule:** two nodes that touch the same file are joined by a path.
- **Interface rule:** a node that changes an interface is upstream of every user of it, and never goes to a worker. The change is a named boundary.
- Cycles are a planning error. A blocker blocks only its descendants.
- Escalation re-runs the same node and adds no node. A node re-cut because its claim or contract was invalidated may be split; its edges are redrawn in a new `plan` row with a `replaces` link to the old one.

## Sessions
- A session may hold several related symphonies (same project, same set of agents with access). Otherwise, open a new session.
- In a shared session, each symphony starts with its own `ask` row, and that row id is the symphony id. Every node row gets a `part-of` link to it.
- Earlier symphonies' rows are context, not instructions. To reuse a settled decision, interface or finding, add a `cites` link instead of copying it. To correct a row, write a new row with a `replaces` link; never edit the old one.
- A **project session** (one per repo, fact and decision rows only; served `project-memory` playbook) is separate from the job board.

## Edges
- `part-of`: every node to its symphony's `ask` row.
- `depends-on` (`dep:`): task to task.
- `cites`: a row to an earlier row it reuses.
- `replaces`: a new row to the row it corrects.

A fact several parts need goes in one fact row, and each task cites it.

## Row formats
Each row's first line is one short line; link long content instead of pasting it. Batch rows into one write. The `symphony: <slug>` tag goes on the ask row and on movement rows (task, plan, digest, steer). The `part-of` link is what binds a row; the tag is only a readable copy.
- `ask`: the claim, the job label, who asked, who to report to, and the model home.
- `task | symphony: <slug> | movement: M<n> | files: <paths> | branch: <name> | finish: <check>`, then the part fields (score-and-parts.md) and the node id. Dependencies go in `dep:` tags plus `links`.
- `plan | symphony: <slug> | movement: M<n> | deskRev: <projectId>@<rev.sha> stale: <rev.stale> | cap: <movement cap> | casting: <part>=<role step>, ...`. Then the movement list and edge list, then one line per boundary: `boundary B<n> | name | basis: <...> | after: M<n> | review inputs: <row ids, shas, paths> | holds: <task ids>` (or `boundaries: none, final review only`). Task rows are written before the plan row.
- `progress`: see "Progress row".
- `test-gate`: the node id, the red-first result, who checked it, and the verdict.
- `done | symphony | task | movement | result: <one line> | evidence: <commit, CI>`, plus the role, the model and the escalation step.
- `blocker | symphony | task | movement | type | needs: <role>`. A ticket expiry is `blocker | type: ticket-expired | bot: <name>`.
- `escalate`: the node id, the from and to roles, and the reason.
- `review | symphony | movement | by: reviewer | scope: score, boundary B<n>, final combined, or boundary B<n> + final combined | pass or fix | checks: <...> | evidence: <...> | reused: <... or none> | must-fix: <task, files, item>`. Only independent reviewer reports use `review`.
- `digest | symphony: <slug> | movement: M<n> | acceptance: conductor (scheduling, not review) | done: <ids> | open: <ids> | gate: <none or boundary B<n>> | next: <line>`.
- `steer | symphony | movement | from: owner | says: <one line> | affects: <tasks or all>`, and `replan | symphony | movement | steer: <row id> | continue/amend/reissue: <tasks>`.
- `close`: see SKILL.md, "Close".

Rows never hold keys or tickets.

## Graph integrity
1. **One writer for structure.** Only the symphony's conductor writes `ask`, `plan`, `task`, `review` (recording the reviewer's report unchanged), `digest` and `close` rows, and creates the `progress` row. Workers append only their own `done`, `blocker` and `escalate` rows and update the progress row by id. Re-read before every write.
2. **Validate before every movement** (a script, no model call):
   - no cycles;
   - every edge's ends exist;
   - every node has exactly one `part-of`;
   - same-file nodes are joined by a path;
   - no node id repeats;
   - every boundary's held consumers exist.

   A structural failure stops the launch. After the first full check, check only what changed.
3. **Stale citations.** When a row gets a `replaces` link, every row that cites it is flagged in the next `digest`. A flag is not an automatic replan; the conductor decides whether the citing node is invalidated.
4. **Closing.** A symphony with no `close` row is open. An open symphony nobody has written in for a long time is reported to its asker, not silently reused.

## Progress row
Exactly one per symphony, so a person can see how many parts ran and how many are left without a watcher.
1. The conductor writes it right after the `ask`: `progress | movement: M0 | state: planning | parts total: pending`, linked `part-of` the ask. It keeps it current through Movement 0, then switches to the counts form below before movement 1.
2. The counts form: `progress | movement <i> of <n> | <done> of <total> parts done, <running> running, <blocked> blocked | <running|closed|blocked>`, with an optional second line `done: <row ids>`. Counts and row ids only.
3. Workers update it after their end row: they recompute from the latest done or blocker row per part, use `ifRev`, and retry at most 3 times.
4. At close, or at a blocker that needs a human, the conductor makes the final update first, then sends exactly one message.
5. No polling routine and no extra model run for progress.
