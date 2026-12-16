---
name: run-epic
disable-model-invocation: true
description: Drives an epic one ticket at a time - orchestrates the ticket, gates it, has it audited by an agent that did not build it, opens its PR, hands back for the user's check, and resumes from git and GitHub
---

# Run epic

Drives one epic, one ticket at a time. `/orchestrate` owns a ticket and its checkpoints. This skill owns the order of the tickets and everything between them: the epic gate, the audit, the pull request, the notes, and the cleanup after a merge. Every ticket ends with a **hand-back**: the user checks the ticket by hand and merges its PR.

Args: the epic's issue number.

## The epic's rules

The epic's spec has a section named **Running this epic**. It declares the epic branch, the return point, the ticket table with its blockers, the epic gate, the protected paths, the merge points, the reserved decisions and the open items. Read it at every start; it is the single source for all of them.

If the section or one of its items is absent, stop, name what is absent, and offer the template in [`EPIC-SECTION.md`](EPIC-SECTION.md).

## Deciding

**Decide by citation.** A question from `/orchestrate`, an agent or a gate is the coordinator's to answer when a written line answers it: the spec, the ticket, a coding standard, or one of these skills. Record the decision with that line in the gate note. With no such line, the question goes to the user.

**Answered in advance for `/orchestrate`:** the fork base is the epic branch tip, the ticket branch is named by the repo's convention, and the checkpoint plan is the ticket's checkpoints as written.

**Reserved for the user**, even where a line seems to answer: every reserved decision the spec declares; a spec gap; a change to something settled; work outside the ticket; discarding work; overruling an audit row; merging a pull request.

**Standing permissions**, for this skill only: push the epic branch, the return point tag and ticket branches; open pull requests; comment on the epic's tickets; file bugs for confirmed findings; and, for a ticket whose PR is merged, close its issue and delete its branch and worktrees.

## Question

Every question to the user, including each stop-and-ask that `/orchestrate` raises, is written to be answered cold, by someone who has just sat down.

**It opens with the question itself**: one sentence in bold, ending in a question mark, that the user could answer as it stands. A heading that names a topic ("Question 2: the module keys") is not a question. Nothing comes before it except, at most, one line saying what just finished.

Then, in this order and kept short:

1. **Options**: two to four, each with what choosing it means for the work in the worktree and for later tickets. For a yes-or-no question, what "yes" does and what "no" does.
2. **Recommendation**: one option, with the reason.
3. **Evidence**: only what the user needs in order to answer, each statement tagged MEASURED, READ FROM CODE or INFERRED.
4. **Why it is theirs to decide**: where it arose (epic, ticket, checkpoint, and who stopped: the coordinator, the checkpoint agent with the `/implement` step it was on, a review axis, or a receipts agent) and the rule that makes it the user's decision.
5. **State while waiting**: what is paused, what is kept, what is still running.

One question at a time; one that could affect a reported value goes first. Write the answer into the checkpoint's gate note. An answer that binds later tickets also goes into the spec, in the current checkpoint's commit. Then continue the agent that stopped.

## Steps

### 1. Position

The **position** is read from git and the tracker at every start, in a new conversation or after the user says a PR is merged. It is never taken from the conversation.

For each ticket in the table, read: the issue state, its PR (open or merged, and into which base), the ticket branch (local and remote) with its checkpoint commits, and its worktrees. On the first start, push the epic branch and the return point tag.

**Settle** each ticket whose PR is merged: confirm on the remote that the epic branch contains the ticket branch tip, return the main checkout to the epic branch if the hand-back left it on the ticket branch (uncommitted files there: stop and ask), fast-forward the local epic branch, close the issue, delete the ticket branch locally and on the remote, and remove the worktrees created for that ticket. The epic branch, the return point tag and every other worktree stay.

Then take the first of these that applies:

- **A ticket PR is open.** Say so and end. One ticket is in progress at a time.
- **The most recently merged ticket is a merge point, and the default branch lacks the epic branch tip.** Run the epic gate at the epic branch tip (Step 4), open the PR from the epic branch to the default branch if none is open, hand back (Step 6), and end. The next ticket starts once the default branch contains the merge.
- **A ticket branch exists.** That ticket is in progress; go to Step 2.
- **Otherwise** the next ticket is the lowest-numbered open ticket whose blockers are all closed; go to Step 2. When no ticket is left, report the epic's position and the bugs deferred to after the last merge point, and end.

Tell the user the position in one line, such as "#11-#13 merged, #14 next".

**Done when:** every merged ticket is settled, and either the run has ended with its reason stated or one ticket is named as current.

### 2. Guard

Run `git status` in the main checkout and in every worktree of the current ticket.

- **Uncommitted files anywhere: stop.** Nobody knows whether that work is complete. Ask the user (see Question), listing the worktree, the checkpoint it belongs to and the changed files, with these options: put the files through the checkpoint's gate as they are; save them as a patch file outside the repo, then discard them and redo the checkpoint; or leave everything untouched and end. Recommend the gate when the changes cover the checkpoint's line items, the redo when they are plainly partial.
- **Checkpoint commits only.** Count the gate notes on the ticket's issue and the checkpoints that have commits on the ticket branch (a checkpoint may have several commits, each labelled with it; see `/orchestrate`, Integrate). Equal counts: say "#14 in progress: CP1 committed, CP2 next" and continue. Unequal counts: stop and ask.

**Done when:** every checked tree is clean and the notes agree with the commits, or the user has answered.

### 3. Ticket

Call `Skill("orchestrate")` with the ticket number, the fork base, the ticket branch name, "plan confirmed", and the spec's protected paths. Then carry out its steps as its coordinator, with these additions:

