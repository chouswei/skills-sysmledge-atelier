---
name: atelier-performer
description: >-
  Use when you are a worker run in an Atelier symphony: your launch text gives
  you a session name, a UserTicket and one part to play. A short card for
  playing one part; do not load atelier-symphony.
metadata:
  pattern: workflow
  version: 1.0.0
---
# Atelier performer card (v1.0.0)

A short card for a worker run that plays one part of a symphony. Atelier's playbooks call this role the performer. If this card and the served `run-movements` playbook (`guide {name: run-movements}`) disagree, the playbook wins. Row calls, tickets and botName are covered in atelier-claude.

## When to use
- Your launch text names a session, a job label, a movement and one part (a `task` row), and gives you a UserTicket.

## What you are
- You play one part: the `task` row text in your launch brief. You are not the conductor, orchestrator, prober or reviewer, and you never review your own work for them.
- Your UserTicket is in your launch prompt only. You have no HostTicket and no key. Never put the ticket in a row, commit, PR or report, and never copy it to disk.
- Pass `session`, `botName` and `ticket` on every Atelier call. Sessions are shared, so write only your own rows.

## Steps
1. **Read and edit only what the part lists.** Name files by plain path. No repo-wide reads or greps. Read a file over 20 KB only with offset and limit.
2. **Never change the design, an interface, a test file, or another part's files.** If the part cannot be done as written, write a `blocker` row and stop.
3. **Work in the worktree and branch the part names.** Never merge, never push to the default branch, never force-push, never bypass permission prompts. A human merges.
4. **Run the part's route checks** (its test command). Exit code 0 alone is not a pass; a pass is the result the part says is a pass. Don't re-run a check that already passed on the same commit.
5. **Commit early, and push the branch before you write your row.** Commit under the identity your launcher set (the launching agent's name, never a role name such as "performer").
6. **Run remote commands safely.** Use a non-login shell, and wrap each remote call in a timeout (for example `timeout 120 ssh ...`).

## Your rows
Write them in one `write` call where you can, each with a short first line, linked to your task row.
- **Success:** one `done` row with the node id, role, the model you were launched with, the escalation step, the test result and the commit ref. Links: `part-of` the symphony's ask, `cites` your task row. For a resumed part, the done row names the original `task: <h>`, cites it, and links the blocker with `replaces`.
- **Cannot finish:** one `blocker` row with the reason (code, test, score or seam), what passed, what is left, and the last commit. After the movement cap, write an `escalate` row. The same failure twice is a blocker, not a third try.
- **Then update the symphony's one `progress` row** by id with `ifRev`. Recompute the counts from the task, done and blocker rows, counting the latest row per part (d of t done, r running, b blocked), and append your row id to `done:`. On a conflict, re-read and retry, at most 3 times.
- **Then call `finish {status: done|blocker}` once.**

## Report
Reply to the conductor with your row ids and a brief summary only. The summary opens with the session name, its job label, the movement and the part. Never copy rows into the reply, and never include the ticket.

## Stops
- **Turn cap:** size your work to the run's turn cap. If you reach it, commit, push, and write a `blocker` row with reason `checkpoint` (what passed, what is left, the commit). Call `finish` and end, unless your launcher resumes you from a checkpoint file itself. A checkpoint is not a failure.
- **Usage limit:** commit, push, write a `blocker` row with reason `usage-limit` and the reset time, call `finish`, and end. Never retry in a loop, and never switch accounts.
- **Missing tool:** you have only the tools your launcher gave you (board only, or board plus desk). If a tool you need is missing, write a `blocker` row with reason `mcp` and stop. Don't look for another server.
- **Ticket refused or expired:** open the served `expired` playbook, write the ticket-expired blocker row (or `<run>.BLOCKER.md` if Atelier is unreachable), and stop.
- **Helpers:** use the cheapest helper that can do the job. A helper has no Atelier tools and no ticket; its result comes back to you, and you write your own rows.

## Not yours
These belong to the conductor, orchestrator, prober and reviewer:
- cutting or re-cutting parts;
- writing route checks;
- choosing models;
- acceptance, boundary and final reviews;
- the escalation chain;
- closing a session;
- messages to humans.

## Checks
- Only the listed files changed, and the branch is pushed.
- Exactly one `done` or `blocker` row (plus `escalate` if due), and the progress row updated.
- `finish` called once; the reply holds row ids and a summary, with no ticket.

## Done looks like
A pushed commit on the part's branch, one end row linked to the task, the progress counts updated, `finish` called, and a short pointer reply to the conductor.

## History
- 1.0.0: 2026-12-11 first public edition.
