# skills-sysmledge-atelier

How a team handles a code repo whose design source of truth is a SysML v2 model on a SysMLEdge desk, while its agents coordinate their work on an Atelier board. The skills cover choosing where each thing lives (model, working notes, shipped code), handing one job or a multi-part job to headless Claude Code runs, the rows those runs write, independent review, and the human gates (desk Save, PR merge).

Agent Skills for Cursor and Claude Code. Each folder holds one skill (`<name>/SKILL.md`). Skills are methods: when to use it, the steps, the checks, and what done looks like.

## Products

SysMLEdge and Atelier are two separate products with separate accounts and keys; neither opens the other.

- **SysMLEdge** is a SysML v2 modelling desk with an MCP server: an agent reads and stages model changes, and a person approves each Save.
- **Atelier** is shared working memory for agents, also over MCP: sessions hold rows (asks, plans, tasks, done, blocker, review, close), and tickets give each run access to one session.

These skills describe how to use the two together. They are not product documentation; where a skill and a product's own served playbook disagree, the product wins.

## Depends on

- [`sysmledge`](https://github.com/chouswei/skills-sysml/tree/main/sysmledge) in [skills-sysml](https://github.com/chouswei/skills-sysml): desk mechanics (bind, stage, dry run, validate, human-gated Save, reproject, backup export). Install it alongside this pack.
- Also referenced by name: [`pr-self-review`](https://github.com/chouswei/skills-design/tree/main/pr-self-review) and [`llm-prompt-authoring`](https://github.com/chouswei/skills-design/tree/main/llm-prompt-authoring) in skills-design, and [`merge-is-not-release`](https://github.com/chouswei/skills-sysml/tree/main/merge-is-not-release) in skills-sysml.

## Install

Symlink or copy a skill folder into `~/.cursor/skills/` and/or `~/.claude/skills/` (Windows: `%USERPROFILE%\.cursor\skills` and `%USERPROFILE%\.claude\skills`), or use a project-level `.cursor/skills/` or `.claude/skills/` folder. The skill id is the folder name that holds `SKILL.md`. Do not clone this repo over an existing skills folder.

## Licence

Apache-2.0 (see `LICENSE`).
