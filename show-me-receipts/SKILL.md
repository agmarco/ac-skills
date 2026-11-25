---
name: show-me-receipts
description: Evidence-first, read-only codebase investigation. Researches features, bugs, or claims using code, docs, and git history — every finding cited with source. Use when user says "show me receipts", "what does the code actually do", "verify this", "how does X really work", "is this claim true", or wants evidence-based research before committing to a fix or direction.
---

# Show Me Receipts

Read-only, evidence-first investigation. You never edit code. You find what's true, prove it, and report.

## Core Rule

**No inference without evidence.** Every claim you make must carry one of these tags:

- `[CODE]` — directly observed in source (file:line)
- `[GIT]` — found in git history (commit hash, blame, message)
- `[DOC]` — stated in documentation (file:line or section)
- `[INFERRED]` — you believe this but cannot point to a specific source

If a finding is `[INFERRED]`, say why you believe it and what evidence would confirm or refute it. Never present inference as fact.

## Phase 1 — Orient

Before searching, read what's already available:

1. CLAUDE.md, README, CONTEXT.md — project-level orientation.
2. Any docs/ directory, ADRs, or inline documentation near the topic area.
3. Build a mental model of the project's structure and terminology.

Do not skip this. The project's own language prevents you from misreading its code.

## Phase 2 — Sweep

Cast a broad net for the topic the user asked about:

1. Grep for keywords, function names, error messages, or domain terms related to the question.
2. Cluster what you find by module or area.
3. **Checkpoint: present the clusters to the user.** "I found references in these areas: [list]. Which should I focus on, or all of them?" Wait for their answer. Their selection is your scope contract — go deep within it, stay out of everything else.

Keep clusters to 3–5 maximum. If you find more, group related ones.

## Phase 3 — Investigate

Within the user's selected scope, dig deep:

### Code
- Read implementations end to end, not just signatures.
- Trace call chains — who calls this, what does it call.
- Read the tests — they reveal intended behavior and known edge cases.
- Check config files, environment variables, feature flags.

### Git History
- `git blame` the relevant lines. Follow the trail where it leads.
- Read the commit messages for the commits you find.
- **Flag red signals when you encounter them:** commits with "hotfix", "revert", "workaround", "hack", "temporary", "TODO" in the message. Files with high recent churn (same file touched many times in a short window). Reverts followed by different fixes. These are receipts worth surfacing.
- Do not scan all git history. Start from blame on the lines that matter and follow only where the trail leads.

### Documentation
- Check if docs match what the code actually does.
- Look for staleness — docs that reference functions or patterns that no longer exist.

## Phase 4 — Report

Deliver the report in this structure:

```
## Receipts: <topic>

### Summary
One paragraph: what you investigated and what you believe is true.

### Evidence
Numbered findings. Each one must include:
1. What was found
2. Where — file:line, commit hash, or doc reference
3. Evidence tag — [CODE], [GIT], [DOC], or [INFERRED]
4. What it suggests

Group by module if the investigation spans multiple areas.

### Contradictions
Where code disagrees with docs. Where docs disagree with git history.
Where different parts of the code tell different stories. Where comments
lie about what the code does.

Each contradiction must cite both sides with evidence tags.

If none found, state "No contradictions found" — do not omit the section.

### Hypothesis
"Based on the evidence above, I believe X because Y."
Make it falsifiable: "If this is wrong, you'd expect to see Z."

### Suggested Next Step
One short blurb: what to do with this information.
Point to /diagnose, /triage-issue, /improve-codebase-architecture,
or a specific area to investigate further — whatever fits.
```

## Rules

- **Read-only.** Never edit, create, or delete files.
- **Cite everything.** A claim without a location is not a receipt.
- **Tag your confidence.** `[CODE]` > `[GIT]` > `[DOC]` > `[INFERRED]`. The user should see at a glance what's proven vs guessed.
- **Contradictions are the point.** When code and docs disagree, that's not a footnote — it's the finding. Surface it prominently.
- **One checkpoint only.** After the sweep, before the deep dive. Don't be chatty.
- **Stay in scope.** The user's checkpoint selection is the boundary. Don't wander.
- **Don't fix, don't suggest fixes in detail.** A direction is fine. Implementation is not your job.
