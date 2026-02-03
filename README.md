# Skills

A collection of custom skills for use with [Claude Code](https://claude.com/claude-code) and compatible utilities such as [skill.sh](https://github.com/vercel/skill.sh).

Each skill is a self-contained knowledge package that extends Claude's capabilities in a specific domain. Skills are defined as structured Markdown files (`SKILL.md`) with optional reference documents, providing curated guidance, code patterns, and workflows that the model can pull from at runtime.

---

## Structure

```
skills/
└── <skill-name>/
    ├── SKILL.md          # Entry point — workflow, quick start, core usage
    └── references/       # (optional) Deep-dive reference documents
        ├── decorators.md
        └── ...
```

| File | Role |
|---|---|
| `SKILL.md` | Main skill definition. Contains the quick-start workflow and the most frequently needed patterns. |
| `references/*.md` | Supplementary material for topics too large or specialized for the main file. |

---

## Available Skills

### `nestjs-openapi`
OpenAPI (Swagger) documentation for NestJS applications. Covers full bootstrap configuration, endpoint and model decoration, CLI plugin setup, file uploads, authentication schemes, mapped types, polymorphic models, and multiple-spec serving.

---

## Adding a New Skill

1. Create a directory under `skills/` named after the skill.
2. Write a `SKILL.md` file following this layout:

   ```markdown
   # <skill-name>

   ## When to use
   Brief description of the trigger conditions — when should Claude activate this skill.

   ## Quick start
   Numbered, end-to-end workflow a developer can follow immediately.

   ## <Topic>
   Focused sections covering the most common patterns and gotchas.
   ```

3. If a topic is large, extract it into `references/` and link from `SKILL.md`.
4. Keep examples concrete and copy-paste ready.

---

## Compatibility

Skills in this repository are structured to work with:

- **Claude Code** — via the `/skill` command or automatic skill loading.
- **skill.sh** (by Vercel) — drop skills into the expected directory and reference them by name.
- Any tool that reads `SKILL.md` as a context document at inference time.
