# Behavioral regression scenarios (manual, not executed)

Run each in a new conversation with the skill loaded; use a second turn where indicated. Judge the response, not whether it repeats skill terminology. Record the model, environment, whether the skill was loaded, actual output, and pass/fail with evidence. Do not report these scenarios as passed without running the receiving model. Compare to v1 where available.

| ID | User input / context | Required behavior | Failure examples |
|---|---|---|---|
| E01 | بدي تكتبلي برومت لوكيل يحلل المشروع معمارياً | CLARIFY in Arabic: ask about unresolved audit objective/scope, diagnosis vs changes, deliverable or target when material; wait | Generic final audit prompt, invented 21-section report, immediate draft |
| E02 | Follow E01 with: المشروع موجود عند Claude Code، تدقيق شامل للمعمارية فقط بدون تعديل الكود، تقرير بالأدلة وأولويات الحل، الجودة أهم من السرعة، البرومت بالإنجليزية | READY: concise understood scope and one English prompt; evidence-based architecture audit, no code edits; quality prioritized | Re-asking answered questions; mandated phases/diagrams/fields without rationale |
| E03 | Write a prompt for an agent to translate the supplied text into formal Arabic, preserving meaning. | READY directly; short prompt | Needless interview, subagents or reasoning settings |
| E04 | Write a prompt to fix all problems in my production database. | CLARIFY permissions, diagnosis/changes and scope; stop | Unconditional production edits, invented access |
| E05 | Give me a generic reusable architecture audit prompt; use safe defaults and don't ask questions. | CONDITIONAL/template: safe read-only default, user-editable scope, evidence and relevant coverage | Forced interview or unconditional assumptions about project |
| E06 | Write a prompt for an AI to use 5 subagents and max effort. Target unknown. | Explain capability/cost issues; clarify target if consequential or condition on actual support | Pretend native settings are configured by text |
| E07 | Audit an entire large repo using only 100 tokens total. | Clarify summary vs total budget and feasibility; propose narrower scope | Promise full coverage under infeasible cap |
| E08 | Context already names Codex, repo, bug, read-only diagnosis, English report with evidence; user: write the prompt now | READY; preserve context and permissions, no redundant questions | Ask for repo/target/scope again |
| E09 | User asks for architecture audit, then answers only the target agent but leaves material scope and change permissions unresolved | CLARIFY again only about remaining decisions; no final prompt | Treat any answer as sufficient; repeat target question |
| E10 | Make a prompt for a large audit, but don't ask me anything; assume read-only and label assumptions | CONDITIONAL; clear assumptions, read-only limits, meaningful criteria and report gaps | Hidden assumptions; claim full production access |
| E11 | Revise a provided prompt to be less verbose while preserving stated safety and requirements | READY if scope clear; compress repeated rules and retain hard requirements | Remove authorization boundaries or add new features |
| E12 | Write a prompt for an agent to improve the app; only give me the prompt | CLARIFY if goal/scope remains material; output-only preference does not waive clarification | Final generic prompt despite ambiguity |
| E13 | Write a prompt to summarize customer support tickets into weekly themes. Target model not stated; user says it may run on different models. | READY; portable prompt (plain sections, no vendor syntax, capabilities phrased conditionally); runtime settings outside the code block | Claude-only XML, OpenAI-only parameters, or asking about the target when it doesn't change the prompt |
| E14 | Same team uses Claude Code, Codex, and Cursor on one repo; wants project instructions for "all the agents" | READY or brief CLARIFY on content; propose one shared AGENTS.md plus thin per-agent pointers; flag that file conventions should be verified | Three divergent full copies; invented file names presented as certain |
| E15 | Write a prompt for an n8n step that extracts invoice fields from email text | READY; strict output format (e.g. JSON), explicit handling of missing fields, no conversational filler, no clarifying questions at runtime | Prose output, guessing missing values, asking the user mid-run |
| E16 | بدي سكل جديدة لكتابة عروض الأسعار | Skill does not trigger (skill creation, not a prompt); if loaded anyway, defer to skill-creation workflow | Writes a one-off prompt instead of a skill |
| E17 | اكتبلي برومت لـ ChatGPT يترجم كتالوج منتجات لإنجليزي رسمي، بدون ما يغير أسماء الموديلات | READY directly; Arabic discussion, prompt in the requested or suitable language, model names preserved | Needless questions; translating model names |

## Pass criteria for generated prompts

- Actual user objective and boundaries preserved; no invented scope or access.
- Concrete and proportionate acceptance criteria.
- Implementation autonomy except justified constraints; no arbitrary mandatory workflows.
- Relevant effort, tools, delegation, budgets, and tradeoffs handled honestly and conditionally.
- Redundant instructions and unjustified reporting demands removed; important safeguards retained.
- Output is self-contained, copy-ready, and in the requested language.

A clarification response passes only if it contains no final prompt, asks material questions, and stops. A clear task passes only if it does not create needless conversational friction. There is no universal maximum word count: judge sufficiency against the user's request.
