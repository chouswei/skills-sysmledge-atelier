---
name: claude-code-handoff-timing
description: >-
  Use before an agent starts any execution (reads, edits, tests, git or PR
  steps, audits, rechecks, release prep), and again mid-job when the work grows,
  to decide whether to hand the job to a headless Claude Code run or do it
  inline; then brief, launch, wait and check the run by its report. Also covers
  running a job with no board when the agent is changing the board or desk tool
  itself.
metadata:
  version: 1.0.0
---
# Hand a job to a headless Claude Code run (v1.0.0)

A coordinating agent (in Cursor, Claude Code or any chat client) is expensive per turn. A headless Claude Code run is cheaper for bulk execution. The rule: hand execution to a headless run whenever that costs the coordinating agent less than doing it inline. This skill turns that rule into checks you can make in about 30 seconds. It also covers how to brief, launch, wait for and accept the run.

Cost on each side:
- **Inline:** every tool round spent reading, writing and checking stays in the coordinating agent's own context.
- **Hand-off:** the agent writes a brief, launches, waits (it is woken by a done or blocker signal, or checks on its next turn), and reads a short result file.

## When to use
- At intake of any ask that needs execution, before reading deeply.
- Mid-job, when inline work grows past what you expected.
- When you are about to start an in-chat helper or subagent for execution. Don't; see below.

