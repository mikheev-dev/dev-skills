---
name: "plan-feature"
description: "Plan a large feature before coding: parallel read-only recon, one synthesized plan, MVP-first phases. Use for multi-module or unclear work, not for small fixes."
---

# Plan a feature

Produce one plan file that a fresh agent could build from. Do not write production code. Talk to the user in their language.

If the change fits in a few files and the approach is obvious, say so and offer a short inline plan instead of this process.

## 1. Frame

Read just enough to write down, in under a page:

- **Goal** and who needs it
- **Must-have** requirements, then **later** requirements in priority order
- **Out of scope**
- **Expensive decisions**: choices that would take a migration or a broad rewrite to undo. Typical ones are data model and ownership, public API, component boundaries, sync or async, consistency and idempotency, security and tenant isolation
- **External sources and services**, and whether a second one is expected
- **Unknowns** that could change the plan

Ask the user only what the code cannot answer and what would change the plan. Ask it in one message.

## 2. Recon: 2-3 subagents, parallel, read-only

Turn the unknowns into 2-3 questions that can be answered independently. If one answer depends on another, run them in sequence or use one agent. Never exceed 3.

Useful splits:

- How the affected data, APIs and flows work today, and what depends on them
- Where something similar already exists: reusable code, conventions, past traps
- The riskiest external library, service or integration

Prompt for each:

> Answer this question: [one question]. Context: [goal and constraints]. Read only: do not change files and do not propose a design. Return at most one page: facts with file:line references, constraints, reusable code, risks, and what you could not determine.

Open the key files they cite yourself before relying on a claim.

## 3. Spike, only if needed

If an unknown can only be settled by running code, propose a throwaway spike on the riskiest path, in a separate worktree. Get the user's agreement first. Its output is a list of surprises. Discard the code.

## 4. Decide: stop for the user

Show, briefly:

- What recon found that changes the original idea, including contradictions
- Each expensive decision: 2 options at most, the trade-off, your recommendation
- For each later requirement, what would have to **break** to add it. Adding code is fine. Breaking a contract or the data model means the decision needs another look now

Wait for the user's decisions.

## 5. Write the plan: one author

You write the whole plan. Do not split the writing between agents.

### Phases

- **Phase 1 is the MVP**: the thinnest end-to-end slice that meets the must-haves and works for real. It contains the expensive decisions, not stubs for every future feature.
- **Each later phase adds one requirement** and leaves the system working. One phase is roughly one reviewable PR.
- Slice vertically by behaviour, never by layer ("all models", then "all services").
- Detail phase 1 fully. Give later phases a goal, acceptance criteria and known risks. Detail each when it is next, using what the previous one taught.
- Phases run one after another. Mark two as parallel only if they share no files and no undecided contract.

### Template

Save to `docs/plans/YYYY-MM-DD-<feature>.md`, or where the project keeps plans.

```markdown
# <Feature>

> Build phases one at a time with the `run-phase` skill.

## Goal / Out of scope
## Requirements
R1 (must) ... R2 (later) ...
## Decisions
Decision, reason, what it would cost to undo
## Design
Modules and their single responsibility, public contracts between them,
domain terms, dependency direction, external seams, existing code to reuse
## Global constraints
Rules binding every phase, including the design skill to apply
## Phase 1: MVP
Covers: R1. Goal, files, behaviours to test, steps, acceptance criteria
## Phase 2: <requirement>
Covers: R2. Goal, acceptance criteria, risks
## Open questions
```

For Python projects, use the `python-design` skill for the Design section and name it in Global constraints.

## 6. Self-check

Check the finished plan yourself and fix what fails:

- Every requirement maps to a phase, and every phase to a requirement
- Phase 1 is usable on its own
- No "TBD", "handle errors" or "similar to phase N" in phase 1
- Names, types and contracts agree throughout
- Failure cases, migration, rollback and observability are covered or explicitly out of scope
- Every cited file exists

Then give the user the path, the phase list and the open questions. For a large or risky feature, suggest one pass of `plan-critique`. Otherwise the next step is `run-phase` with the plan path and phase 1.