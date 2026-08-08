---
name: ai-first-estimation
description: Estimate cost and hours for software projects where development is fully delegated to AI agents — model-agnostic, works with Claude, GPT, Gemini, Llama, Grok, DeepSeek, Mistral, Qwen, Nova, Phi, Command, Jamba, or any other coding/browser agent (Claude Code, GPT/Codex agents, Gemini CLI, browser agents, MCP). Use when the user asks to estimate, quote, or price a project, feature list, or spec. Counts only pure human time — task setup, credentials/access, product decisions, production smoke-tests, acceptance — never AI working time. Flags incompressible blocks: live payments, app store reviews, E2E stabilization, PM overhead.
---
# AI-First Project Estimation
Estimate software projects under the assumption that **development is fully delegated to AI agents** (Claude Code, browser agents like Claude in Chrome, MCP tools, skills). The human does not write code. Bill only pure human time.
## Why this skill exists
Left to its own devices, a model is an unreliable estimator: it pads for imaginary complexity, invents "best practice" tasks nobody asked for, or estimates as if a human were still typing every line of code. None of that reflects how AI-first delivery actually works. In agentic development, the model's own working time is not the constraint — it's fast and effectively free. The real, still-scarce resource is **pure human time**: the minutes a person spends setting up tasks, handing over credentials, making calls the agent can't make, verifying real-world outcomes, and accepting the result. This skill exists to force the estimate back onto that one number — clean human time — instead of letting the model guess at effort using pre-AI intuitions.
## Core principle
Human time is proportional not to the volume of code, but to the **number of touchpoints with the physical world**: credentials, live money, cameras, app store reviewers, third-party dashboards, irreversible actions, and product decisions.
## What counts as billable human time
Count ONLY these activities:
1. **Task setup** — writing specs, prompts, and acceptance criteria for the agent.
2. **Credentials and access** — logging into services, granting sessions to the agent, creating accounts. The agent operates dashboards itself once logged in; the human only authenticates.
3. **Product decisions** — anything the agent can propose but cannot decide: edge-case policies, access matrices, moderation thresholds, refund rules.
4. **Production smoke-tests** — actions requiring the real world: a live payment with real money, a live KYC pass with a real document, push notifications on physical devices, a real backup restore. Sandbox testing goes to the agent; production verification goes to the human.
5. **Acceptance** — reviewing agent output against mockups/specs, plus targeted security audit of code touching money or personal data.
6. **Supervision overhead** — periodic check-ins on long agentic sessions. The human is on-call, not free, while agents run. Spread this into per-block verification time.
## What is NOT billed
- AI working time (model inference, agent sessions, code generation)
- Anything the agent does autonomously in browsers/dashboards after login
- Sandbox test runs executed by the agent
- Contracts and provider registrations — these belong to the client
- AI tooling costs (tokens/subscriptions) — list as client OPEX, not development
## Incompressible blocks
These resist AI delegation and must never be estimated optimistically:
| Block | Why it doesn't compress |
|---|---|
| **Live payments** | Every money scenario (split, refund, dispute, payout, failed charge) needs human production verification. Cost of error is other people's money. |
| **App store reviews** | Apple/Google reviewers are humans; content apps with payments routinely take multiple review rounds. Cannot be delegated or parallelized. |
| **E2E stabilization** | Integration bugs between modules surface only on the full assembly. Agents fix fast, but humans find and reproduce. |
| **PM / client communication** | ~15% on top. Does not automate. |
## Estimation procedure
1. Break the spec into modules.
2. For each module, ask: *what here requires the physical world or a human decision?* Estimate only that.
3. Isolated CRUD modules with ready mockups → minimal verification (hours, not days).
4. Modules touching money, personal data, or app stores → keep conservative estimates.
5. Sum, add PM ~15%, present as a range.
6. Always present a **reduced variant**: which modules drop out if open business questions resolve a certain way, and the resulting lower range. Business answers can move the budget 1.5–2x.
7. State calendar time separately: the critical path is usually client-side contracts and store reviews, not development.
## Mandatory estimate conditions
State these in every estimate:
1. Mockups are complete and approved before start.
2. Product decisions are made before start.
3. Provider contracts/registrations are the client's task, run in parallel, and define the calendar critical path.
4. Requirement changes after a module is assembled = re-verification = additional billed hours. This is how AI-first projects silently regress to traditional budgets — flag it explicitly.
## Output format
Present as a table: **Module | Human hours | Human role** (what exactly the human does there — "acceptance against mockups", "prod smoke of money flows", "threshold calibration"). Follow with:
- Total range in hours and money (rate is configurable; set your own)
- Incompressible core called out separately
- Reduced variant with its trigger condition
- What's excluded (OPEX, legal, design, content)
- Estimate conditions
