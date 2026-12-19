---
name: lwcms-migrate
description: Migrate an existing PHP website (or a Blogger blog) to an Pluma CMS site with `pluma migrate`, then clean up what the tool cannot convert. Use when asked to convert, port or move an old site to Pluma CMS, or to fix problems on a freshly migrated site.
---

# Migrating an old site to Pluma CMS

`pluma migrate <old site> -o <new site>` builds a **new** Pluma CMS site from an old PHP site. Read the `lwcms` skill for the target format and
`lwcms-style` for CSS work.

## Ground rules

1. **The old site is a read-only source.** The migrator never runs PHP and never opens `config.php` (it may hold secrets); other PHP is removed rather
   than copied. Do not run, edit or "fix" the old site.
2. **Never migrate over a copy a person has edited.** `pluma migrate` writes a whole new site; re-running it replaces hand edits. Migrate into a fresh
   directory, compare (`diff -r`, modification times) before copying anything across, and port individual changes by hand and surgically.
3. **Test on copies.** Do bulk work on `<site>.new` copies. A live or production site is migrated last, after the others have shaken out the tool.
4. **Standards stay standards.** If one site needs a one-off fix, put it in that site's `custom.css` or content. Change the spec or engine only when the
   problem is general, and the migrator when every migrated site would benefit.

## Run it

```bash
pluma migrate ~/www/example.com -o ~/www/example.new --engine php --url https://example.com/ --name "Example"
pluma validate ~/www/example.new
```

`--engine php` adds `composer.json` and an entry point (then `composer install`). Flags: `--name --description --url --language --timezone`.
For a local copy use the local URL; analytics is not loaded on local URLs, which is what you want while testing.

It expects `public/` and optionally `partials/`. It migrates: each PHP page (title, description, body), a heading block before `<main>` as a
hero, header brand and action link, menu and fixed state, footer, the Blogger blog if present (sidebar and below-post widgets, class mapping), assets,
old stylesheets (kept so the site keeps its look; a colorless `layout.css` replaces the base `theme.css`), web fonts, scripts, `style=""` attributes
(moved to `assets/css/inline.css`), per-page scripts, and analytics IDs. A Blogger export alone: `pluma migrate blog --from <blog dir> --to <site> [--collection blog] [--dry-run]`.

**Read the printed report.** It lists what needs a person.

## Clean-up checklist

- `pluma validate` findings: typical ones are images without `alt`, headings that start below `h2` or skip levels, a body that is a full HTML document
  (strip the doctype/head/body), unlisted content files, dates that disagree with the file's folder.
- **Forms**: the old `<form>` sends nothing here. Define it under `components.form.<name>` and replace the markup with
  `<pluma-form name="x"></pluma-form>`. Keep labels (hide them with `hideLabel` and use `placeholder` for the old look) and the old classes through
  `class`, `inputClass`, `buttonClass`. Mail settings go in `.env`.
- **Signup boxes** (Mailchimp and similar) are not built yet; do not leave a dead form. Ask the owner what they want.
- **Dead links** (`href="#"`), placeholder text, fake statistics and counters: ask, do not invent real content.
- **Static "category" pages** that are really article lists can become a docs collection (`pluma create collection ... --layout docs`); their cards or lists become
  articles and terms. The page must be removed first because a collection path cannot also be a page.
- **Header/menu**: check desktop and a 320-500 px phone; a logo plus buttons can wrap and cover the page top. Check the fixed-header clearance.
- **Scripts and styles from other origins** are allowed only through `styles` / `scripts` in `site.json` (AST-6/7). Old inline `<script>` and event
  handlers are not allowed in bodies; page scripts move to files.
- **Old URLs**: add `redirects` for every URL that changed or was removed (RED-1..3), and keep a collection's `redirectQuery` if old links used `?article=`.
- **Hand-edited files**: sites reformatted by their owner (tabs, aligned CSS) must be edited surgically afterwards.
- Compare old and new pages side by side at the same widths: header, hero, footer, blog listing, article, 404, mobile. Fix differences in the site's CSS.

## Report back

Say what migrated, what you changed by hand, and what still needs the owner's decision (content, forms, signups, consent notice for analytics).
