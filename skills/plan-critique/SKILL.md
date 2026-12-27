---
name: "plan-critique"
description: "Critique a written implementation plan or design doc once with fresh eyes before coding. Use when the user asks to review, challenge or find gaps in a plan. Not for code review."
---

# Critique a plan

Find what would cause re-planning or rework. One pass, no review loop. Talk to the user in their language.

## 1. Choose critics

- **Default: one critic**, the Builder.
- **Add the Breaker** when the plan changes a data model, a public contract, security or a running system. Run both in parallel.

Never use more than two. Critics are fresh subagents, read-only. Give them the plan path and the repository, not the conversation or the author's reasoning. Without subagents, do each role yourself in turn.

### Builder prompt

> You must build what [PLAN PATH] describes and cannot talk to its author. Read the plan and the code it touches. List only the places where you would have to guess and a wrong guess would matter, and the claims about the code that are not true. For each: the question or false claim, evidence as file:line or plan section, and what changes in the plan depending on the answer. Rank by impact, at most 7. Skip wording, style and anything you could reasonably decide yourself. If nothing important is left, say so.

### Breaker prompt

> Assume [PLAN PATH] was built as written and had to be reworked a month later. Read the plan and the code it touches. Find the likeliest reasons: missing requirements, failure and concurrency cases, migration or rollback gaps, and later requirements that would force breaking a contract or the data model. Also name anything built in phase 1 that only a later phase needs. For each: a concrete scenario, evidence as file:line or plan section, and the smallest change to the plan. Rank by impact, at most 7. No generic advice. If nothing important is left, say so.

## 2. Judge the findings

Critics supply evidence, you decide. Open the cited code and drop findings that are wrong, generic or without a real consequence. Merge duplicates. Then sort:

- **Fix**: the answer is already in the code, the plan or an earlier decision
- **Decide**: only the user can answer, and the answer changes the plan
- **Accept**: a real risk that is not worth handling now

## 3. Report

Show the user:

1. Verdict: ready, ready after fixes, or needs a decision
2. **Decide** items, most important first, each with a recommendation
3. **Fix** items, one line each
4. **Accept** items, one line each

If the user asked only for a review, stop there and offer to apply the fixes. If they asked to improve the plan, apply the **Fix** items yourself and leave **Decide** items to them. Keep one author: critics never edit the plan.

Do not run another round unless an expensive decision changed. End with one line on whether the critique changed the plan, so the user can see whether this step pays off.