- **Gate note.** After each checkpoint is committed, post one comment on the ticket's issue headed `run-epic: #<ticket> CP<n> gate`. It holds the verdict, the verification table, each decision made by citation with its line, the issues created, the level C follow-ups, the corrective passes used, and any answer the user gave. The gate note takes the place of presenting the gate report: until the hand-back, write to the user only a Question or the one-line notice of a confirmed level A finding.
- **Origin of a bug.** `/orchestrate` files a bug only for a finding that reproduces on the base branch. Have the receipts agent also test it at the return point, and write the result in the bug's provenance:
  - present at the return point: the bug predates the epic. It stays a standalone issue, the epic continues, and the fix waits until after the last merge point so that the epic gate keeps its meaning.
  - absent at the return point: an earlier ticket of this epic introduced it. Make it a sub-issue of the epic, then stop and ask before the next checkpoint.

**Done when:** `/orchestrate` has produced its final pass/fail table for the ticket branch tip, and the issue has one gate note per committed checkpoint.

### 4. Epic gate

The same gate guards every pull request: a ticket branch into the epic branch, and the epic branch into the default branch at a merge point. Run it in a worktree at the tip that will be pushed. `/orchestrate`'s final table already covers the whole-branch review and the full suites for that tip; run every other check the spec's gate declares as applying from this ticket.

A red gate means the code is wrong. Run the failing command on each checkpoint commit to find the one that turned it red, send that failure to a corrective pass (see `/orchestrate`), land the fix as a new commit on the ticket branch, and run the gate again. After two corrective passes that leave it red, stop and ask. A conclusion that a protected path should itself change is a reserved decision: stop and ask.

#### Audit

The coordinator wrote every checkpoint prompt and passed every checkpoint gate, so its verdict on the ticket is a claim by its author. Once the commands are green, a ticket branch is **audited**: one read-only agent that took no part in the ticket judges the branch against the ticket as written.

Dispatch the audit agent in a worktree at the ticket branch tip. Brief it with these four things and nothing from the conversation, in this order:

1. The ticket's issue body.
2. The spec's **Running this epic** section.
3. The command that shows the diff of the ticket branch against the epic branch.
4. The gate notes on the issue, introduced as "the coordinator's claims, to be tested".

It returns the **audit table**: one row for each acceptance criterion in the ticket, standing criteria included, marked MET, NOT MET or CANNOT TELL, with file:line or command-output evidence tagged MEASURED, READ FROM CODE or INFERRED. A row is MET only on MEASURED or READ FROM CODE evidence the agent gathered itself; a row that rests on INFERRED, or on a gate note alone, is CANNOT TELL. Below the table it lists every change in the diff that no acceptance criterion or checkpoint accounts for. It may build and run tests in its worktree; it changes no tracked file and fixes nothing.

Post the audit table, as returned, as a comment on the ticket's issue headed `run-epic: #<ticket> audit`. This **audit note** is counted apart from the gate notes.

Then act on each row:

- **NOT MET** is a red gate: corrective pass on the checkpoint that owns the criterion, a new commit, the commands again, and a fresh audit agent with the same brief.
- **CANNOT TELL** on a criterion the ticket marks as a manual check goes to the hand-back as a manual check. On any other criterion, gather the missing evidence, continue the same audit agent with it, and take a second CANNOT TELL to the user.
- **An unaccounted change** is a finding: triage it as `/orchestrate` does.

Where the coordinator believes a row is mistaken, that disagreement is a Question for the user, with the row and the coordinator's evidence side by side.

At a merge point the gate runs without an audit: every ticket in the epic branch was audited at its own pull request.

**Done when:** every command the spec's gate declares is green at the tip that will be pushed, with its output kept for the hand-back; and, for a ticket branch, the issue has an audit note for that tip in which every row is MET, a manual check, or settled by the user.

### 5. Pull request

Push the ticket branch. Run the repo's pre-PR check if it has one. Open the PR into the epic branch with the hand-back message (Step 6) as its body, and post the same message as a comment on the ticket's issue.

**Done when:** the PR is open against the epic branch and its URL is known.

### 6. Hand-back

Send the user this message, these eight parts in this order, and end the turn:

1. **Verdict and PR**: one line, with the PR link and its base.
2. **Gate table**: each gate command and each row of `/orchestrate`'s final table, pass or fail.
3. **Audit table**: the audit agent's rows as returned, and each row the user settled with their answer; at a merge point, "not audited: merge point".
4. **Issues created**: number, title, level, origin, evidence tag; or "none".
5. **Decisions made by citation**: the decision and its line, and each corrective pass with its checkpoint.
6. **Follow-ups**: the level C list.
7. **Manual checks**: what to look at by hand, taken from the ticket, with every CANNOT TELL row the audit sent here. Before sending the message, put the branch under the PR on the main checkout as `/orchestrate`'s Discipline says ("A manual check is set up before it is asked for"): the ticket branch, or the epic branch at a merge point. This part opens with the setup line.
8. **Needed from you**: merge the PR (at a merge point, the PR into the default branch as well), then start a **new conversation** and run this skill there with the epic's number. Say why in one line: the position is read from git and the tracker, so nothing is lost, and the next ticket starts with a short context.

Assemble part 3 from the audit note and parts 4 to 6 from the gate notes on the issue.

When the user says in this conversation that the PR is merged, settle the ticket (Step 1), tell the position, and repeat the suggestion of a new conversation. Start the next ticket here only when the user asks for that.

**Done when:** the message is sent and nothing is running.
