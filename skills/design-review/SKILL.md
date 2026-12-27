---
name: "design-review"
description: "Read-only design review of the current diff: duplication, structure, mixed responsibilities, reinvented wheels, SOLID versus readability. Use to check design or before declaring a task done."
---

# Design review (read-only, do not edit code)

## Scope

Review the changed code: `git diff`, `git diff --staged` and untracked files. If the working tree is clean, review the branch against its merge base with the main branch (upstream if there is one, otherwise origin). If the caller names a phase, a commit range or files, review that instead.

Read the modules around the change too: missed reuse and wrong placement are invisible in the diff alone. If there is a plan or task description, read it for expected extensions. Do not modify any file.

## Standard

Project conventions come first. For Python, load the `python-design` skill and check the change against its rules, citing the rule number. For other languages, use the sections below on their own.

## 1. Duplication

- Look for repeated logic, not just repeated text: same steps with different names, copy-pasted branches, parallel if/elif chains, repeated validation or parsing. Search the codebase for logic, constants and types that the change could have reused.
- Report it only if the copies would have to change together (shared rule, shared format). Two occurrences of simple code: note, don't flag. Three or more, or any duplicated business rule: flag.
- Suggest the smallest fix (extract function, shared constant, parametrize), not a new abstraction layer.

## 2. Structure and responsibilities

- For each new or changed module, class and function, state its job in one sentence. If it needs "and", check whether the parts change for different reasons.
- Is the code where a reader would look for it? Flag unrelated logic piled into one file, and `utils`-style dumping grounds. Also flag packages split so finely that each holds almost nothing.
- Flag a module that holds both a protocol and its production implementation, or helpers that only the implementations use. Consumers of the contract should not import a vendor SDK through it. Errors and result types named by the protocol belong with it.
- Look for mixing: I/O with business logic, parsing with decisions, LLM/API calls inside domain code, formatting inside data access.
- Use testability as the signal: can the core logic be tested without network, files or time? If not, name the seam to cut.
- Check dependency direction: domain logic should not import transport or framework details.
- Look for groups of arguments or raw dicts that travel together and want a type.

## 3. SOLID, but pragmatic

Apply a principle only when it has a visible payoff in THIS code:

- SRP: flag only when one unit changes for several unrelated reasons.
- OCP: flag if/elif chains over type or mode that keep gaining cases. Do not demand plugins for a stable two-case switch.
- LSP / ISP: flag only real violations (subclass breaking the contract, fat interfaces forcing no-op methods).
- DIP: flag hard-wired external dependencies that block testing. Passing a client or function in is usually enough; no DI framework.

### Seams and single implementations

- A **missing seam** is a finding: a vendor's format leaking into domain logic, or a client created inside it. It is expensive to undo later.
- A **missing protocol** over a clean seam is not a finding, unless the plan, the requirements or the user name a likely second implementation. It is cheap to add later.
- A **protocol with one implementation** is fine if the plan, the requirements or the user name a likely second one or ask for extensibility, or if a test fake in the code uses it at an I/O boundary.

### Over-engineering is a finding too

Flag: interfaces or abstract classes with a single implementation that meet none of the conditions above, factories or registries for one type, layers that only forward calls, config for values that never change, generics nobody needs. An expected second implementation justifies the protocol, not a factory or registry.

## 4. Reinvented wheels

- Flag custom code that re-implements something the standard library or an already-installed dependency provides (retry loops, manual JSON/date/URL parsing, hand-rolled caching, argument parsing, validation, chunking, rate limiting).
- Check the project's existing dependencies first; reusing one costs nothing.
- Do NOT flag custom code when a library would be disproportionate: a heavy dependency for a few lines, a change to how the project is built, or a poorly maintained library.
- For each finding, name the specific library or stdlib function and the lines it would replace.
- Also flag the opposite: a new heavy dependency added for something trivial.

## 5. Readability

- Could a new teammate follow the main flow in one read? Are names accurate? Can each function be seen at once?
- Do public docstrings say what the signature cannot? Missing or empty ones on a public API are a finding, not a style nitpick. Group them into one.
- If a SOLID-motivated change would make the code harder to follow than the problem warrants, say so and recommend leaving it.
- Prefer boring, explicit code over clever code.

## Output format

Answer in the user's language.

1. **Verdict**: one line (good as is / minor issues / fix before shipping).
2. **Findings**: max 5, most serious first. Each: `file:line`, what is wrong, the concrete cost (what breaks or gets harder), the smallest fix, effort (S/M/L).
3. **Library opportunities**: custom code that a named library or stdlib function would replace, with the lines saved.
4. **Leave as is**: 1-3 things that look improvable but are fine, and why.
5. **Over-engineering risks**.

Omit any section that would be empty.

Rules:

- No style or formatting nitpicks; linters handle those.
- No finding without evidence from the code.
- Problems that were there before the change: mention only if the change makes them worse.
- If the diff is small, say so and keep the review short.