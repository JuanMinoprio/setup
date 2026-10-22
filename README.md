# Juan Minoprio's Claude Code Plugins

Marketing tools I built to solve my own problems, packaged as Claude Code plugins so you can run them in your own workflow. Free, MIT-licensed, no signup.

This repo is a **catalog**. Each plugin lives in its own repo, and this marketplace pulls it from there, so you always get the current version.

---

## What is Claude Code?

Claude Code is Anthropic's CLI that runs Claude directly in your terminal. It's not a chatbot in a browser tab: it reads your files, runs commands, and takes actions. Install it once and every plugin below works from any project.

[Install Claude Code](https://docs.anthropic.com/claude/claude-code). It takes about 2 minutes.

---

## Install the whole catalog

```
/plugin marketplace add JuanMinoprio/claude-plugins
```

Then install any plugin:

```
/plugin install aeo-scorer@JuanMinoprio
/plugin install hook-lab@JuanMinoprio
/plugin install advisory-board@JuanMinoprio
```

Prefer just one tool? Each repo also works as its own marketplace. See its README.

---

## Plugins

| Plugin | Use it when | Run it as |
|--------|-------------|-----------|
| [AEO Scorer](https://github.com/JuanMinoprio/aeo-scorer) | You want AI engines (Google AIO, ChatGPT, Perplexity) to cite your content. Scores a draft on a 6-dimension, 100-point rubric and gives you the top 3 fixes. Also ships an offline CLI. | `/aeo-scorer:aeo-scorer` |
| [Hook Lab](https://github.com/JuanMinoprio/hook-lab) | You have a LinkedIn hook and want to know if it stops the scroll before you post. 20 variations, a 5-persona AI jury, a ranked top 10. | `/hook-lab:hook-lab Your hook` |
| [Advisory Board](https://github.com/JuanMinoprio/advisory-board) | You're about to commit to a decision and want it stress-tested from six angles first. | `/advisory-board:advisory-board Your decision` |

---

## How plugins work

Each plugin is a Claude Code skill: a markdown file that tells Claude how to run a specific workflow. Installing a plugin makes that skill available as a slash command.

Plugins keep personal config on your machine (in `~/.claude/data/<plugin-name>/`), so your settings persist across sessions with no cloud sync. You own your data.

## Privacy and secrets

None of these plugins needs an API key, token, or account. They run inside your own Claude Code session. `.gitignore` blocks `.env` files in case you fork one and add an integration that needs a key.

---

## Want this built for your team?

I'm Juan Minoprio. I build AI tools and workflows for marketing teams: systems like these, scoped to your stack, your data, and your compliance rules.

**[Start a conversation](https://juanminoprio.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-plugins#contact)** or email hello@juanminoprio.com.

---

## Feedback

If you try any of these, I'd love to know how it goes. [DM me on LinkedIn](https://www.linkedin.com/in/juanminoprio/) or open an issue on the plugin's repo.

## License

MIT. See [LICENSE](./LICENSE).
