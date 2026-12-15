# Target-agent notes

Starting points for adapting a portable prompt to a specific receiver. Products change fast: names, file conventions, and settings below reflect common practice at the time of writing and must be checked against the provider's current documentation before you rely on them for anything consequential. If the target is unknown, skip this file and keep the prompt portable.

## Portable baseline (works almost everywhere)

- Objective first, then context, scope, deliverables, acceptance criteria, reporting.
- Plain Markdown headings or clearly labeled sections; delimit pasted source material (quotes, fenced blocks, or tags) from instructions.
- Explain *why* a constraint exists when it isn't obvious; capable models generalize better from reasons than from bare rules.
- Describe capabilities conditionally when unsure ("If you can execute code, …; otherwise report what you could not verify").
- Ask for a short report of assumptions, skipped checks, and blockers.
- Avoid shouting (ALL CAPS, repeated "MUST"), which modern models tend to over-apply.

## Chat and API models

| Family | Notes worth checking |
|---|---|
| Claude (Anthropic) | Handles XML-style tags well for separating long inputs, examples, and instructions. Role and enduring behavior belong in the system prompt. Reasoning depth is set by runtime controls (effort / extended thinking), not by prompt text. Responds well to stated motivation and explicit output expectations. |
| GPT / reasoning models (OpenAI) | Distinguishes system/developer instructions from user messages in newer APIs. Reasoning models expose a reasoning-effort setting; avoid asking them to "think step by step" verbosely. Structured outputs / JSON schema are available for machine-consumed results. |
| Gemini (Google) | Uses system instructions for enduring behavior; thinking depth is a runtime setting on supporting models. Very long context is available on some models, but still put the key instruction near the request. |
| Open-weight / local models (Llama, Qwen, Mistral, DeepSeek, etc.) | Capability varies widely by size and fine-tune. Be more explicit, keep instructions shorter, and add one or two examples when format matters. Tool calling and long-context reliability may be weaker; verify before depending on them. |

## Coding agents and repository instruction files

Coding agents usually read a project instruction file automatically. Put durable project rules there (build/test commands, conventions, protected areas) and keep one-off task details in the task prompt.

| Agent | Common instruction file(s) |
|---|---|
| Claude Code | `CLAUDE.md` (also reads `AGENTS.md` in some setups — verify) |
| OpenAI Codex | `AGENTS.md` |
| Gemini CLI | `GEMINI.md` (configurable) |
| GitHub Copilot | `.github/copilot-instructions.md`; many setups also read `AGENTS.md` |
| Cursor | Rule files under `.cursor/rules/`; `AGENTS.md` often supported |
| Windsurf and others | Their own rules folder/file; `AGENTS.md` is an increasingly common shared convention |

For a repository used by several agents, a single `AGENTS.md` with thin per-agent files pointing to it avoids drift. Coding-agent prompts should state: what may be changed, how to verify (tests, build, lint commands if known), what must not be touched, and what to report.

## Automated workflows and pipelines

(n8n, Zapier, Make, custom API chains, batch jobs.) Nobody can answer clarifying questions mid-run, so:

- define the exact output format (often JSON with a schema) and what to emit when input is missing or invalid (an error field, not a guess);
- keep the prompt deterministic and free of conversational filler;
- state input variables explicitly and how to treat empty values;
- prefer the platform's structured-output feature over prose instructions about format when available.

## Multi-agent handoffs

Give the receiver only the context it needs, its responsibility boundary, the output contract the orchestrator will parse, and how to signal failure. Don't forward the whole conversation or secrets.