## Execution never runs in an in-chat helper
An in-chat helper (a subagent started from the coordinating agent's chat) spends the same budget as the agent, and its context grows each time it is resumed.
1. Execution goes to a headless run, never to an in-chat helper. That includes edits, tests, builds, git or PR steps, audits, rechecks, release prep and research batches.
2. An in-chat helper is fine only for one read-only lookup: at most three tool rounds, returning under 20 lines.
3. A follow-up (a review fix, a conflict, a release step) is the next step of the same brief, or a new brief that names the last commit. Never resume a helper to continue execution.

## Steps
1. **Decide at intake.** Before opening files, estimate the tool rounds, the files to read, and whether the job touches a repo. Run the 30-second check below.
2. **Apply the signals.** One hand-off signal is enough to hand off, unless a stay-inline signal covers the whole job.
3. **Write one brief.** Follow the headless brief checklist in [`llm-prompt-authoring`](https://github.com/chouswei/skills-design/tree/main/llm-prompt-authoring) (skills-design). The brief states:
   - the goal and the done-when;
   - the repo, branch and base;
   - the files to read (no repo-wide reads);
   - what to do instead of asking (write a blocker and stop);
   - the checks to run;
   - to commit and push a work-in-progress branch about every 30 turns;
   - to finish by writing `RESULT.md` (template below).
   Never put a key or a token in the brief.
4. **Launch with one command.** Use a launcher that sets up the run, its tools and its finish signal in one step, so the agent spends one tool round. For example, `claude-sub-job` is one such launcher:
   ```
   claude-sub-job --brief <file> --bot "<agent name>" [--mcp-preset board|desk]
   ```
   It writes the brief row on an Atelier board, arms the finish wake, launches the run and prints the brief row id. A launcher like this should:
   - load only the MCP servers the brief needs;
   - commit as the launching agent's name, never as a role name;
   - refuse a brief that holds ticket- or key-shaped text;
   - resume a run once from a checkpoint file when it reaches its turn cap.

   Your launcher's flags will differ. What matters is one command, minimal tools, and a known finish signal. Then end your turn.
5. **Desk briefs.** If the brief changes or checks a SysML proposal on a SysMLEdge desk, give the run the SysMLEdge tools (a "desk" tool set, not a board-only one). The brief must:
   - carry the desk pointer `ssot: sysmledge <projectId>@<rev.sha>`;
   - allow the read-only checks: `stageDelta` with `dryRun: true`, `validateModel {id}` once per proposal, and `rev_status`;
   - forbid only the writes: a real stage without the desk owner's ok, `saveDesk` and `reproject`.

   Never write "no desk tools" in such a brief. A run without them cannot check the proposal and will skip the check.
6. **Switch mid-job.** If inline work passes a hand-off signal (a third or fourth tool round, more files than expected, a repo edit appears), stop at a clean point. Put what you learned into the brief (paths, findings, decisions, what is left), then hand off the rest, so the run does not redo the reading.
7. **One job, the whole deliverable.** Cut jobs at the human's decisions, not at each PR. One brief carries everything up to the next decision only a human can make: the model change, the code, the tests, review fixes, the rebase of stacked PRs after the first merge, and the release PR when one was asked for. Send the human one message per decision, built from RESULT. Send no "starting" or "merging now" messages.
8. **Hold, don't divert.**
   - Blocked on a human: hand nothing off and don't work around it; ask and wait.
   - The run hit a usage limit: wait for the reset, then resume once from the last pushed commit. Do not move the execution inline to get around the wait, and never switch accounts or keys.
9. **Check by report.** The brief makes the run review its own work inside the run, as a fresh review pass that follows [`pr-self-review`](https://github.com/chouswei/skills-design/tree/main/pr-self-review) (skills-design), saving `REVIEW.md` next to `RESULT.md`. The coordinating agent does not repeat the review. It reads `RESULT.md` only and makes three cheap checks:
   - the PR head sha equals the sha in RESULT;
   - CI is green;
   - every check marked "not run" is listed.

   It re-checks the work itself only when RESULT is missing, contradicts CI, or the change touches architecture, an interface or a requirement. A headless run never merges; every repo change ends in a PR (or a desk proposal) that a human merges. A merge is not a release ([`merge-is-not-release`](https://github.com/chouswei/skills-sysml/tree/main/merge-is-not-release)).

## Waiting for the run
- **With an Atelier board:** arm the finish wake (`awaitRow` on the brief row) before launch. The run ends with one `done` or `blocker` row and calls `finish`. You are woken once, and you read that one row and RESULT.
- **Without a board:** check the launcher's status once on your next turn. If it is still running, look again on a later turn. Never poll in a loop, and never start a helper to wait.

## No-board path (the agent is changing the board or desk tool itself)
An agent whose job changes the board or desk tool that the normal path depends on must not run its work on that tool.
1. Write the brief as a file in a new job folder. It states `board: none` and `memory: local files`, plus the repo, branch, base, done-when, checks, push-every-30-turns, and `RESULT.md` in the job folder as the last act.
2. Launch with no board tools and no desk tools (for the example launcher, its `--no-atelier` mode). Keep the job id, then end the turn.
3. On your next turn, check the status once. When it says done or blocker, apply step 9. A failed or refused launch, or a missing `RESULT.md`, means the run did not finish: read the reason and re-brief once.

## RESULT template
The run writes this last, at most 20 lines. The coordinating agent reads this and nothing else before it relays.
```
verdict: PASS | NARROW | BLOCK
pr: <url>  head <full sha>  base <branch>
changed: <one line per file or area>
checks: <command> -> <passed>/<total>; not run: <list and why>
review: <verdict, must-fix count, later items; full report in REVIEW.md>
open question for the human: <none, or one question with options>
message: <2 to 4 sentences the agent can send as is>
```

## Signals
Hand off:
- more than about 2-3 tool rounds;
- more than a few files, or one large file;
- any repo edit beyond a one-line fix, and any tests, builds, or git or PR steps;
- audits and rechecks;
- release prep;
- work that would make the agent's own context large.

Stay inline:
- a tiny edit whose text you already know, where the brief would cost more than the edit;
- one quick read or one read-only lookup;
- chat with the human, intake, judgment and approvals;
- the agent's own notes and settings;
- a single human-gated call, such as a desk Save or a merge the human approved.

## 30-second check
1. Chat, intake, judgment, an approval, or the agent's own notes? Stay inline.
2. Blocked on a human? Wait; hand off nothing.
3. One quick read, or a tiny edit with known text? Stay inline.
4. A single human-gated call? Make it yourself, after the human's yes.
5. Any hand-off signal? Hand off to a headless run, never to an in-chat helper. If the job changes the board or desk tool itself, use the no-board path.
6. Several small related asks, or later steps of the same job? Put them in one brief.

## Examples
| Ask | Verdict | Why |
| --- | --- | --- |
| "What does line 12 of the config say?" | Stay inline | One quick read. |
| "Fix the typo in the README title." | Stay inline | One-line fix with known text. |
| "Audit the model against the code." | Hand off | Audit; many files and rounds. |
| "Update the docs, run the tests, open a PR", then two small related doc fixes | Hand off, one run | Repo edits, tests and PR steps; batch the related asks. |
| "Change the model, then the code, then rebase the second PR after the first merges" | Hand off, one brief | One job up to the human's merge decision. |
| An agent changes the board tool it would hand off through | No-board path | It must not run on the tool it is changing. |

## Checks
- The choice was made at intake, before deep reading.
- No execution ran in an in-chat helper.
- A mid-job switch carried what was learned into the brief.
- Related small asks, and later steps of one job, went into one run.
- No hand-off while blocked on a human, and no inline work to get around a usage-limit wait.
- The agent read RESULT instead of the diff, and re-checked only in the three cases in step 9.

## Done looks like
The agent states the choice in one line, for example `execution: headless run (audit across 6 files)` or `execution: inline (one-line fix, text known)`. A launched run ended in one RESULT, the human got one message per decision built from it, and a human merged.

## History
- 1.0.0: 2026-12-11 first public edition.
