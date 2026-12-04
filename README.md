# Juan's AI setup

The skills I use every day with AI agents. Free to copy, change and make your own.

I'm Juan Minoprio, a marketer who builds. Each skill is one markdown file your agent reads. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot and most other agents.

More about me and what I'm building: [juanminoprio.com](https://juanminoprio.com)

## The skills

| Skill | What it does | Use it when |
|-------|--------------|-------------|
| [`/grill`](skills/grill/SKILL.md) | The agent interviews you, one question at a time, until you both agree on the plan. | Before any build, so the agent makes what you actually want. |
| [`/handoff`](skills/handoff/SKILL.md) | Turns the conversation into a briefing doc another agent can pick up cold. | A session gets long, or you switch tools. |
| [`/advisory-board`](skills/advisory-board/README.md) | Six advisors (PM, CMO, CTO, CPO, Operations, Devil's Advocate) stress-test your decision. Then the board names the one question you must answer. | Before a decision that costs real time, money or reputation. |

Grill and Handoff are adapted from [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT). Go read his repo too.

## Install

### Claude Code

```
/plugin marketplace add JuanMinoprio/setup
/plugin install juan-setup@JuanMinoprio
```

Paste both lines into Claude Code. Updates arrive with `/plugin update`.

### Any other agent

```bash
npx skills@latest add JuanMinoprio/setup
```

This uses the open [`skills`](https://github.com/vercel-labs/skills) installer. It finds the agents on your computer and asks where to put the skills. Add `-g` to install for every project, or `-a <agent>` (for example `-a cursor`) to pick one agent.

### No terminal

Copy this into any AI chat:

```
Install Juan Minoprio's free AI setup from https://github.com/JuanMinoprio/setup.
It uses the open Agent Skills format: put each folder in skills/ where you load skills, and follow the rules in AGENTS.md.
Tell me what you installed, and ask before you change any of my settings.
```

Or download the repo as a zip, and copy the folders in `skills/` to wherever your agent loads skills.

## How I work

[AGENTS.md](AGENTS.md) holds the rules I give every agent, and which model I use for which job. Take what helps.

## Make them yours

Fork the repo, edit any `SKILL.md`, and install from your fork. A skill is just instructions, so change the wording until it sounds like you.

## License

[MIT](LICENSE). Grill and Handoff keep Matt Pocock's MIT notice in [NOTICE.md](NOTICE.md).

Questions or ideas? [Message me on LinkedIn](https://www.linkedin.com/in/juanminoprio/).
