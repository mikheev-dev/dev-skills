---
name: "run-phase"
description: "Build one plan phase or a described task with subagents: test-first builder with self-check, then an independent fresh critic, fixes and commit. Use to execute a plan phase or a medium task."
---

# Run a phase

You are the coordinator. You dispatch, verify and decide. You do not write the feature code yourself, not even small fixes: that fills your context and skips review. Talk to the user in their language.

The file handoffs, ledger and scoped re-review are adapted from Superpowers' subagent-driven-development (MIT, Jesse Vincent).

## Input

- `<plan path> <phase number>`: build that phase
- `<plan path>`: build the first phase not marked done
- `<plan path> all`: build the remaining phases one after another, stopping only for the reasons under Stop
- a task description without a plan: treat it as one phase, and write its goal and acceptance criteria first

If the change is a few obvious lines, say so and do it directly instead. If a task without a plan turns out to need expensive decisions (data model, public contract, security), stop and suggest `plan-feature`.

This skill replaces the "How to run a phase" section of a plan if there is one. Do not combine it with another plan executor.

## 1. Prepare

1. Read the plan: goal, decisions, global constraints, this phase.
2. Work on a feature branch or worktree, never on the main branch. If the working tree has changes you did not make, stop and ask.
3. Create the workspace `.phase-runs/<plan or task name>/` in the repository root, with a `.gitignore` containing `*` in `.phase-runs/`. If its `ledger.md` already exists, read it and `git log` first and resume from there. Trust them over your memory, and never rebuild a finished phase.
4. Run the test suite and note failures that already exist. Record the base commit (`git rev-parse HEAD`) in the ledger.
5. If the phase lacks behaviours to test or acceptance criteria, detail it now from the code and update the plan. Check that it does not contradict the decisions or global constraints.
6. Write `phase-N-brief.md`: the phase text, acceptance criteria, global constraints, relevant decisions, and exact names and types from earlier phases it relies on. This file is the only source of requirements for the builder and the critic.

Pass files, not pasted text: everything pasted into a prompt or printed back stays in your context. Never paste the history of earlier phases.

## Models

Set the model for each subagent explicitly if the host allows it, since the default may be the most expensive one. Use a mid-tier model for a well-specified phase and for most reviews. Use the strongest one for design-heavy phases and for reviews of concurrency, security or migrations. Avoid the cheapest tier for multi-step work: it takes more turns.

## 2. Build: one fresh subagent

Never run two builders at once in the same working tree.

> Read [brief path]: it is your requirements. Load the design skill ([python-design for Python], or read [path to its SKILL.md]) and write its short design note.
>
> Work test-first, one behaviour at a time: write a test, run it and see it fail for the expected reason, write the minimal code, see it pass, then refactor against the design skill. Never weaken, skip or delete a test to get it green. While iterating run the focused test, and run the full suite once at the end.
>
> Stay inside this phase. If something is ambiguous and a wrong guess would matter, or a decision in the brief turns out wrong, stop and report instead of guessing. Stopping is fine; silent doubt is not.
>
> The brief is binding for behaviour. The file layout it names is a proposal. End the design note with a REQUIRED section "Layout": the source tree as it will be after this phase, with the capability each module serves. If the modules of one capability lie loose next to unrelated ones, or the brief's layout breaks a rule of the design skill, propose the better layout and report NEEDS_CONTEXT before you write code.
>
> Do the work yourself. Do not spawn subagents, and above all no reviewer: an independent review is already scheduled.
>
> Before you finish, run the design skill's self-check on your diff and fix what fails. Run the full tests, linter and type checker. Commit on the current branch. Do not push.
>
> Write the full report to [phase-N-report.md]: design note, files changed, each acceptance criterion with the test that covers it, the failure message you saw for each new test, commands and results, deviations and surprises. Reply with at most 15 lines: status (DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT or BLOCKED), commits, test summary, concerns.

On NEEDS_CONTEXT, answer from the plan or code and resume the builder. On BLOCKED, give more context, a stronger model or a smaller phase. Do not send the same request again unchanged. If only the user can answer, see Stop.

## 3. Verify

Do not trust the report. Run the tests, linter and type checker yourself and look at `git diff --stat [base]..HEAD`. If something fails or files outside the phase changed without a reason, send it back before spending a critic on it.

Then write the diff to a file: `git log --oneline`, `git diff --stat` and `git diff -U10` for `[base]..HEAD` into `phase-N-review.diff`. Always use the recorded base, never `HEAD~1`.

## 4. Critique: one fresh subagent, read-only

It must be a new agent, not the builder and not you. Do not give it the builder's report or reasoning. Do not tell it what to ignore or how severe something is: judge its findings afterwards.

> Requirements: [brief path]. Change: [diff path], range [base]..[head]. Do not edit files or change git state. Do not spawn subagents. The full suite has passed; run a focused test only to settle a specific doubt.
>
> 1. Requirements: is each acceptance criterion really met? Is anything missing, or built that was not asked for?
> 2. Correctness: bugs, error paths, edge cases, concurrency, security.
> 3. Tests: would they fail if the behaviour broke? Look for tests that only check mocks, and for weakened or removed tests.
> 4. Design: follow the `design-review` skill for the same range (or read [path to its SKILL.md]). Search the codebase for logic the change should have reused.
> 5. Structure: list the source tree as it is after the change, not only the changed files. For each module name the capability it serves. The requirements are binding for behaviour; the file layout they prescribe is a proposal, and you judge it like any other design choice.
>
> Report only findings with file:line, a concrete failure or cost, and the smallest fix. Mark each blocker, should-fix or note. List separately what you could not verify. If it is good, say so. End with a REQUIRED section "Structure": one line per capability with its modules, and a verdict for each capability whose modules lie loose next to unrelated ones.

If the changes touch money, security, a data migration or concurrency, you may run a second critic in parallel on that risk alone. Never more than two.

## 5. Fix

1. Check each finding against the code. Settle what the critic could not verify. Record every finding you reject in the ledger with the reason.
2. **Round 1**: resume the same builder with all real blockers and should-fix items in one message. If it cannot be resumed, start a fresh one with the brief, the report and the findings. Bugs get a failing test first. It commits and appends to its report.
3. Run the covering tests yourself. Then have a critic check **only the fix diff** against the findings: each one addressed or not, plus anything the fix broke. Other new ideas go to the ledger, not into the loop.
4. **Round 2**, if blockers or should-fix items remain: a fresh builder on a stronger model, told what was already tried. A builder that failed once often cannot see its own mistake. Repeat step 3.
5. Then stop the loop. Bring remaining blockers to the user. Record remaining should-fix items as open points.

Notes never enter the loop. Record them.

## 6. Finish

1. Mark the phase done in the plan. Record surprises, changed decisions and what they mean for the next phases. Commit that.
2. Add a line to the ledger: phase, commit range, open points.
3. Do not push, open a PR or merge unless the user asked.
4. Report in under 15 lines: what works now, what the critic found and what was fixed, what you rejected and why, open points, the next phase.

With `all`, detail the next phase using what this one taught and continue. After the last phase, run one `design-review` over the whole branch and give it the open points from the ledger: duplication between phases is only visible there.

## Stop and ask the user

- An expensive decision in the plan turned out wrong
- A requirement is ambiguous and the answer changes what gets built
- Blockers remain after two rounds
- The next step is destructive or reaches outside this branch: migrations on real data, pushes, deployments, new paid services

Everything else you decide yourself and list in the report.

## Without subagents

Do the build yourself, then tell the user that the review was not independent and suggest running `design-review` in a new session.