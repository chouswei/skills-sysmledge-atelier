---
name: atelier-claude
description: >-
  Use whenever a headless Claude Code run reads or writes Atelier rows, or is
  handed a session name, a UserTicket and row ids (task, digest, done or blocker
  rows). Covers ticket and botName on every call, allowed calls, reads and
  writes with ifRev, row kinds, blockers and the commit pre-flight.
metadata:
  version: 1.0.0
---
# Atelier for Claude Code runs (v1.0.0)

Atelier sessions hold agents' working notes as rows. Only the coordinator (the main run in the conductor or orchestrator role) writes structure rows. Sessions are shared by several jobs and agents, so write only your own rows. A helper or subagent gets no Atelier tools and no ticket unless its brief gives it a worker part; a helper without a ticket returns its result to the coordinator and stops. Symphony steps are in atelier-symphony; a solo run is in atelier-solo.

## When to use
- Your brief names an Atelier session and gives you a ticket and row ids to work from.

## Ticket and botName on every call
1. Use the session name, your botName and the UserTicket (or the HostTicket, if you created the session) from your prompt. Each running agent has its own botName; never share one.
2. Pass `session`, `botName` and `ticket` (or `hostTicket` for host calls) on every call. Never search the disk for tickets. Read them from your prompt only.
3. If the ticket is refused or missing for that session, write `<run>.BLOCKER.md` (session name and the refusal text, no secrets) and stop.
4. After the work, the conductor disables the worker tickets (`disableTicket`). Only the session owner closes a session.

## Allowed calls
- With a UserTicket: `guide`, `mySessions`, `search`, `read`, `traverse`, `changes`, `write`, `finish`, `leave` and `projection` (`write` and `finish` need a readwrite ticket). `awaitRow`, `cancelAwait` and the management calls need the HostTicket.
- With the HostTicket, as the session creator: `create`, `createTicket`, `disableTicket`, and rotate, archive or `handOver` only when the brief and the served playbooks allow. Never try a call you were denied, and never work around a denial; write a blocker instead.
- If a call is refused, follow the playbook the refusal names. If that also fails, write a blocker row.

## Read and write
- Write only to the sessions named in your brief, and only your own rows.
- `read()` (or `read(since)`) returns rows changed after `since`, plus `rev`, the last row revision returned (and `more` if paged).
- Pass the last `rev` you read as `ifRev` on `write`. The write is refused with `conflict` (the whole call rolls back) if a row you are updating has a later revision. New rows never conflict. On a conflict: read, merge, write again. After two conflicts on the same row, write a blocker and stop.
- A new row is `{kind, text, links?}`, where `links` are ids of related rows in the same session. Change a row with `{id, text}`; retire it with `{id, status: "tombstone"}`. A row's kind is fixed once written, so a `done` is a new row linked to its task.
- Read row ids from the server's replies; never guess them from sequence numbers.

## Row kinds
The coordinator writes structure rows; full formats are in atelier-symphony (references/rows.md). Each row's first line is one short line.
- `task | symphony: <slug> | movement: M<n> | files: <paths> | branch: <name> | finish: <check>`
- `plan | symphony: <slug> | movement: M<n> | deskRev: <projectId>@<rev.sha> | cap: <n>`
- `done | symphony: <slug> | task: <id> | movement: M<n> | result: <one line> | evidence: <commit, CI>`
- `blocker | symphony: <slug> | task: <id> | movement: M<n> | type: <interface, desk-rev, overlap or failure> | needs: <role>`
- `review | symphony: <slug> | movement: M<n> | pass or fix | must-fix: <task, files, item>`
- `digest | symphony: <slug> | movement: M<n> | done | open | next` (after each movement's acceptance)
- `close | <slug> | PR <url> | pending, merged or killed | <result>` (the symphony's end)

Write task and plan rows in one call. Link every done or blocker row to its task. Never paste file contents, keys or tickets into a row.

## Solo runs
A run launched solo writes only its progress note and one `done` or `blocker` row, linked `task` and `cites` to the brief, then calls `finish`. It never edits the brief (atelier-solo).

## Turns
- There is one completion channel: the done or blocker row, plus the wake relay for the agent that armed `awaitRow`. Status views and notifications are observation only, never a second wake.
- Write each done or blocker row as soon as a helper's result arrives, before ending the turn.
- A ticket belongs to its session. It passes to another agent only by `handOver`.

## Commit pre-flight (before every commit)
1. `git fetch && git status -sb`. If the branch is behind, `git rebase origin/<base>`. On a conflict, stop and write a blocker row.
2. Check that `git config user.name` and `git config user.email` are set. If not, stop; never invent an author.
3. Check that `git rev-parse --show-toplevel` is the repo named in the task, and that every output path is inside the folder you were given.
4. Never commit or push to the default branch, and never force-push.

## Checks
- Every call carried session, botName and ticket.
- Every write used `ifRev` from the last read.
- No row, commit or log holds a ticket or key.

## Done looks like
Your rows are written and linked to their task. A blocker, if any, names its reason. Tickets stayed in the prompt only, and the commits passed the pre-flight.

## History
- 1.0.0: 2026-12-11 first public edition.
