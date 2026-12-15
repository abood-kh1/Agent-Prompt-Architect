# Agent Prompt Architect

**Turn vague requests into clear, actionable prompts for AI agents.**

![Version](https://img.shields.io/badge/version-2.1.0-blue) ![License](https://img.shields.io/badge/license-CC%20BY%204.0-green) ![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-purple)

[Download skill ZIP](downloads/agent-prompt-architect-v2.1.0.zip?raw=true) · [Read SKILL.md](agent-prompt-architect/SKILL.md) · [العربية](#العربية) · [License](LICENSE)

Agent Prompt Architect is an instruction-only, model-agnostic [Agent Skill](https://agentskills.io/) that writes, improves and reviews prompts for other AI agents. Instead of immediately generating a long generic prompt, it identifies the actual goal, resolves consequential ambiguities, and produces a concise task brief with verifiable outcomes.

It drafts prompts, not the downstream work. It does not include executable skill scripts, API keys, MCP servers or external service dependencies. Actual invocation and compliance depend on the host agent.

## How it works

```mermaid
flowchart TD
    A[User request] --> B[Understand intent and context]
    B --> C{Material decisions unresolved?}
    C -->|Yes| D[Ask focused questions]
    D --> E[Wait for user answers]
    E --> B
    C -->|No| F[Draft outcome-oriented prompt]
    C -->|Clarification explicitly waived| G[Conditional draft with assumptions]
    F --> H[Audit prompt quality]
    G --> H
    H --> I[Deliver prompt]
```

The intent gate has three modes: **CLARIFY** (ask and wait), **READY** (draft when sufficiently specified), and **CONDITIONAL** (draft with explicit assumptions when the user authorizes it).

## Eight design principles

| Principle | Purpose |
| --- | --- |
| Outcome-oriented prompting | Describe the desired result and boundaries, not unnecessary implementation steps. |
| Meaningful acceptance criteria | Make success observable and verifiable. |
| Proportionate effort | Match reasoning depth to complexity; keep supported runtime settings separate. |
| Flexible tools | Respect real capabilities and permissions without inventing tools. |
| Dynamic subagents | Allow delegation when supported and useful, not by default. |
| Realistic token budget | Remove redundant instructions without losing requirements. |
| Time and priorities | Balance quality, speed and cost according to the user's needs. |
| Instructions auditing | Check for contradictions, unnecessary constraints and stale guidance. |

## Quick start

[Download the standalone skill ZIP](downloads/agent-prompt-architect-v2.1.0.zip?raw=true). The archive contains the original `agent-prompt-architect/` directory. You can also clone or download this repository and use that directory directly.

| Host | Install | Invoke |
| --- | --- | --- |
| ChatGPT | On supported accounts, open [Skills](https://chatgpt.com/skills), choose **Add → Upload from your computer**, then upload the standalone ZIP. | Select `@agent-prompt-architect` if listed, or ask naturally. |
| Codex | Copy the skill directory to `.agents/skills/` in your project. For other scopes, consult the official guide. | `$agent-prompt-architect` |
| Claude Code | Copy the skill directory to `~/.claude/skills/` for personal use or `.claude/skills/` for a project. | `/agent-prompt-architect` |
| Other agents | If native Agent Skills are supported, install the directory according to the host's docs. Otherwise supply `SKILL.md` as reusable instructions and provide its referenced files when needed. | Host-dependent. |

Keep the folder name, `SKILL.md`, `assets/`, `references/` and license together. If the skill does not appear, check installation paths and reload the session. Standalone skill availability differs by platform and account; the skill does not grant tools or execution permissions.

Official setup guides: [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Codex](https://learn.chatgpt.com/docs/build-skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [Agent Skills specification](https://agentskills.io/specification).

## Example

**Request (ambiguous):**

> Write a prompt for an agent to audit my software project.

**Illustrative response:**

> What should the audit achieve, and is the agent allowed to change code or only investigate? What deliverable do you need?

The skill should wait for answers before producing a final prompt when those decisions materially affect the task.

**Request (clear):**

> Draft an English prompt for a coding agent to investigate slow website learning. It may run safe local diagnostics but must not modify code. Deliver evidence-backed bottlenecks, prioritized recommendations and verification methods.

The skill should draft directly, without repeating questions already answered or requiring unnecessary tools. These are expected behaviors, not measured model results.

## Repository layout

```text
.
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── agent-prompt-architect/
│   ├── SKILL.md
│   ├── LICENSE
│   ├── README.md
│   ├── assets/
│   │   └── prompt-template.md
│   └── references/
│       ├── behavioral-evals.md
│       ├── examples-and-audit.md
│       └── target-agents.md
└── downloads/
    └── agent-prompt-architect-v2.1.0.zip
```

## Evaluation and limitations

The [behavioral regression scenarios](agent-prompt-architect/references/behavioral-evals.md) are manual test specifications, not a completed benchmark. Use them to compare clarification, output quality and portability across hosts. The release packaging, YAML frontmatter and local Markdown links were checked; model compliance and installation on every host have not been verified. See [contribution guidelines](CONTRIBUTING.md) for reporting reproducible failures.

## العربية

**مهارة تساعدك على تحويل طلبك إلى برومبت واضح لوكيل ذكاء اصطناعي آخر.** تفهم الهدف والسياق والقيود أولًا، وتسألك عن القرارات المؤثرة إذا كانت غير واضحة، ثم تكتب برومبت يركز على النتائج ومعايير القبول، بدل فرض خطوات تنفيذية لا داعي لها.

### التثبيت

1. [حمّل حزمة المهارة ZIP](downloads/agent-prompt-architect-v2.1.0.zip?raw=true).
2. في ChatGPT، افتح [صفحة Skills](https://chatgpt.com/skills) وارفع الملف إن كان خيار الرفع متاحًا لحسابك. في Codex انسخ مجلد المهارة إلى `.agents/skills/` داخل مشروعك، وفي Claude Code إلى `.claude/skills/` داخل المشروع أو `~/.claude/skills/` للاستخدام الشخصي.
3. استدعِ المهارة حسب المنصة: `@agent-prompt-architect` أو `$agent-prompt-architect` أو `/agent-prompt-architect`.

جرّب: «بدي تكتبلي برومبت لوكيل يحلل المشروع معمارياً بدون تعديل الكود». إذا لم تكن قرارات التدقيق المهمة واضحة، يُتوقع أن تستوضح المهارة المطلوب قبل الصياغة.

## Author and license

Created by [Abdulaziz Atia Alkhazendar](https://www.linkedin.com/in/abdulaziz-khazendar-526285375).

© 2026 Abdulaziz Atia Alkhazendar. The skill and documentation are distributed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), as stated in the supplied license. Sharing and adaptation, including commercial reuse, are allowed subject to attribution, a license link, and indication of changes. See [LICENSE](LICENSE) and the [legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en).

Suggested attribution: **Agent Prompt Architect by Abdulaziz Atia Alkhazendar, licensed under CC BY 4.0.**

Independent community project; not an official product of any AI provider. If you find it useful, consider starring the repository or sharing a reproducible evaluation.
