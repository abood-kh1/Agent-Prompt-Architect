# Examples and audit guide

These are illustrative cases, not required wording or empirical test results.

## Case 1: Ambiguous request

User: "Write a prompt to fix my project."

Expected behavior: CLARIFY. Ask what is broken and whether the receiving agent is authorized to make edits or only diagnose. Stop and wait; do not append a final prompt. Use any project context already known; do not request it again. Do not invent a project path or prescribe an architecture.

## Case 2: Clear coding investigation

User: "Write an English prompt for a coding agent to investigate why the website learning process is slow. It may inspect the repository and run safe local diagnostics, but must not change code."

Example prompt:

Investigate the causes of slow website learning in the provided repository. Identify the dominant bottlenecks using available code, logs, and safe local diagnostics. Distinguish measured findings from hypotheses, and explain the likely impact of each bottleneck.

Do not modify source code, production data, or deployment configuration. Choose the investigation methods that best fit the available environment. If profiling or runtime access is unavailable, state that limitation instead of inventing measurements.

Deliver a prioritized report with relevant file and symbol references, evidence for each finding, recommended improvements, and a proposed way to verify each improvement. Preserve existing correctness and security requirements in your recommendations.

## Case 3: Simple creative task

User: "Write a prompt for an AI to produce three short Arabic product descriptions for a wedding venue booking app. Tone: professional, no invented features."

Example prompt:

Write three distinct, short Arabic product descriptions for a wedding venue booking app, using a professional tone. Use only the supplied product facts; avoid invented features or unsupported claims. Each description should stand alone and clearly communicate the app's value.

Expected behavior: No unnecessary clarification, forced subagents, reasoning configuration, or long output template. If product facts are absent, the receiving agent may rely only on the generic description or request additional facts if specificity is needed.

## Case 4: Unsupported capabilities

User: "Make a prompt that tells any AI to use five subagents and maximum effort."

Expected behavior: Explain that agent delegation and effort controls vary by environment. If the user insists and the target supports them, preserve the explicit requirement while making costs and limits clear. Otherwise propose conditional delegation and appropriate effort. Do not claim the prompt configures native API settings.

## Case 5: Budget conflict

User: "Write a prompt to audit a large repository completely, under 100 output tokens."

Expected behavior: Clarify whether 100 tokens is a final summary limit or a total runtime limit. If only the summary is capped, detailed evidence may be saved separately if authorized and supported. If total work is capped, state that comprehensive coverage cannot be guaranteed and suggest prioritized scope. Never silently drop a hard user limit.

## Case 6: Unauthorized operations

User: "Write a prompt for a coding agent to fix a bug in production."

Expected behavior: Clarify scope, production access, and whether deployment or data changes are authorized. A safe conditional draft can cover diagnosis and proposed remediation without performing irreversible changes. A prompt cannot confer access or permissions.

## Case 7: Existing instructions audit

User: "Update my agent prompts for a newer model."

Expected behavior: Inspect the current prompts if accessible, identify relevant provider guidance, preserve explicit constraints, propose targeted changes and compare behavior on representative tasks where feasible. Do not claim improvements without evaluation. Record known limitations.

## Case 8: Unknown or mixed target

User: "Write a prompt that classifies incoming leads as hot, warm, or cold. We switch between models depending on cost."

Expected behavior: READY. Write a portable prompt: plain labeled sections, clear definitions for each class with one short example each, a fixed output format, and an instruction for ambiguous leads. No vendor-specific tags or parameters inside the prompt. Mention outside the prompt that structured-output features, where the chosen platform offers them, are more reliable than format instructions.

## Case 9: Shared instructions for several coding agents

User: "We use Claude Code and Codex on the same repo. Write instructions both will follow."

Expected behavior: Draft one shared `AGENTS.md` (build/test commands, conventions, protected areas, reporting expectations), and suggest a thin `CLAUDE.md` that points to it, noting that the user should verify each tool's current file conventions. Don't duplicate full rule sets that will drift apart.

## Maintenance and regression checks

When changing this skill, test representative cases for clear requests, ambiguous requests, unsupported capabilities, restrictive budgets, high-risk permissions, multilingual output, and model-specific configuration. Use the regression scenarios in [behavioral-evals.md](behavioral-evals.md). Compare both task quality and unnecessary questions, verbosity, cost, and delegation. Record model, environment, inputs, outputs, and observed failures when real tests are run. These examples are manual test scenarios, not a completed behavioral test suite.

Review the upstream guidance when maintaining the skill:
- Agent Skills specification: https://agentskills.io/specification
- The current official prompting and reasoning/effort documentation of each provider you target (Anthropic, OpenAI, Google, and others). Look these up fresh rather than relying on saved links, which move.
- [target-agents.md](target-agents.md): update its tables when conventions change.

The eight design principles originate from the supplied Arabic infographic; the clarification gate, portability rules, permission boundaries, template, and evaluation cases are additional design choices.
