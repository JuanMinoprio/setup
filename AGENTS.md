# How I work with AI agents

These are the rules I give every agent I work with. Copy the ones you like into your own `AGENTS.md` (Codex, Cursor, Copilot, Gemini CLI) or `CLAUDE.md` (Claude Code).

## Rules

- Lead with the answer. Plain, compact English: one idea per sentence, active voice. No preamble or closing offer.
- Evidence before "done": run the check that proves it and show the output.
- Before a big build, get grilled first (`/grill`) so the agent and I agree on what we're making.
- Before a big decision, run it past the board (`/advisory-board`).
- If the same problem fails twice in a row, stop. Report what you tried, why each attempt failed, and your current hypothesis.
- Git: never force-push. Open pull requests as drafts.
- When a session gets long or I switch tools, write a handoff (`/handoff`) so the next agent starts warm.
- When you learn something durable (a correction, a fix that took more than one try), write it down where the next session will read it.

## Which model does which job

| Model | Company | How I use it |
|-------|---------|--------------|
| Claude Opus 5.5 | Anthropic | Daily driver: building, writing, research |
| Claude Fable 5.2 | Anthropic | Security and bug checks |
| Codex | OpenAI | Images and animation |
| Gemini | Google | An unbiased second opinion from another company's model |
