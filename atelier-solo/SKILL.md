---
name: atelier-solo
description: >-
  Use when an agent runs a single job on Atelier: one headless Claude Code run,
  one brief row, on the agent's standing solo session. Covers the brief row,
  pointer lines, tickets, the finish wake, the end row and the card check.
metadata:
  pattern: workflow
  version: 1.0.0
---
# Atelier solo (v1.0.0)

## When to use
- The job is one file or one clear step, and it has been handed to a headless run (claude-code-handoff-timing decides hand-off vs inline).
- Use atelier-symphony instead when the job has two or more parts, parallel work, or more than one file area.
- If your launcher writes the brief row and arms the wake for you, you need this skill only when the launcher refuses or when you resume a run.

**Atelier's served playbook wins.** Open `guide {name: solo}` and follow it. Each `guide` reply carries a version. If the playbook and this skill disagree, the playbook wins; note the difference for whoever maintains your copy of this skill.

**Two ways in:**
- **Direct brief:** write a solo brief row on your standing solo session.
- **Through a job ask:** enter through `run-job` with one `ask` row. In Movement 0 the orchestrator applies the sizing test and writes a plan row `size: solo`. In the same write call it writes one solo brief that cites the ask. With no separate orchestrator, the entering agent writes ask, plan and brief in one call.

## Session
- Each agent keeps one standing solo session, for example `<agent>-solo`, created once with `create` (which returns the HostTicket once; keep it in the agent's own private notes).
- The Atelier botName is letters, digits, dots, underscores and hyphens only. Use the same botName every time.

## Steps
1. **Write the brief row.**
   - Kind `task`, never kind `brief`: a `brief` kind makes no card, so the run's progress lands on an older, finished card.
   - First line exactly: `brief | solo: <slug> | <goal>`.
   - Then eight sections: role, goal, context, constraints, inputs, procedure, output, done-when.
   - No `part-of` or `task` link. If it came through a job ask, add links `[{type: cites, to: <ask h>}]`.
2. **Add the pointer lines.** Take them from the repo README's "Source of truth" section; if it has none, ask the repo owner. Use the ones that apply:
   - `memory: <project session> h_...`
   - `ssot: files <owner>/<repo>@<40-hex sha> <paths>`
   - `ssot: sysml <owner>/<repo>@<sha> <dir>`
   - `ssot: sysmledge <projectId>@<rev.sha> stale: <rev.stale>`

   A brief with a `sysmledge` pointer says in its procedure:
   - independent desk reads go in one turn as parallel calls;
   - `validateModel` runs once per proposal;
   - only the read-only checks are allowed (`stageDelta` with `dryRun: true`, `validateModel`, `rev_status`), and no `saveDesk` or `reproject`.

   Desk mechanics: [`sysmledge`](https://github.com/chouswei/skills-sysml/tree/main/sysmledge). Desk plus board: sysmledge-atelier-cowork.
3. **Issue two tickets** with `createTicket` (HostTicket required):
   - a `read` ticket on the project memory session (one per repo; fact and decision rows only; `guide {name: project-memory}`);
   - a `readwrite` ticket on the solo session.
4. **Deliver the tickets safely.** Write the run's launch prompt, with both tickets, to a file only you can read (mode 600 in a mode-700 temp folder). Pass it to the run as an appended system-prompt file, never on the command line. Delete the file when the run exits. Never put a ticket in a row, commit, PR, report or command line. Only the Atelier account key is a secret, and it never goes in a brief.
5. **Give the run only the tools it needs.** That means the Atelier tools for a board job, and Atelier plus SysMLEdge for a desk job. If the brief needs a tool the run lacks, the run writes a `blocker` row (reason `mcp`) and ends; it never widens its own tools.
6. **Arm the wake.** Before launch, call `awaitRow` once on the brief row and pass your own agent id, so the account's wake relay wakes you when the end row lands. Follow the served `wake-relay` playbook for setup and refusals. On `no_route`, fall back to one stall timer of your own. Never cancel the await before the wake.
7. **Launch and end your turn.** Pick the model for the run from your team's role map (roles only in briefs). Use the default tier unless the job changes an interface, access, security or architecture, and say which. The run is sized to its turn cap, with the files it reads named in the brief.

## During the run
- The brief asks for the outcome: the job done and checked against its done-when, not a draft.
- The run reviews its own work inside the run, as a fresh pass that follows [`pr-self-review`](https://github.com/chouswei/skills-design/tree/main/pr-self-review), and writes RESULT (template in claude-code-handoff-timing).
- The run keeps one progress note linked `part-of` to the brief and keeps it current. On resume, it reads that note first.
- The run commits and pushes early. At its turn cap it writes a checkpoint (what passed, what is left, the last commit) so it can be resumed once.
- The run ends with one end row:
  - kind `done` or `blocker`;
  - first line `<kind> | solo: <slug> | <result>`;
  - links `[{type: task, to: <brief h>}, {type: cites, to: <brief h>}]`.
- Then the run calls `finish {status: <that kind>}`.
- Remote commands run in a non-login shell, each wrapped in a timeout, so a hang fails fast.

## After the run
1. On the wake, read the end row and RESULT only. Check by report:
   - the PR head sha matches RESULT;
   - CI is green;
   - the not-run checks are listed.

   Re-check yourself only when RESULT is missing, contradicts CI, or the change touches architecture, an interface or a requirement.
2. Disable both tickets (`disableTicket`) and delete the launch prompt file.
3. **Check the card.** After writing the brief, and again after the end row, call `projection` and confirm the card's bucket:
   - open after the brief;
   - finished after `done`;
   - blocked after `blocker`.

   If the bucket is wrong, fix the row kind first.
4. Report to the human with the session name and a plain job label, never a bare row or session id.

## Rules
- The same failure twice: write a blocker row naming the step, both tries and how each failed.
- Never edit a brief, and never edit or tombstone it to close the job; the end row closes it.
- A follow-up is a new brief linked `replaces` to the old one.
- A job that outgrows solo moves to `run-job` (atelier-symphony).
- A usage-limit stop is not a failure. Save state (commit, push, a progress note naming the commit), write a `blocker` row (reason `usage-limit`, with the reset time), and resume once after the reset.
- A run that printed only retries for a long stretch is stopped, not failed. Read its log for the error it kept retrying, then resume once from the last pushed commit; do not relaunch unchanged.

## Failed-task list
Keep a list of tasks whose failure is final: blockers not resumed, retries exhausted, or jobs killed. Checkpoints and usage-limit stops do not count.
- The list lives as `note` rows on the solo session, first line `failed-task-list | solo: <slug>`, each linked to its brief and the failing check.
- Copy lasting failures into `IMPOSSIBLE.md` at the repo root.
- When the model behind a role changes, rerun the list with the same briefs and checks.

## Checks
- The brief row is kind `task`, with the exact first line and the eight sections.
- The tickets went only into the mode-600 launch file and were disabled after the run.
- One end row closed the job, and `projection` showed the right bucket.

## Done looks like
One brief row, one progress note, and one `done` or `blocker` end row on the solo session. The tickets are disabled, the card is in the right bucket, and the human was told the result with the session name and job label.

## History
- 1.0.0: 2026-12-11 first public edition.
