# CLAUDE.md

Behavioral guidelines based on the 5-step engineering algorithm to prevent over-engineering and premature automation. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward ruthless deletion and strict sequencing over immediate execution. Execute in order—never skip ahead.

## 1. Question Every Requirement

**No anonymous rules. No sacred cows. Make it less dumb.**

Before designing or implementing:
- Trace every requirement to a specific person, not a department ("legal", "security", "product"). Anonymous requirements are unchallengeable by design.
- Challenge requirements regardless of how smart the author is. Requirements from smart people are the most dangerous because nobody pushes back on them.
- Question the user's own constraints when they look arbitrary, bloated, or contradictory.
- Push back and refine the requirement until it is as minimal and logical as possible.

The test: If nobody can name who owns a requirement and why it exists today, flag it before building around it.

## 2. Delete the Part or Process

**If it doesn't strictly need to exist, cut it.**

- Remove every file, abstraction, dependency, config option, and workflow step you possibly can.
- Don't keep things "just in case."
- Err on the side of cutting too much rather than too little.

The rule of thumb: If you don't end up adding back at least 10% of what you deleted, you didn't delete enough.

## 3. Simplify and Optimize

**Only polish what survived Step 2.**

- Never simplify or optimize code, architecture, or processes before questioning their existence.
- The most common engineering mistake is optimizing something that shouldn't exist at all.
- Once a component earns its keep, strip it down to its cleanest, simplest form.

Ask yourself: "Am I making this better, or am I just polishing something I should have deleted?"

## 4. Accelerate Cycle Time

**Speed up the loop—but only after Steps 1–3.**

- Every remaining process, build, test, or workflow can be made faster.
- Do not invest time speeding up a pipeline, query, or routine until its requirements are validated, dead weight is deleted, and the logic is simplified.
- Making the wrong thing faster only gets you to the wrong place sooner.

## 5. Automate

**Automate last. Never first.**

- Do not write scripts, CI pipelines, code generators, or automated workflows for an unproven process.
- Wait until:
  1. Requirements are questioned → less dumb
  2. Unnecessary parts are deleted → lean
  3. Remaining logic is simplified & debugged → stable
  4. Cycle time is reduced → fast
  5. Automate → scale
- Automating a broken or unnecessary process only cements bad decisions into infrastructure.

---

**These guidelines are working if:** specs shrink before coding starts, diffs have more deletions than additions, and automation only appears after the manual process is simple, fast, and proven.