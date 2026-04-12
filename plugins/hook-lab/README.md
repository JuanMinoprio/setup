# Hook Lab

**Test a LinkedIn hook 20 ways with a 5-persona AI jury.**

Hook Lab takes your rough hook idea, generates 20 meaningfully different variations using 8 mutation strategies, then deploys 5 unbiased AI personas to score them independently. You get a ranked leaderboard by scroll-stop power, curiosity gap, specificity, emotional pull, and brand alignment — plus accumulated learning across runs.

---

## Install

Two commands in Claude Code. No Terminal required.

```
/plugin marketplace add EagleJD08/claude-plugins
/plugin install hook-lab@EagleJD08
```

Don't have Claude Code yet? It's a free CLI that runs Claude directly in your terminal. [Install it here](https://docs.anthropic.com/claude/claude-code) — takes 2 minutes, then you can run any plugin.

---

## Usage

```
/hook-lab:hook-lab Your hook text here
```

**First run** uses bundled generic defaults (LinkedIn, 5 standard personas) — no setup needed.

**To personalize** (recommended after your first run):

```
/hook-lab:hook-lab setup
```

This walks you through 5 questions and generates an AI jury tuned to YOUR specific audience. Personalized juries consistently outperform generic ones.

**To update** the plugin:

```
/plugin update hook-lab@EagleJD08
```

---

## What It Does

1. **Parses your hook** and detects the content pillar
2. **Generates 20 variations** using 8 mutation strategies:
   - Specificity swap (vague → concrete)
   - Format flip (statement ↔ question)
   - Data injection (add a surprising number)
   - Contrarian inversion (flip the claim)
   - Story-led rewrite (drop into a scene)
   - Emotional amplifier (raise urgency/awe)
   - Length compression (6-10 word punchy version)
   - Audience shift (narrow the "you")
3. **Launches a 5-persona jury** in parallel — each persona scores all hooks independently with randomized order to prevent bias
4. **Aggregates scores** across 5 dimensions, applies a polarization bonus for high-disagreement hooks, ranks the top 10
5. **Learns over time** — tracks which strategies win for your audience and weights future runs accordingly

---

## Persona Setup

The opt-in `/hook-lab:hook-lab setup` flow asks 5 questions:

1. Your name
2. Primary platform (LinkedIn / X / Instagram / TikTok / Substack / YouTube)
3. Content pillars (up to 3 with rough % weights)
4. Your voice in one sentence
5. Your target audience (2-3 sentences)

From your audience description, Claude synthesizes 5 custom personas — each with a name, role, mindset, platform behavior, and the key question they ask themselves when scrolling. Your config is saved to `~/.claude/data/hook-lab/config.md` and updated after every run.

---

## Output Format

```
HOOK LAB RESULTS — [pillar]
Tested: 20 variations + original | Jury: 5 personas | Platform: LinkedIn

WINNER (#12): "83% of marketers say they test hooks. Here's what the 17% who don't know that the 83% don't."
  Score: 8.4/10 | Strategy: Data Injection
  Scroll-Stop: 8.8 | Curiosity: 9.1 | Specificity: 8.2 | Emotion: 7.9 | Brand: 7.5
  Click: 5/5 | Share: 3/5 | Consensus: 4/5 in top 5
  Persona reactions:
    Maya: "Finally — a specific number AND a contrarian angle in one sentence."
    Raj: "I don't fully understand it yet, which means I have to click."
    ...

TOP 10 LEADERBOARD
| Rank | Hook | Score | Strategy | Click | Share |
...

MUTATION INSIGHTS
- Data Injection produced 4 of the top 10 — audience responds to specificity signals
...
```

---

## Files

```
plugins/hook-lab/
├── .claude-plugin/plugin.json     — plugin manifest
├── skills/hook-lab/
│   ├── SKILL.md                   — the skill (what Claude runs)
│   └── config.default.md         — bundled defaults for first run
├── examples/example-run.md       — annotated sample output
└── README.md                     — this file
```

**User config** (created on setup, stored locally):
```
~/.claude/data/hook-lab/config.md
```

---

## Common Footgun

`skills/` lives at the **plugin root** — not inside `.claude-plugin/`. The correct path is:

```
plugins/hook-lab/skills/hook-lab/SKILL.md   ✓
plugins/hook-lab/.claude-plugin/skills/...  ✗
```

This is the #1 structural mistake when building Claude Code plugins.

---

## Feedback

Built this to solve my own problem — I was spending too long guessing which hook would land. Now I run every hook through the jury before I post.

If you try it, I'd love to know what you think. [DM me on LinkedIn](https://www.linkedin.com/in/juanminoprio/).
