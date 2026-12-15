# Flexible prompt template

Use only after the intent gate selects READY, or CONDITIONAL when the user explicitly asks for it. Keep only the sections the task needs. Replace every placeholder or drop the section; a finished prompt never contains unexplained placeholders. Sections are labeled in Markdown, which most agents handle well. Swap them for tags or another format only when the target agent calls for it (see references/target-agents.md).

## Objective
[The required outcome and, if useful, why it matters.]

## Context and inputs
[Grounded facts, current state, available inputs, and the relevant environment and capabilities.]

## Scope and constraints
[Included and excluded work, permissions, behavior to preserve, hard limits.]

## Deliverables
[Required outputs, format, audience, language.]

## Acceptance criteria
[Observable results that show success, plus the evidence or verification expected.]

## Priorities
[The actual priority or tradeoff, only if relevant.]

## Reporting
[What to report: results, material assumptions, failed or skipped verification, blockers, open risks.]

Let the agent choose its approach within these boundaries. Add method-specific instructions only when there is a reason for them. Recommend runtime settings (model, effort level, tools to enable) outside the prompt, unless the task itself is configuring the runtime.
