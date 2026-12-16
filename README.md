# Agentic coding skills

Personal skills for [Claude Code](https://claude.com/claude-code). They drive multi-step coding work through gated agent passes, and keep claims tied to evidence.

## Skills

| Skill | What it does |
|---|---|
| [`show-me-receipts`](show-me-receipts/SKILL.md) | Read-only investigation of a feature, bug or claim. Every finding is cited and tagged by how it was established. |
| [`orchestrate`](orchestrate/SKILL.md) | Takes one multi-checkpoint ticket through gated agent passes onto a ticket branch. Each checkpoint is built by a separate agent and verified before the next starts. |
| [`run-epic`](run-epic/SKILL.md) | Drives an epic one ticket at a time: orchestrates the ticket, gates it, has it audited by an agent that did not build it, opens its PR and hands back for a manual check. |
| [`run-epic-light`](run-epic-light/SKILL.md) | `run-epic` with each check run once, at the latest point that still catches what the check is for. |

## Install

Copy the skill folders into `~/.claude/skills/` (or a project's `.claude/skills/`). Keep `run-epic` and `run-epic-light` side by side: the light version reads the full one.

## Requirements

- `orchestrate` and the `run-epic` skills call `/implement` and `/code-review`, which are not part of this repo. They were written against the skills of those names from Matt Pocock's skills collection; any skills with the same names and roles should work.
- The `run-epic` skills expect git, a GitHub issue tracker, and the `gh` CLI.
- An epic's spec needs a "Running this epic" section. The template is in [`run-epic/EPIC-SECTION.md`](run-epic/EPIC-SECTION.md).
