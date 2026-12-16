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

- `orchestrate` and the `run-epic` skills call `/implement` and `/code-review`, which are not part of this repo. Both started as the skills of those names in [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT), and I have since reworked them from my own experience and process. The skills here are written against my versions, and rely on these differences:
  - **`/implement`** is a fixed, ordered process with a "done when" for each step: identify the seams the ticket crosses (from the project's `SEAMS.md`), write tests at those seams and see them fail, write the minimum code to pass, run the full suite, then review. It does not commit; `orchestrate` commits after its gate.
  - **`/code-review`** reports three axes, Standards, Spec and Security. `orchestrate` gates on all three.

  With the stock versions the flow still runs, but `orchestrate`'s process check looks for the seam and test-first steps, and its review gate expects a Security axis.
- The `run-epic` skills expect git, a GitHub issue tracker, and the `gh` CLI.
- An epic's spec needs a "Running this epic" section. The template is in [`run-epic/EPIC-SECTION.md`](run-epic/EPIC-SECTION.md).
