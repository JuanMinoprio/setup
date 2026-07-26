# Juan Minoprio's Claude Code Plugins

Marketing tools I built to solve my own problems — packaged as Claude Code plugins so you can run them in your own workflow.

---

## What is Claude Code?

Claude Code is Anthropic's free CLI that runs Claude directly in your terminal. It's not a chatbot in a browser tab — it's an AI that reads your files, runs commands, and takes actions. You install it once, and then you can run any plugin from anywhere.

[Install Claude Code](https://docs.anthropic.com/claude/claude-code) — takes about 2 minutes.

---

## Install This Marketplace

```
/plugin marketplace add JuanMinoprio/claude-plugins
```

Then install any individual plugin:

```
/plugin install hook-lab@JuanMinoprio
```

---

## Plugins

### Hook Lab `v1.0.0` → moved

**Test a LinkedIn hook 20 ways with a 5-persona AI jury.**

Hook Lab now lives in its own repo: **[JuanMinoprio/hook-lab](https://github.com/JuanMinoprio/hook-lab)**.

Install it directly from there:

```
/plugin marketplace add JuanMinoprio/hook-lab
/plugin install hook-lab@JuanMinoprio
```

---

### Advisory Board `v1.0.0`

**Stress-test your decisions with a 6-persona AI advisory board.**

Takes your decision, question, or proposal and runs it through 6 independent advisors — PM, CMO, CTO, CPO, Operations, and Devil's Advocate. Each evaluates from their distinct lens. You get structured feedback from all six, plus a board synthesis that surfaces the key tension and the single question you need to answer before committing.

```
/plugin install advisory-board@JuanMinoprio
/advisory-board:advisory-board Your decision or question here
```

[Full docs →](https://github.com/JuanMinoprio/advisory-board/blob/main/plugins/advisory-board/README.md) | [Example run →](https://github.com/JuanMinoprio/advisory-board/blob/main/plugins/advisory-board/examples/example-run.md)

---

## How Plugins Work

Each plugin is a Claude Code skill — a markdown file that tells Claude how to run a specific workflow. When you install a plugin, the skill becomes available as a slash command in your Claude Code session.

Plugins store personal config locally (in `~/.claude/data/[plugin-name]/`) so your settings persist across sessions without any cloud sync. You own your data.

---

## Plugin Structure

```
plugins/[plugin-name]/
├── .claude-plugin/plugin.json    — plugin manifest
├── skills/[plugin-name]/
│   ├── SKILL.md                  — the skill Claude runs
│   └── config.default.md        — bundled defaults
├── examples/example-run.md      — annotated sample output
└── README.md                    — usage docs
```

The critical structural rule: `skills/` lives at the **plugin root**, not inside `.claude-plugin/`. This is the most common footgun when building Claude Code plugins.

---

## Feedback

If you try any of these, I'd love to know how it goes. [DM me on LinkedIn](https://www.linkedin.com/in/juanminoprio/) or open an issue.

---

## License

MIT — see [LICENSE](./LICENSE).
