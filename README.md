# Pluma CMS Skills

Agent skills for working with [Pluma CMS](https://github.com/PlumaCMS/spec): the flat-file website standard, its `pluma` command line tool and its
engines. They are written for Claude Code and follow the `SKILL.md` format.

| Skill                                            | Use it to                                                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| [`pluma`](skills/pluma/SKILL.md)                 | Create and edit pages, posts, collections, docs, terms, widgets, forms; validate, preview, build, deploy |
| [`pluma-style`](skills/pluma-style/SKILL.md)     | Style and theme a site: tokens, `custom.css`, class names, dark mode, responsive, forms                  |
| [`pluma-migrate`](skills/pluma-migrate/SKILL.md) | Move an old PHP site to Pluma CMS and clean up what the migrator cannot do                               |

## Install

As a plugin, for one session:

```bash
claude --plugin-dir /path/to/PlumaSkills
```

Or link the skills so every project sees them:

```bash
mkdir -p ~/.claude/skills
for s in pluma pluma-style pluma-migrate; do ln -s /path/to/PlumaSkills/skills/$s ~/.claude/skills/$s; done
```

## How these relate to the specification

The skills are **maps, not copies**. The authority is the specification repository (`spec/*.md` for rules, `schemas/*.json` for fields) and
`pluma validate`, which names the rule that a site breaks. The skills keep only what an agent must not get wrong, the common recipes, and where to
read more. This follows Pluma CMS's own first rule: a fact is written in one place.

When the specification changes, check these files:

- a new or changed rule an agent could easily break: `pluma` ("Rules that are easy to break")
- new commands or flags: `pluma` ("Commands")
- new classes or theme rules: `pluma-style`
- a change in what `pluma migrate` does: `pluma-migrate`

Keep each skill short. Link to a spec file instead of restating it.
