---
name: sysmledge-atelier-cowork
description: >-
  Use when one job uses both a SysMLEdge desk (the model, projected at a git
  rev) and an Atelier board (shared working memory for agents), or when you
  must choose between an Atelier board, the desk only, and local files. Covers
  the source-of-truth map, the memory choice, the desk-to-board handoff (who
  stages, who Saves, reproject, backup export), keys and the human gates.
metadata:
  pattern: workflow
  version: 1.0.0
---
# SysMLEdge and Atelier co-work (v1.0.0)

Desk mechanics are in [`sysmledge`](https://github.com/chouswei/skills-sysml/tree/main/sysmledge) (skills-sysml). Board mechanics are in atelier-symphony and atelier-solo. This skill covers only what sits between them.

## When to use
- A job reads or changes the SysML model on a SysMLEdge desk and also keeps its plan, tasks and results on an Atelier board.
- You are deciding where a job's working notes should live.

## 1. Where each thing lives

| Thing | Home | Status |
|-------|------|--------|
| Product design (SysML) | the owning repo's SysML tree (for example `sysml-models/`) | repo-SSOT mode: canonical; SysMLEdge mode: backup, kept current by the export PR |
| Desk on SysMLEdge | `projectId@rev.sha` on the `sysmledge` MCP | repo-SSOT mode: a derived projection; SysMLEdge mode: the working truth. Either way it changes only by staging (`stageEdit` / `stageDelta`) and a human-gated Save (`saveDesk`) |
| Atelier rows | the job's session | work in progress (asks, plans, tasks, done, blockers, reviews); never the final design |
| Git repo | the repo | what shipped: code, CI, the model backup export; the human merge is the gate |

Each repo declares its mode in its own repo instructions (`AGENTS.md` / `CLAUDE.md`):
- **Repo-SSOT mode:** the repo's SysML is canonical; the desk projects it at a rev.
- **SysMLEdge mode:** the hosted graph is the working truth; the repo's SysML is the backup.
- **No mode declared:** ask the repo owner. Never guess.

Cite the mode in the job's `ask` row (`ssot: repo` or `ssot: sysmledge`).

## 2. Memory choice
Pick one store per job and name it in the brief (`memory: ...`):
- **Atelier board:** the default for a multi-part job run as a symphony (atelier-symphony).
- **Atelier solo:** one run and one brief row on the agent's standing solo session (atelier-solo). A desk job's brief carries the pointer `ssot: sysmledge <projectId>@<rev.sha> stale: <rev.stale>`. Project memory then holds only the why, rulings, conventions and work in flight, never a copy of the design.
- **Desk only:** design work on one desk with no shared notes needs no board; the desk rev and the PRs are the record.
- **Local files:** a small solo job with no shared memory.

Never run a second store beside an open Atelier symphony for the same job. To switch stores: checkpoint, write a pointer from the old store to the new one, then switch.

## 3. Handoff steps
1. **Cite the rev.** The `ask` row names `desk: <projectId>@<rev.sha> stale: <rev.stale>`; each `plan` row carries the same as `deskRev:`. `rev.stale` must be `false` to plan or stage. `null` means unknown, not fresh.
2. **Pointers only.** Rows carry ids, revs, element qualified names, PR links and paths. They never carry design text: no SysML bodies, no proposal text, no whole files. A task row may carry the few model facts its part needs, each cited to `projectId@rev.sha`.
3. **Only the coordinator calls the desk.** Worker runs get `sysmledge` and `projectId@rev.sha` in their brief only when their part reads the desk, and they use read tools only. A run that checks a proposal may use `stageDelta` with `dryRun: true`, `validateModel {id}` once, and `rev_status`; it never does a real stage, `saveDesk` or `reproject`.
4. **Re-pin after a Save.** After a desk Save, the conductor re-pins the open task rows to the new `rev.sha` (atelier-symphony, "Model changes").

## 4. Who acts
1. The human's ask reaches the conductor: the agent that owns the job.
2. The orchestrator reads the desk at the cited rev and drafts the design change. The desk owner (the one agent that tends that desk) stages it: `stageEdit` or `stageDelta`, then `dryRun`, then `validateModel {id}` once. If another agent owns the desk, the conductor hands it that node with a row. A design change is its own node and a named review boundary.
3. A fresh independent reviewer run reviews the proposal and writes the `review` row.
4. Right before the go, the desk owner reruns `rev_status` and a `dryRun` on the current rev.
5. The desk owner Saves with `saveDesk {ids, confirmHumanSave: true}`, only after a human who may Save on that desk says yes in their own words to the agent that acts. A relayed or quoted yes never counts. One permit covers the Save plus this session's reproject (the default), so this session's `rev.sha` moves to the new commit.
6. Every other open session stays STALE on its old `rev.sha` until its own human-gated reproject.
7. Workers build from the saved rev. The job ends in one PR, after a fresh final combined review. A human merges.
8. The desk owner exports the desk (`exportDesk`; entries are `sysml-models/...`), commits it into the repo with its own git login, and opens a backup PR. A human merges it. The desk never pushes to git.
9. The conductor disables the worker tickets and writes the `close` row. Only the session owner closes the session.

## 5. Keys and tickets
- The Atelier account key and the SysMLEdge bearer token are secrets. Name them by path or environment variable only. Never print them, pass them, or put them in rows, prompts, commits, PRs or logs.
- An Atelier ticket is not a SysMLEdge token, and neither opens the other product. A ticket is a scoping fence between roles and sessions, not a credential. It may go in a run's prompt, but never in a row, commit, PR or log.

## 6. Human gates
Only the own words of the person who may give the go, said to the agent that acts, count. A go relayed by another agent never counts.

| Gate | Product | The human gives | The agent then |
|------|---------|-----------------|----------------|
| Open or close a desk | SysMLEdge | a yes in chat | `openProject` with `confirmHumanOpen: true` / `closeProject` |
| Save (plus this session's reproject) | SysMLEdge | a yes in chat | `saveDesk` with `confirmHumanSave: true` |
| Reproject another session | SysMLEdge | a yes in chat | `reproject` with `confirmHumanReproject: true` |
| Undo the last Save | SysMLEdge | a yes in chat | `undoSave` |
| Merge a code or backup PR | Git host | the merge itself | nothing; a human merges |
| Rotate a host ticket, share a session across accounts | Atelier | the account owner's word | follow the served playbook |
| Archive or close a session | Atelier | the session owner's word | the creator archives; only the owner closes |

## Checks
- The repo's SSOT mode was read from its own instructions, not guessed, and it is cited on the `ask` row.
- Every row that depends on the model cites `projectId@rev.sha`, and no row holds design text.
- Only the coordinator and the desk owner touched the desk; worker runs used read tools only.
- Every Save had a human's own yes; no agent set a `confirmHuman*` flag on its own.
- After a Save, the open task rows were re-pinned and a backup PR was opened.

## Done looks like
The job's `close` row names the PR and the desk rev it built against. The desk was Saved only on a human's yes, the backup export PR is open or merged, and no second store holds the job's notes.

## Glossary
- **rev:** `rev.sha` is the git commit the desk projects; `rev.stale` is `true` (behind), `false` (fresh) or `null` (unknown).
- **projection:** the desk's bound graph of the repo's SysML at a rev.
- **ticket:** an Atelier HostTicket (session creator) or UserTicket (one run). Not a key.
- **desk owner:** the one agent that tends a given desk.
- **symphony, movement, part, conductor, orchestrator, worker, prober, reviewer:** as in atelier-symphony.

## History
- 1.0.0: 2026-12-11 first public edition.
