# Agent Prompt Architect

**v2.1.0** · [Abdulaziz Atia Alkhazendar](https://www.linkedin.com/in/abdulaziz-khazendar-526285375) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## بالعربية

تساعدك المهارة على كتابة برومبت جديد أو تحسين برومبت موجود. تحدّد الهدف والقيود والمخرجات المطلوبة، وتسألك عن التفاصيل المؤثرة عند الحاجة. تكتب البرومبت وتترك لك قرار تنفيذه.

### التثبيت في Codex

فك الضغط وانسخ مجلد `agent-prompt-architect` كاملًا إلى `~/.agents/skills/` للاستخدام الشخصي أو `.agents/skills/` داخل المشروع للاستخدام ضمنه. تأكد من وجود ملف `SKILL.md` مباشرة داخل مجلد المهارة، ثم افتح محادثة جديدة.

### جرّب هذا الطلب

> $agent-prompt-architect اكتبلي برومبت لوكيل يراجع صفحة التسجيل على الموبايل بدون تعديل الكود، ويرتّب المشاكل حسب أثرها على المستخدم ويذكر خطوات إعادة إنتاج كل مشكلة.

### إعادة الاستخدام

يمكنك مشاركة المهارة وتعديلها، بما في ذلك للأغراض التجارية. عند نشرها، انسب العمل لصاحبه وأرفق رابط الترخيص واذكر أي تعديلات. يمكنك استخدام الصيغة التالية للنسخة الأصلية.

> مهارة Agent Prompt Architect من إعداد [Abdulaziz Atia Alkhazendar](https://www.linkedin.com/in/abdulaziz-khazendar-526285375)، متاحة بموجب [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## English

Write or review prompts for AI agents. The skill clarifies goals, constraints and deliverables, then drafts a prompt you can give to the target agent.

### Install in Codex

Extract the archive. Copy the entire `agent-prompt-architect` folder into `~/.agents/skills/` for personal use or `.agents/skills/` inside the project for project-scoped use. Keep `SKILL.md`, `references/` and `assets/` together. Start a new chat.

### Try it

> $agent-prompt-architect Draft a prompt for an agent to review the mobile signup page without editing code. Ask for issues ranked by user impact and steps to reproduce each one.

### Reuse and attribution

You may share and adapt this material, including commercially. When sharing, credit the author, link to the license and indicate any changes. See [LICENSE](LICENSE). You can credit the original version as follows.

> Agent Prompt Architect by [Abdulaziz Atia Alkhazendar](https://www.linkedin.com/in/abdulaziz-khazendar-526285375), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

For current installation conventions, see [OpenAI's installation documentation](https://developers.openai.com/api/reference/cli). On supported ChatGPT accounts, upload the standalone ZIP at [chatgpt.com/skills](https://chatgpt.com/skills); for Claude Code, use `~/.claude/skills/` or project-local `.claude/skills/`.

## Before & after

The following is an illustrative walkthrough, not a measured benchmark.

**Before — a vague task prompt**

> Audit my software project's architecture and find problems.

The objective is broad, the agent's permissions are unclear, and the desired report is unspecified.

**Clarification — Agent Prompt Architect asks first**

> Is this a read-only investigation or may the agent make changes? Should it focus on a particular architectural concern? What evidence and deliverables do you need?

Suppose the user confirms a read-only audit of maintainability, reliability, and security, with quality prioritized over speed and an evidence-backed report.

**After — an outcome-oriented prompt**

```text
Audit the architecture of the supplied repository to identify the most
consequential maintainability, reliability, and security weaknesses.

Do not modify source code or production systems. Inspect relevant
implementation, configuration, and tests using authorized tools.

Deliver a prioritized report with the implemented architecture,
evidence-backed findings, affected files, impact, practical recommendations,
and ways to verify proposed improvements. Distinguish confirmed findings
from hypotheses and report any limitations in audit coverage.

The audit is complete when each significant finding has supporting evidence,
recommendations address demonstrated problems, and remaining uncertainties
are explicit. Prioritize correctness and depth over speed.
```

The skill clarifies intent before drafting, limits scope to authorized work, sets verifiable acceptance criteria, and leaves investigation methods to the receiving agent.

## Inspiration & references

Agent Prompt Architect is an independent, model-agnostic project inspired by an Arabic infographic summarizing modern agentic prompting practices and by related guidance in Anthropic's Claude documentation. The eight principles are an adapted synthesis, not an official Anthropic standard called "Claude Prompting 2.0". The intent gate, clarification workflow, target-agent adaptation, quality audit and evaluation scenarios are design additions in this project.

- [Anthropic — Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Anthropic — Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Anthropic — Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- [Agent Skills — Open specification](https://agentskills.io/specification)
- [OpenAI — Installation paths for agent skills](https://developers.openai.com/api/reference/cli)

The project is not affiliated with or endorsed by Anthropic, OpenAI, or any other AI provider.
