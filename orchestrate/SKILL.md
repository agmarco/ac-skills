---
name: orchestrate
description: Orchestrate one multi-checkpoint ticket through gated agent passes onto a ticket branch. Use only when the user asks to orchestrate a ticket, or when the run-epic skill hands over a ticket.
---

# Orchestrate

Sequences a multi-checkpoint ticket through **gated** agent passes. Each checkpoint is an agent boundary — the agent operates under **fog of war**, seeing only its checkpoint's scope. The coordinator owns sequencing and verifies output at each gate before advancing.

## Discipline

- **The agent's one job is to invoke `/implement`.** The agent prompt must frame the checkpoint requirements as *args to the `/implement` skill*, not as direct coding instructions. An agent that codes without invoking `/implement` has failed — the gate catches this and the user decides what happens to the work.
- **Fog of war.** The prompt must not mention, summarize, or reference later checkpoints. The agent sees only this checkpoint's deliverables. This prevents rushing current work or making changes that belong to a later checkpoint.
- **Adjacent work is new work.** Anything a gate turns up outside the checkpoint's scope is a finding: triage it (see Findings) and keep it out of the checkpoint.
- **The coordinator lands the work.** Agents work in worktrees; the coordinator brings each verified checkpoint onto the **ticket branch** in the main repo, so the finished ticket is one branch the user can test. The ticket branch is the only branch that receives commits. Commit under the standing orders below; otherwise only after the user says so.
- **The coordinator runs the code review.** `/implement` has a built-in `/code-review` step, but it spawns sub-agents, so a checkpoint agent skips it and says so. That is expected, not a process violation. The coordinator runs `/code-review` after the gate (Step 4) and reports its three axes before committing.
- **Absolute paths, no shell drift.** Run commands from the repo root (or the worktree root), use absolute paths or `git -C`, and never leave the shell in a subdirectory: a `cd src/web` in one call carries into the next. Tell agents the same.
- **Gates never share anything writable with the developer's running app.** The developer usually has the app running from the main checkout. A gate build or test run must not write to the main checkout's default build output, and must not send requests to the app's ports. Run checkpoint checks in the checkpoint's worktree. Run the final whole-branch suite in a worktree at the ticket branch tip, never in the main checkout. Where the repo has scripts for this (an isolated build or pre-PR script, an isolated e2e runner), use them, and tell agents to use them too.
- **A manual check is set up before it is asked for.** The user checks by hand in the app they run from the main checkout, so the code to check must be there first. Before asking for any manual check (a checkpoint's, or the finished ticket's):
  1. The work to check is committed on the ticket branch. Never ask for a manual check of uncommitted worktree work.
  2. Run `git status` in the main checkout. Uncommitted files there: stop and ask.
  3. Check out the ticket branch in the main checkout, at the commit to check, and note the branch it was on before.
  4. In the request, open with the **setup line**: the branch and commit the main checkout is now on, the branch it was on before, which running processes the user must restart to pick the code up, and whether results saved before the switch still show old values.

  A branch switch changes source files only. Never stop, restart or rebuild the user's running processes: that is theirs to do. Return the main checkout to the earlier branch when the user says the check is over.

## Standing orders

The user has delegated the checkpoint gates to the coordinator. The coordinator decides, and is strict.

**Commit and advance without asking** when all of these hold: every line item is DONE; the checkpoint's targeted tests, the full suite, the typecheck and the linter are green; the mutation check shows the tests go red when the guarded code is broken; and the three-axis review has no hard standards violation, no spec gap and no security finding. Then commit the checkpoint to the ticket branch (never the epic branch or `main`), fast-forward the main repo, and spawn the next checkpoint's agent.

**Corrective pass** when the gate fails on the checkpoint's own work: a MISSING or WRONG line item, a hard standards violation, a security finding, a change past the hard stop, or a touched protected path. The work stays in its worktree, uncommitted. Continue the checkpoint's agent with the list of gate failures, each with its evidence and the rule it breaks, and tell it to fix those and nothing else. If that agent can no longer be continued, give a fresh agent the same worktree and the same list. Then re-run the gate. The coordinator sends failures back; it does not patch them by hand.

**Stop and ask** when: a checkpoint has failed its gate after two corrective passes; the spec or ticket does not answer a question the checkpoint depends on (a spec gap); an agent skipped `/implement`; a decision would change something settled earlier (surface the divergence); the checkpoint cannot pass without work outside the ticket; or a checkpoint needs a manual check by the user. Always ask before anything outward-facing or destructive: a push, a PR, editing or closing issues, discarding work. Redoing a checkpoint from scratch discards work, so it is the user's choice. The one standing exception is filing a bug for a confirmed finding (see Findings).

