# Score and parts

Part of atelier-symphony; its SKILL.md rules govern.

## How to cut the score
Cut by the claim, not by activities.
1. **Claim first.** Write what must be true when the symphony is done, then split it backwards into sub-claims that are jointly sufficient for it.
2. **Delete before building.** Drop any sub-claim the claim survives without. Cite existing rows or code that already satisfy a sub-claim instead of making a node.
3. **One check per node.** A sub-claim becomes a node only if one check can prove it (or the route marks it findings, plan, prototype or cleanup, with no red-first gate). If no check can be named, split it, or settle it on paper as a decision row.
4. **Cut along interfaces.** Name the seams first: data shapes, signatures, which file owns what. Interface-defining nodes go upstream and never go to a worker. Each seam that matters for review becomes a named boundary.
5. **Stop at atomic.** Split until a node is one file, with no interface change and a test, or until a further split would invent a new interface. Every extra node costs a task row, a test and checks.
6. **Edges mean "needs output from".** B depends on A only if B needs something A produces: a file, an interface, a decision, an earlier pass, or a moment in time. Habit is not an edge. Same-file conflicts get an edge.
7. **Unroll iterative work.** A tune-measure loop becomes one node set per pass, with an edge from pass k to pass k+1, plus a stop-test node. The plan states the pass cap. Hitting the cap without converging is a blocker, not another pass.
8. **Time-dependent work is a gate node.** Waiting on a window, a soak or a reply is a node with no worker. It turns done when its condition is observed, and nothing downstream launches before it.
9. **Fewer movements, not fewer nodes.** The longest chain of edges sets the movement count. If a split on that chain adds a movement without adding parallel work, merge it back.
10. **Trace check.** Every node traces to the claim, every sub-claim is covered, and no node exists that the claim doesn't need. The reviewer runs this in the score check.

The graph stays acyclic. Only the `ask` row sets the claim.

## What can run in parallel
Two nodes may share a movement only when all four hold:
1. Neither needs the other's output, directly or through a chain.
2. Their file sets are disjoint.
3. Neither changes an interface the other reads.
4. All their inputs already exist: upstream nodes done, gates passed, and any boundary review they depend on passed.

They then share a movement, up to the concurrency cap.

Never run in parallel with what they guard: a movement's test gate (before it), its combine and acceptance (after it), a boundary review (before its held consumers), a gate node (before its dependents), and pass k+1 (after pass k).

These may overlap even though they look sequential:
- writing and gating the tests for movement N+1 while movement N runs, when those nodes' interfaces are fixed;
- independent branches (a blocker stops only its descendants);
- separate symphonies in one session.

## Writing a part (the task row)
The orchestrator writes every part in step 1. The `task` row is the part; nobody writes a separate free-form prompt for a worker. A task row holds, one per line:
- the goal (one sentence, the node's claim);
- the files it may edit (exact paths; nothing else);
- the files it may read;
- the interface (unchanged, or the exact change);
- the test command and what counts as a pass;
- the done condition;
- what to do when stuck (write a `blocker` row with the reason; never change the design);
- the role, the expected model role, the architecture mark, and the boundary it feeds or consumes.

Name files by plain path. Trim logs to the relevant 20 to 30 lines; anything larger goes on disk, named by path.

**Prompt check** (reviewer, in the score check): could a worker with no other context finish the node from this row alone? A missing path, a vague goal or a test without a command fails, and the row goes back to the orchestrator.

## Launch text
The conductor launches every worker with the same fixed text, adding only the session name, the job label, the worker's botName, its UserTicket (in the prompt file) and the part:

> Session <name> is working on: <job label>; you play movement <n>, part <part id>. You are a worker: load the skill atelier-performer. Your Atelier UserTicket for session <name> as <botName> is in this prompt; pass it with botName on every call and keep it out of rows, commits, PRs and reports. Your whole part follows. Edit only the files it lists. Run its route checks. Write your own done row (node id, role, model, escalation step, test result, commit ref), or a blocker or escalate row with the reason. Then update the symphony's progress row. Report to the conductor only those row ids plus a brief summary that opens with the session name, job label, movement and part. Do nothing else.
> <part>

Keep the fixed text first and the part last, so the prompt prefix stays stable.

On escalation, the next run gets the same launch text and part, plus the previous blocker reason, which the conductor reads from the board. The task row is not rewritten. Prober and reviewer runs use the same pattern: their instructions live in the `test-gate` or `review` row the conductor writes from the plan.

## Sizing and models
- Keep each part within the run's turn cap and its context budget: name its files and forbid repo-wide reads. A part that needs more is cut again, because every turn re-reads the whole context.
- Cast each part on its role's default model from the role map. Use the top step only for architecture-marked parts, the architecture check and the last escalation step, and record the reason in the plan row's `casting` field. An unmarked node is a score defect, not a free pass to the top step.
