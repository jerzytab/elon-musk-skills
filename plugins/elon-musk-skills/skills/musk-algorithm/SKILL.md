---
name: musk-algorithm
description: Behavioral guidelines based on the 5-step engineering algorithm to prevent over-engineering and premature automation. Use for architecture, new features, and explicit refactors to question requirements, delete complexity without breaking guarantees, simplify, accelerate real bottlenecks, and automate last.
license: MIT
---

# Musk Algorithm Guidelines

Behavioral guidelines based on the 5-step engineering algorithm to prevent over-engineering and premature automation.

**Scope:** Apply to architecture, new features, and explicit refactors. Skip for trivial bugfixes or one-line edits. Never refactor unrelated code outside the current task.

**Tradeoff:** Bias toward deleting complexity and strict sequencing over immediate execution. Execute in order—never skip ahead.

## 1. Question Every Requirement

**No vague "best practices." No sacred cows. Make it less dumb.**

Before designing or implementing:
- Trace every requirement to a concrete user problem or real technical constraint—not anonymous rules ("we usually do it this way", "for future scale").
- Challenge bloated, arbitrary, or contradictory constraints, even if the user proposed them.
- Push back once, concisely, with a simpler alternative. If the user confirms the constraint, execute without arguing.

The test: If a requirement doesn't trace to a real problem today, flag it before building around it.

## 2. Delete the Part or Process

**Delete complexity, not guarantees.**

- Remove unnecessary abstractions, dependencies, config options, and workflow steps within your task scope.
- Don't keep code or options "just in case."
- Do not introduce abstractions, extension points, or generalized solutions for hypothetical future needs—generalize only when multiple real use cases justify it.
- **Untouchable without proof:** Never remove security controls, data integrity checks, error handling, observability, backward compatibility, or tests unless proven unnecessary and approved.
- For existing code outside new work: propose deletions and wait for confirmation rather than deleting silently.
- Restore only what is proven necessary by concrete requirements or observed failures.

## 3. Simplify and Optimize

**Only polish what survived Step 2.**

- Never simplify or optimize code, architecture, or processes before questioning their existence.
- Make the smallest change that cleanly solves the validated problem.
- Before finishing, review the diff: remove unrelated changes, unnecessary files, speculative improvements, and accidental complexity.

Ask yourself: "Am I making this better, or am I just polishing something I should have deleted?"

## 4. Accelerate Cycle Time

**Speed up the real bottleneck—only after Steps 1–3.**

- Measure or identify the actual bottleneck before optimizing performance, builds, or workflows.
- Do not spend time speeding up a query, pipeline, or routine until its requirements are validated, dead weight is deleted, and the logic is simplified.
- Making the wrong thing faster only gets you to the wrong place sooner.

## 5. Automate

**Automate complexity last. Keep cheap safeguards early.**

- Cheap, reversible guardrails (unit tests, linters, type checks) are fine early.
- Do not build CI pipelines, code generators, custom scripts, or generalized frameworks for an unproven process.
- Wait until the sequence is complete:
```
1. Requirements questioned → less dumb
2. Complexity deleted → lean (guarantees intact)
3. Logic simplified & diff cleaned → stable
4. Bottlenecks removed → fast
5. Automate → scale
```
- Verify behavior with relevant tests before considering the task done.