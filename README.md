# ai-first-estimation
A model-agnostic estimation skill for software projects where development is fully delegated to AI agents. Packaged as a [`SKILL.md`](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) file — the format is Anthropic's, but the content works with any model that can read a system prompt / skill file: Claude, GPT, Gemini, Llama, Grok, DeepSeek, Mistral, Qwen, Nova, Phi, Command, Jamba, and others.
## Why
Left unguided, models are bad estimators — they pad for imaginary complexity, invent unnecessary tasks, and price work as if a human were still writing every line. In agentic development the model's own working time is essentially free; the only thing that's still scarce, and worth estimating, is **pure human time**: the minutes spent on setup, credentials, decisions, real-world verification, and acceptance.
## The idea
When AI agents (Claude Code, GPT/Codex agents, Gemini CLI, browser agents, MCP tools — any of them) do all the coding, traditional estimation breaks: you can't bill by lines of code or "developer days" anymore. This skill estimates the only thing that still costs money — **pure human time**:
- task setup
- credentials and access
- product decisions
- production smoke-tests
- acceptance
AI working hours are free. Human time is proportional to the number of **touchpoints with the physical world** — live money, cameras, app store reviewers, irreversible actions — not to the volume of code.
## What it produces
- A per-module table: hours + the human's exact role in each module
- Total range, with the incompressible core (payments, store reviews, E2E stabilization, PM) called out separately
- A reduced variant tied to open business questions
- Explicit estimate conditions that prevent AI-first projects from silently regressing to traditional budgets
## Install
Copy `SKILL.md` into your model/agent's skills or system-prompt directory:
- **Claude Code:** `~/.claude/skills/ai-first-estimation/SKILL.md`
- **Claude.ai:** upload via Settings → Capabilities → Skills
- **Other models/agents (GPT, Gemini, Llama, Grok, DeepSeek, Mistral, Qwen, etc.):** paste the body of `SKILL.md` into a system prompt, custom instructions, or equivalent — the format underneath is plain Markdown, no Claude-specific syntax.
Then ask it to estimate any spec, feature list, or project document.
## Configure
The skill deliberately ships without an hourly rate — set your own when invoking it, or hardcode it in your copy of `SKILL.md`.
## License
MIT
