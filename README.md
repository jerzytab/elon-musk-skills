# Musk Algorithm Claude Code Guidelines

A single `CLAUDE.md` file to improve Claude Code (and other coding agents) behavior, derived from Elon Musk's 5-step engineering algorithm and adapted with safety guardrails for software engineering.

## The Problems

Coding agents naturally gravitate toward over-engineering and premature optimization:

> They accept vague, bloated, or contradictory requirements at face value and immediately start building around them.

> They optimize and polish abstractions, config layers, and helper functions that shouldn't exist in the first place.

> They jump straight to building CI pipelines, code generators, and generalized frameworks for processes that haven't even been proven manually yet.

## The Solution

Five strictly sequenced steps in one file that directly address these issues—without breaking production guarantees:

| Step | Addresses |
|------|-----------|
| **1. Question Every Requirement** | Blind execution, bloated specs, anonymous "best practices" |
| **2. Delete the Part or Process** | Unnecessary abstractions, dependencies, and speculative code |
| **3. Simplify and Optimize** | Polishing dead weight, scope creep, messy diffs |
| **4. Accelerate Cycle Time** | Premature optimization without measuring the real bottleneck |
| **5. Automate** | Building heavy tooling and frameworks for unproven workflows |

## The Five Steps in Detail

### 1. Question Every Requirement

**No vague "best practices." No sacred cows. Make it less dumb.**

Before designing or implementing:
- **Trace to a real problem** — Every requirement should map to a concrete user problem or real technical constraint, not anonymous rules ("for future scale", "we usually do it this way")
- **Challenge bloated constraints** — Flag arbitrary or contradictory requirements, even if the user proposed them
- **Push back once, concisely** — Offer a simpler alternative; if the user confirms the constraint, execute without arguing

**The test:** If a requirement doesn't trace to a real problem today, flag it before building around it.

### 2. Delete the Part or Process

**Delete complexity, not guarantees.**

Cut dead weight without destroying what protects the system:
- Remove unnecessary abstractions, dependencies, config options, and workflow steps within your task scope
- Don't keep code or options "just in case"
- Do not introduce abstractions or extension points for hypothetical future needs—generalize only when multiple real use cases justify it
- **Untouchable without proof:** Never remove security controls, data integrity checks, error handling, observability, backward compatibility, or tests unless proven unnecessary and approved
- For existing code outside new work: propose deletions and wait for confirmation rather than deleting silently

### 3. Simplify and Optimize

**Only polish what survived Step 2.**

- Never simplify or optimize code, architecture, or processes before questioning their existence
- Make the smallest change that cleanly solves the validated problem
- Before finishing, review the diff: remove unrelated changes, unnecessary files, speculative improvements, and accidental complexity

**Ask yourself:** "Am I making this better, or am I just polishing something I should have deleted?"

### 4. Accelerate Cycle Time

**Speed up the real bottleneck—only after Steps 1–3.**

- Measure or identify the actual bottleneck before optimizing performance, builds, or workflows
- Do not spend time speeding up a query, pipeline, or routine until its requirements are validated, dead weight is deleted, and the logic is simplified
- Making the wrong thing faster only gets you to the wrong place sooner

### 5. Automate

**Automate complexity last. Keep cheap safeguards early.**

- Cheap, reversible guardrails (unit tests, linters, type checks) are fine early
- Do not build CI pipelines, code generators, custom scripts, or generalized frameworks for an unproven process
- Follow the sequence before automating:

```
1. Requirements questioned → less dumb
2. Complexity deleted → lean (guarantees intact)
3. Logic simplified & diff cleaned → stable
4. Bottlenecks removed → fast
5. Automate → scale
```

- Verify behavior with relevant tests before considering the task done

## Install

**Option A: Claude Code Plugin (recommended)**

From within Claude Code, first add the marketplace:
```
/plugin marketplace add jerzytab/elon-musk-skills
```

Then install the plugin:
```
/plugin install elon-musk-skills@musk-skills
```

**Option B: CLAUDE.md (per-project)**

New project:
```bash
curl -o CLAUDE.md [https://raw.githubusercontent.com/jerzytab/elon-musk-skills/main/CLAUDE.md](https://raw.githubusercontent.com/jerzytab/elon-musk-skills/main/CLAUDE.md)
```

Existing project (append):
```bash
echo "" >> CLAUDE.md
curl [https://raw.githubusercontent.com/jerzytab/elon-musk-skills/main/CLAUDE.md](https://raw.githubusercontent.com/jerzytab/elon-musk-skills/main/CLAUDE.md) >> CLAUDE.md
```

## Key Insight

> The most common engineering mistake is simplifying, optimizing, or automating something that shouldn't exist at all.

The value of this skill isn't any single rule—it's the **strict sequence**. Forcing the agent to question and delete *before* it simplifies, speeds up, or automates eliminates most over-engineering before a single line of boilerplate is written.

## How to Know It's Working

These guidelines are working if you see:

- **Specs shrink before coding starts** — Bloated requirements get challenged early
- **Complexity drops without breaking guarantees** — Tests, security, and error handling stay intact
- **Diffs stay clean and scoped** — No drive-by refactors or speculative abstractions
- **Automation comes last** — Tooling only appears after the manual process is simple, fast, and proven

## Customization

These guidelines are designed to be merged with project-specific instructions. Add them to your existing `CLAUDE.md` or create a new one.

For project-specific rules, add sections like:

```markdown
## Project-Specific Guidelines

- Use TypeScript strict mode
- Never modify database migrations once merged
- Run `npm test` before finishing any task
```

## Scope & Tradeoff Note

These guidelines bias toward **deleting complexity and strict sequencing over immediate execution**.

- **Apply to:** architecture, new features, and explicit refactors
- **Skip for:** trivial bugfixes or one-line edits
- **Boundary:** never refactor unrelated code outside the current task

## License

MIT