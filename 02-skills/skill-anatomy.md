# Skill anatomy

A skill is a **directory** the agent can discover and load dynamically. Think of it as an onboarding guide for a new hire: instructions, plus the scripts and references they'd need.

## Minimum viable skill

```
my-skill/
└── SKILL.md
```

That's it — one file with YAML frontmatter and a body.

## A fuller skill

```
pdf-processing/
├── SKILL.md          # frontmatter + instructions (the entry point)
├── forms.md          # reference, loaded only if the task needs it
├── reference.md      # more reference material
└── scripts/
    └── extract.py    # executable tool the agent can run
```

## Three content types, loaded at three times

| Type | What | When it loads |
|---|---|---|
| **Metadata** | `name` + `description` in frontmatter | At startup, into the system prompt (~a line or two) |
| **Instructions** | The `SKILL.md` body | When the task matches the description |
| **Bundled files** | Other `.md`, data, scripts | Only when the instructions reference them |

This staged loading is **progressive disclosure** ([details](progressive-disclosure.md)) and it's why you can install dozens of skills with almost no standing context cost.

## Where skills live (Claude Code)

| Scope | Path | Use for |
|---|---|---|
| Personal | `~/.claude/skills/` | Skills you want on every project |
| Project | `.claude/skills/` | Skills committed with a repo, shared with the team |
| Plugin | bundled in a plugin | Cross-repo distribution |
| Enterprise | managed location | Org-wide standards |

The folder name becomes the skill's identity. Drop a folder in, restart the session (or reload), and it's live — no API call, no registration.

## Scripts as tools *and* as docs

Bundled code can be **run** (the agent executes it and sees only the output — the script never enters context) or **read** as reference. Make it clear in your instructions which you intend. Running a deterministic script beats asking the model to regenerate equivalent logic every time.