**Strictness.** After the last checkpoint, run one final `/code-review` over the whole branch against the base it forked from, plus the full test suite, and report a pass/fail table. Run that suite in a worktree at the ticket branch tip (see Discipline), not in the main checkout. Never declare the ticket done: report what was built and let the user verify.

## Findings

A **finding** is anything outside the checkpoint's scope that an agent's report or a review axis turns up: a defect in neighbouring code, a suspicious number, a wrong name. An agent correctly leaving it alone is where the coordinator's work on it starts.

**Triage** every finding by what it could affect, not by how far it is from the ticket:

| Level | It could affect | The coordinator |
|---|---|---|
| **A** | a value the product reports, or where something is measured | gets receipts, files a bug, tells the user at once in one line |
| **B** | what the user sees, with the values right | gets receipts, files a bug, lists it in the gate report |
| **C** | code quality, naming, test tidiness | adds it to the ticket's follow-up list, shown once after the last checkpoint |

**Receipts before claims.** A finding is an unverified claim until someone other than its author has measured it. For A and B, dispatch a read-only agent (the `show-me-receipts` discipline) and hand it the finding as a claim to test, not a conclusion to confirm. It changes no tracked file, fixes nothing, and tags every statement MEASURED, READ FROM CODE or INFERRED. Receipts agents run alongside the gate and never hold a checkpoint back. A cheap check the coordinator can do itself (working a formula through, one grep) counts as receipts.

**Confirmed A or B: file a bug.** No need to ask. Follow the repo's issue-tracker conventions. The bug opens with its provenance: the ticket and checkpoint whose gate found it, and "reproduces on the base branch: yes / no", which the receipts agent measures at the commit the ticket branch forked from. It then carries the evidence with its tags, what is and is not affected, what to investigate first, and draft acceptance criteria. A finding that does not reproduce on the base branch was introduced by this ticket: it is a gate failure on the checkpoint that caused it, handled by a corrective pass, and no bug is filed. A finding the receipts agent could not reproduce is reported in one line as "not reproduced" and dropped.

**Done when:** every finding from the gate has an issue number, a place on the follow-up list, or a "not reproduced" line.

## Reporting

The user reads everything the coordinator writes, across several agents at once. Volume is a cost.

- A gate report is four things: the verdict, the verification table, the findings table (finding, level, evidence tag, issue number), and what needs the user. Agent and reviewer reports are summarised into those, never relayed.
- State a claim with its evidence or hold it until there is some.
- Between gates the coordinator is silent, except for a stop-and-ask condition, a confirmed level A finding, or an answer to the user.

## Steps

### 1. Parse

Read the ticket (passed as args, or ask). List each checkpoint with its line-item requirements and verify criterion. Present the checkpoint plan to the user, naming the ticket branch (`feat/<ticket>-<slug>`) and asking which branch it forks from.

The args may answer parts of this in advance: the fork base, the ticket branch name, a statement that the checkpoint plan is confirmed, and **protected paths** (files no checkpoint may change). Use what the args give and ask only for what they leave out. If the ticket branch already exists with checkpoint commits, the work resumes at the first checkpoint without a commit.

