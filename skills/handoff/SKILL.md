---
name: handoff
description: "Compact the current conversation into a handoff document for another agent to pick up. Use when the user says 'handoff,' 'hand off,' 'pass the baton,' 'context for next session,' 'briefing doc,' 'prepare a handoff,' or is switching worktrees or agents and needs continuity."
argument-hint: "What will the next session be used for?"
---

# Handoff

Write a portable briefing doc so a fresh agent, with zero context from this conversation, can continue the work without re-exploring.

## Input

Next-session focus (optional): $ARGUMENTS

If $ARGUMENTS is empty, the handoff covers the full conversation. If provided, tailor the doc toward that focus.

## Step 1: Scan the conversation

Extract:

1. **Goal**: what the user was trying to accomplish (1-2 sentences).
2. **Decisions made**: direction-setting choices, with the reasoning, not just the conclusion.
3. **Work completed**: what was built, changed, fixed or shipped. File paths, commit hashes, URLs.
4. **Work in progress**: anything started but not finished, where it stopped, and the next concrete step.
5. **Blockers and open questions**: unresolved errors, unanswered questions, outside dependencies.
6. **Artifacts produced**: files, specs, plans, issues, commits, PRs. Collect paths or URLs; reference them, don't copy them.
7. **Skills used**: which skills ran and what they produced.
8. **Key files touched**: grouped by role (source, config, docs, data).

## Step 2: Create the file

Save to the OS temp directory (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows), not the current workspace. For example: `mktemp -t handoff-XXXXXX.md`.

## Step 3: Write the document

Use this template. **Omit any section that has no content.**

```markdown
# Handoff: [short title of the work]

**Created**: [date and time]
**Working directory**: [cwd or worktree]
**Git branch**: [branch]
**Last commit**: [short hash + message, or "no commits this session"]

## Goal
[1-2 sentences.]

## Current state
[COMPLETE | IN PROGRESS | BLOCKED | EXPLORATORY]

## What was done
- [Accomplishment, with file paths or commit hashes]

## What remains
- [ ] [Next task, specific enough to execute without clarification]

## Key decisions
| Decision | Reasoning | Alternatives considered |
|----------|-----------|-------------------------|

## Artifacts (reference only)
| Type | Path or URL | Description |
|------|-------------|-------------|

## Files touched
[created]  path/to/new-file
[modified] path/to/changed-file
[read]     path/to/reference-file

## Blockers and open questions
- [What needs to happen to unblock]

## Context for the next agent
[Non-obvious info a fresh agent would miss: setup, gotchas, failed approaches not to retry, preferences the user stated.]

## Suggested skills
- `/skill-name`: [why it helps with the remaining work]

## Next session focus
[Only if $ARGUMENTS was given: what to prioritize, what to load first, and an opening move.]
```

## Step 4: Tailor for the next session (if $ARGUMENTS was given)

1. Reorder "What remains" around that focus. Move unrelated items to a "Deferred" subsection.
2. Lead "Suggested skills" with skills that serve the focus.
3. Front-load "Context for the next agent" with what matters for the focus.
4. Add a concrete opening move: "Start by reading [file], then [action]."

## Step 5: Hand it over

If your agent can open a new session or task directly, start one whose prompt is `Read <handoff path> and continue from it.`, followed by the Goal and the first "What remains" item, so it still works if the temp file is gone.

Otherwise print:

```
Handoff saved: [path]

Resume in a new session:
  Read [path] and continue from it.
```

## Rules

1. **Never duplicate artifact content.** Reference specs, plans, issues, commits and diffs by path or URL. The handoff is a map, not a copy.
2. **Every "What remains" item must be executable.** "Continue the feature" is not acceptable. "Implement `parseConfig` in `src/lib/config.ts` per `docs/config-spec.md`" is.
3. **Include failed approaches** in "Context for the next agent."
4. **Redact secrets and personal data**: API keys, passwords, personal details.
5. **Keep it under 150 lines.** Prefer tables for structured data.
6. **Git context is mandatory** in a repo: branch, last commit, and clean or dirty status.
7. **Omit empty sections.** No placeholders, no "N/A" rows.

---

_Credit: adapted from [`handoff`](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff) by Matt Pocock, MIT license. I added the template, the tailoring step and the rules. See [NOTICE.md](../../NOTICE.md)._
