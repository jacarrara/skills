# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) and other AI agents when working with code in this repository.

---

## What this repo is

A collection of custom skills for Claude Code and compatible loaders (e.g. skill.sh by Vercel). There is no build step, no runtime code, and no test suite — the deliverable is well-structured Markdown.

## Layout

```
skills/
└── <skill-name>/
    ├── SKILL.md          # entry point, loaded by skill loaders
    └── references/       # optional deep-dive docs, linked from SKILL.md
```

The directory name under `skills/` is the filesystem identifier. The canonical skill name is declared in the YAML frontmatter of `SKILL.md` (the `name` field) and may differ slightly from the directory name.

## SKILL.md conventions

Every `SKILL.md` must start with a YAML frontmatter block:

```yaml
---
name: <skill-name>
description: <one-sentence trigger description — when should this skill activate>
---
```

After frontmatter, follow this section order:

1. **Title** — `# <Human-readable name>`
2. **Quick Start Workflow** — numbered steps linking to the sections or reference files below. This is what the user reads first.
3. **Topic sections** — focused, example-driven. Each section covers one coherent concern.
4. **Links to `references/`** — for anything too large to live in the main file.

## When to extract into references/

If a topic would be more than ~40–50 lines of content in SKILL.md, pull it into `references/<topic>.md` and link from the relevant section. Keep `SKILL.md` as the fast-path entry point.

## Updating the README

When a new skill is added or an existing one is renamed, update the **Available Skills** section in `README.md` to match. The directory name and the `name` frontmatter value should stay in sync — if they diverge, prefer fixing the directory name.

## Note on the existing skill

`skills/nestjs-openapi-docs/` — the directory is `nestjs-openapi-docs` but the frontmatter `name` is `nestjs-openapi`. The README currently lists it as `nestjs-openapi`. Keep these consistent when touching this skill.
