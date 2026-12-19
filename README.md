# Pluma CMS Skills

Agent skills for working with [Pluma CMS](https://github.com/DevShedLabs/lwcms-spec): the flat-file website standard, its `lw` command line tool and its
engines. They are written for Claude Code and follow the `SKILL.md` format.

| Skill | Use it to |
| ----- | --------- |
| [`lwcms`](skills/lwcms/SKILL.md) | Create and edit pages, posts, collections, docs, terms, widgets, forms; validate, preview, build, deploy |
| [`lwcms-style`](skills/lwcms-style/SKILL.md) | Style and theme a site: tokens, `custom.css`, class names, dark mode, responsive, forms |
| [`lwcms-migrate`](skills/lwcms-migrate/SKILL.md) | Move an old PHP site to Pluma CMS and clean up what the migrator cannot do |

## Install

As a plugin, for one session:

```bash
claude --plugin-dir /path/to/LWCMS-Skills
```

Or link the skills so every project sees them:

```bash
mkdir -p ~/.claude/skills
for s in lwcms lwcms-style lwcms-migrate; do ln -s /path/to/LWCMS-Skills/skills/$s ~/.claude/skills/$s; done
```

## How these relate to the specification

The skills are **maps, not copies**. The authority is the specification repository (`spec/*.md` for rules, `schemas/*.json` for fields) and
`lw validate`, which names the rule that a site breaks. The skills keep only what an agent must not get wrong, the common recipes, and where to
read more. This follows Pluma CMS's own first rule: a fact is written in one place.

When the specification changes, check these files:

- a new or changed rule an agent could easily break: `lwcms` ("Rules that are easy to break")
- new commands or flags: `lwcms` ("Commands")
- new classes or theme rules: `lwcms-style`
- a change in what `lw migrate` does: `lwcms-migrate`

Keep each skill short. Link to a spec file instead of restating it.
