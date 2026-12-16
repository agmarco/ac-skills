---
name: run-epic-light
disable-model-invocation: true
description: Drives an epic one ticket at a time like run-epic, with each check run once - suites where they apply, mutations at the ticket tip, the audit at the merge point
---

# Run epic, light

`/run-epic` with every check run **once**, at the latest point that still catches what the check is for.

Read [`../run-epic/SKILL.md`](../run-epic/SKILL.md) now and carry out every step of it as written, with the four differences below. Where the two files differ, this one wins.

Args: the epic's issue number.

If the spec's **Running this epic** section sets a rule for checkpoints that a difference below would relax, ask once at the first start (see `/run-epic`, Question) and write the answer into that section.

## 1. A check runs where it applies

Changes Step 3 (the checkpoint gates inside `/orchestrate`).

A check **applies** to a checkpoint when the files the checkpoint changed can reach the code the check exercises. List the changed files (`git status --porcelain` in the worktree) and decide each check of the spec's gate from that list. Unsure: it applies.

The checkpoint agent runs, and the coordinator reruns, only the checks that apply. The gate note names each skipped check with the changed files that make it not apply.

The ticket tip runs the spec's whole gate, whatever the checkpoints skipped (Step 4).

**Done when:** every check of the spec's gate is, for this checkpoint, either green or named in the gate note as skipped with its reason.

## 2. Mutations once, at the tip

Changes Step 3 and Step 4.

**At each checkpoint.** The checkpoint prompt asks for a **guard list**: for each behaviour-bearing test the checkpoint adds or changes, the production line it guards, as file:line. The coordinator confirms the list covers every such test in the diff and puts it in the gate note. The checkpoint is committed on this list; `/orchestrate`'s mutation check is not run here.

**After the last checkpoint, before the tip's gate commands.** One agent, in its own worktree at the ticket tip, produces the **mutation record** from the guard lists of all checkpoints. It works through one script kept outside the repo, which for each mutation:

1. applies one exact, recorded edit to the guarded line and saves the diff;
2. runs only the tests that guard that line and keeps the log;
3. restores the file, confirms it is byte-identical, and gives it a new write time, so that a build that trusts write times rebuilds the original.

The script runs every filter green before the first mutation and again after the last, and ends with a clean `git status`.

The mutation record has two tables: each mutation (file:line, the edit, the tests that went red), and each test of the guard lists with the mutation it went red under. Post it as a comment on the ticket's issue headed `run-epic: #<ticket> mutations`, with the folder that holds the script, diffs and logs.

Act on it:

- **A test with no red run** is a red gate on the checkpoint that added it: corrective pass, a new commit, and that test's row again.
- **A mutation that left every test green** while its tests are red under another mutation is a level C follow-up.

**Done when:** every test of every guard list has a red run in the mutation record, the restored run is green, and the record is posted.

## 3. The audit moves to the merge point

Changes Step 4 and Step 6.

**A ticket branch is not audited.** Its gate is the spec's commands green at the tip, `/orchestrate`'s final table, and the mutation record. Part 3 of its hand-back reads "not audited: the audit runs at the merge point". A criterion that is only true after the merge is settled by the coordinator when it settles the ticket (Step 1).

**At a merge point the gate runs with the audit**, once, over everything merged since the last merge point. Brief the audit agent, in a worktree at the epic branch tip, with these and nothing from the conversation, in this order:

1. The issue body of every ticket merged since the last merge point.
2. The spec's **Running this epic** section.
3. The command that shows the diff of the epic branch against the default branch.
4. Every gate note and mutation record of those tickets, introduced as "the coordinator's claims, to be tested", and the gate's outputs for the epic branch tip.

It returns one audit table per ticket, under `/run-epic`'s rules for rows, evidence and unaccounted changes. Post them as one comment on the epic's issue headed `run-epic: #<epic> audit`, and act on each row as `/run-epic` says, with one change: the fix for a NOT MET row lands on a branch forked from the epic branch tip, named for the ticket that owns the criterion, and goes through its own pull request into the epic branch (Steps 5 and 6) before the pull request into the default branch opens.

**Done when:** for a ticket branch, every command of the spec's gate is green at the tip that will be pushed and the mutation record is posted; for a merge point, the epic's issue also has an audit note for the epic branch tip in which every row is MET, a manual check, or settled by the user.

## 4. A fix from the manual check

Changes Step 6.

What the user reports from a manual check goes to the checkpoint agent that owns it as a corrective pass, with a test that goes red without the fix. The coordinator reads the diff, reruns only the checks that apply (difference 1), commits it on the ticket branch with the checkpoint's label, pushes, fast-forwards the main checkout, and adds an addendum to that checkpoint's gate note and a row to the mutation record. Then it tells the user what to look at again.

A report that changes a reported value, or that the ticket's criteria do not cover, is a Question first.

**Done when:** the fix is on the pull request and on the main checkout, and the gate note and the mutation record carry it.
