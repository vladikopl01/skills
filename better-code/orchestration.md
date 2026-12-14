# Parallel audits

Derive the phases from the project and the requested scope. The number of phases and the boundaries between them depend on what can be understood or changed independently.

## Divide the work

The lead maps the scope and identifies shared responsibilities. State each agent's ownership before starting. Use one subagent per independent phase when requested and available. Run independent phases in parallel and sequence work that depends on another phase's result.

Give each agent the relevant code, the audit questions, the behavior to preserve and the limits of its assignment. Ask for concrete evidence and the smallest safe change. An agent can return no findings.

## Produce one report

The lead checks the evidence against the code, including callers outside each assignment. Resolve disagreements, combine duplicate findings and rank the results by impact across the whole project. Stop here for an audit.

## Apply changes when requested

Give each file one writer. The lead handles shared edits and checks how the changes interact.

When separate branches are requested, use an isolated checkout per independent phase from the same starting revision. If isolation is unavailable, sequence conflicting edits and explain the limitation.

Review each change and its focused checks. When combining phases, verify the integrated result against the original requirements and run the project's relevant checks. Report what was applied, where it landed and anything still unverified.