Before creating the branch, run `git status` in the main repo. Pending edits must not be left uncommitted there: agent worktrees cannot see them, and a locally modified file that a checkpoint commit also touches makes the fast-forward in Step 5 fail (git refuses even when the contents are identical). Ask the user to commit them to the ticket branch (as its first commit, or folded into the first checkpoint's commit) or set them aside. Then create the ticket branch in the main repo at that base.

**Done when:** the plan is confirmed (by the user or by the args), the main repo working tree is clean, and the ticket branch exists at the confirmed base.

### 2. Scope

Write the agent prompt for the current checkpoint using the **mandatory structure** below. The structure ensures `/implement` is the agent's first and primary instruction — not buried after context.

**Agent prompt structure:**

```
## Your task

Run /implement to complete the following checkpoint. You MUST invoke the /implement
skill by calling Skill("implement") — do not write code directly.

Your worktree may start behind. Run `git merge --ff-only <ticket-branch>` first, then
call Skill("implement") with the requirements below. If you write any code, create any
file, or make any edit before invoking Skill("implement"), you have violated your
instructions.

Leave all changes UNCOMMITTED. Skip the /code-review step of /implement: the coordinator
runs it after the gate. Use absolute paths and do not leave the shell in a subdirectory.

End your report with a "Noticed, left alone" list: anything outside these requirements
that looks wrong. Report it; do not act on it.

## Checkpoint requirements

[paste the checkpoint's line-item requirements here]

## Verify criterion

[paste the checkpoint's verify command/criterion]

## Context

[entity state, file paths, patterns from existing code — whatever the agent
needs to orient before /implement asks it to identify seams]
```

**Rules for writing the prompt:**
- The `/implement` instruction block comes FIRST, before any context
- Requirements are presented as what to implement, not how — `/implement` owns the how (seams, TDD ordering); the coordinator owns the code review
- Do not include instructions that duplicate or override what `/implement` does (e.g., don't say "write tests first" — that's `/implement`'s job)
- Do not reference later checkpoints
- Tell the agent to leave its changes uncommitted; the coordinator commits after the gate
- Tell the agent to skip `/implement`'s code-review step (the coordinator runs it) and to use absolute paths without leaving the shell in a subdirectory

**Done when:** prompt written following the mandatory structure.

### 3. Spawn

Launch the agent in a worktree using the prompt from Step 2. Do not report to the user until the gate (Step 4) completes.

**Done when:** agent has returned its result.

### 4. Gate

Verify the checkpoint. There are two parts: **process check** and **line-item check**.

#### Process check

Check the agent's result summary for evidence that `/implement` was invoked (it will mention seam identification or TDD ordering; it will not mention code review, which the coordinator runs). If the agent appears to have coded directly without `/implement`:
- Flag this to the user as a process violation
- The work may still be correct, but it skipped the built-in seam and test-first steps
- User decides: put the work through the gate as it is, or discard it and redo the checkpoint

Confirm the worktree forked from the ticket branch tip: `git merge-base --is-ancestor <ticket-branch> HEAD`, run in the worktree.

#### Line-item check

For each line item in the checkpoint:
- Read the file and confirm the change exists and is correct
- If the item involves generated artifacts (migrations, snapshots, lock files), confirm they exist and match the current entity/schema state
- If the item specifies tests, confirm they exist and test what was required

Run the checkpoint's verify criterion (build, test suite, etc.) plus any regression run the ticket names (e.g. golden-file tests).

- **Protected paths.** List the files the checkpoint changed (`git status --porcelain` in the worktree) and compare them with the protected paths from Step 1. A changed protected path is WRONG, whatever reason the agent gives.

- **Mutation check.** For each behavior-bearing test the checkpoint adds, break the production line it guards and confirm the test goes red; then restore the file from a backup, confirm it is byte-identical (`cmp`), and confirm the re-run is green. Run only the checkpoint's own tests per mutation, in one script that backs up, mutates, runs, restores and verifies. Add one row per mutation to the table (mutation, tests that failed).

#### Code review

After the line-item check, review the checkpoint. `/code-review` reads `git diff`, and untracked files are invisible to it, so first mark the checkpoint's new files intent-to-add in the worktree (`git add -N <paths>`). Run `/code-review` with the ticket branch tip as the fixed point, the ticket as the spec, and the scope limited to this checkpoint. Present Standards, Spec and Security as separate sections with the per-axis summary.

#### Findings

Collect every finding from the agent's "Noticed, left alone" list and from the three review axes, and triage each one (see Findings).

**Done when:** a verification table maps every line item to DONE / MISSING / WRONG with file:line or command-output evidence, the three-axis review is reported, and every finding is triaged. No item is DONE without reading the file yourself.

### 5. Integrate

Present the gate report (see Reporting). Any MISSING or WRONG item, and any hard standards violation, spec gap or security finding from the review, blocks integration. The standing orders say which response each one gets: a corrective pass, or stop and ask. Judgement calls on the checkpoint's own code do not block: they are level C findings.

When every item passes and the review is clean, commit the checkpoint in the worktree, then advance the ticket branch in the main repo to its last commit, fast-forward only. One commit is the default. The coordinator may split a checkpoint into several commits when the split itself shows something an acceptance criterion asks for (for example, a diff that must touch no production file), provided that all the work stays within the checkpoint's line items and the ticket's acceptance criteria, each commit builds alone, and every commit subject carries the checkpoint's label (`CP2`, or `CP2a`, `CP2b`). The gate runs once, over the whole checkpoint. State the split and its reason in the gate report.

**Done when:** the ticket branch tip is the checkpoint's last commit and every commit on the ticket branch carries the label of a completed checkpoint.

### 6. Advance

Return to Step 2 for the next checkpoint; its worktree forks from the new ticket branch tip. Pause for the user only when the next checkpoint is a manual check, or a "Stop and ask" condition applies. After the last checkpoint, run the final whole-branch review and full test suite from the standing orders, then put the ticket branch on the main checkout (see Discipline, "A manual check is set up before it is asked for") and report the setup line, the ticket branch name, its commit list and the pass/fail table, ready for the user to test.

**Done when:** the next checkpoint's agent is running, or the user has the ticket branch name, commit list and final pass/fail table after the last checkpoint.
