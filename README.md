# dogfood-qa

A [Claude Code](https://claude.com/claude-code) **skill** that systematically explores and QA-tests a web application to find bugs, UX issues, and accessibility problems — plus a real example report it produced.

## What's here

```
.claude/skills/dogfood/   # the skill (SKILL.md + references + templates)
dogfood-output/           # an example run: report + screenshots + repro video
```

## The skill

`dogfood` drives a real browser (via [`agent-browser`](https://www.npmjs.com/package/agent-browser)) through a web app, hunts for issues, and produces a structured report with **full reproduction evidence** for every finding — step-by-step screenshots, repro videos, and detailed repro steps — so results can be handed straight to the responsible team.

Triggers: "dogfood", "QA", "exploratory test", "find issues", "bug hunt", "test this app/site/platform".

Only the **target URL** is required; everything else has sensible defaults.

## Install

Copy the skill into any Claude Code project (or your user-level skills):

```bash
# per-project
cp -R .claude/skills/dogfood /path/to/your/project/.claude/skills/

# or user-wide
cp -R .claude/skills/dogfood ~/.claude/skills/
```

Then ask Claude to "dogfood http://localhost:3000".

## Example output

See [`dogfood-output/report.md`](dogfood-output/report.md) for a real report, with the screenshots and repro video that back each finding.
