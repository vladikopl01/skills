---
name: better-code
description: Audits a project for unnecessary code, complexity and wasted work. Prioritizes concrete findings by impact and coordinates parallel phases when requested.
---

# Better Code

**Before suggesting how to improve something, question whether we even need it in the first place.**

Prioritize simplicity, readability, maintainability and performance. Prefer explicit, readable code over clever solutions. Avoid premature optimization and unnecessary abstractions.

## Start with the project

Understand what the project does, how it is used and which behavior must stay the same. Read its own instructions, code and tests. Identify the languages, platforms, frameworks and dependencies each part actually uses.

Cover the requested scope. Ask only the questions that apply to each part. For a large audit or parallel work, follow [orchestration.md](orchestration.md).

## What could be simpler?

- What code could we delete entirely without changing observable behavior or the user experience?
- What are we hand-rolling that the language, standard library, platform or dependencies we already use could handle?
- Where are we fighting the framework instead of using its built-in features?
- Which components, abstractions and utilities are more complex than they need to be?
- Where do we have unnecessary state or memoization?
- Which expensive computations or repeated work could we avoid?
- Where could immediate feedback improve perceived performance?

Read [interfaces.md](interfaces.md) only for the parts of the project that render a graphical interface.

## Report by impact

Give concrete examples from the codebase under review. For each finding, cite the location, explain the cost or consequence and show the simplest safe change. Say how to check that the required behavior still holds.

Rank findings by their demonstrated impact. Group symptoms with the same cause. Distinguish measured results from conclusions drawn from reading the code. State any meaningful gaps in coverage.

An audit is read-only. Apply changes only when requested, then run the project's relevant checks and report what changed and what you verified.
