---
name: pluma-style
description: Style or theme a Pluma CMS website with CSS. Use when asked to change how a Pluma CMS site looks (colors, fonts, spacing, layout, header, hero, blog or docs pages, forms, dark mode, mobile), to write custom.css, to override or build a theme, or to fix a visual problem on a site that has site.json and public/assets/theme.
---

# Styling a Pluma CMS site

**A theme is CSS. It must not require changes to markup.** The engine writes fixed, standard HTML; you restyle it with the classes in
`spec/CLASS-SPEC.md` and the tokens in `spec/THEME-SPEC.md` (in the PlumaSpec repository, commonly `~/www/PlumaSpec`). Read the
class spec before inventing selectors: it lists every class the engine emits.

## Where styles go

```
public/assets/theme/
├── tokens.css    design values (custom properties on :root)
├── theme.css     base rules that use them
└── custom.css    the SITE's own overrides, listed last in site.json "styles"
```

- **Put the site's changes in `custom.css`**, including new token values (`:root { --color-primary: #c2410c; }`). That lets the base theme be
  replaced without losing them.
- **Do not edit `tokens.css` or `theme.css`** unless the user explicitly asks to change the base theme. (THM-9)
- A site's own extra files go in `site.json` `styles` *after* the base theme. A page can list its own stylesheet under `styles` (that page only).
- **Migrated sites** often have no `theme.css`; their look comes from the old stylesheets (for example `layout.css` plus the old `styles.css` and
  Bootstrap). Read `site.json` `styles` to see what is loaded and in what order, change the owner's files only where asked, and add everything
  new to `custom.css`. Match the existing indentation and formatting of any file you edit; never reformat it.
- Required tokens: `--color-primary --color-background --color-surface --color-text --color-muted --color-border --color-focus --font-body
  --font-heading --font-size --line-height --container-width --space --radius`. Prefer tokens over literal colors and fonts.

## Naming rules (CLS-1..6)

- Plain lower-case words, single hyphens: `collection-item`. **No BEM** (`--`, `__`). No framework dependency in the standard.
- A **variant is a second class**: `class="button primary"`; style it as `.button.primary`, never `.primary` alone.
- **State is an attribute**, not a class: `[aria-current="page"]`, `[aria-expanded="true"]`, `[hidden]`. The current nav link is `a[aria-current="page"]`.
- Prefer a native element and a descendant selector (`.article-body img`) over a new class.
- A page that must look different sets `bodyClass` in `site.json`; put its rules in `custom.css`. No other classes are added to `body`.

## What the engine emits (summary; the class spec is complete)

- `body`: `site` + `page` (+`home`) | `single-post` | `collection-index` (+`term-index`) | `not-found`, and `blog` or `docs` for collections.
  Collection listings and articles also carry `data-collection` and `data-layout`.
- Regions: `header.site-header` (+`fixed`) > `.container` > `a.site-brand`, `button.menu-button`, `nav#site-nav.site-nav`, `div.header-extra`;
  `main.site-main`; `footer.site-footer`. `html.has-menu` is set by `menu.js`; `#site-nav.open` shows the menu on narrow screens.
- Content: `.container`, `.section` (+`alternate`), `.page-hero` (own markup), `.banner` (engine; `h1`, `.subtitle`, `.lead`, `.meta`).
- Articles: `.article > .container > .article-header, .article-body, .terms p[data-taxonomy], .back`; byline `p.meta` with `time`, `span.author`,
  `span.updated`.
- Listings: `.collection > .collection-item (h2, p.subtitle, p.meta, p, p.more a)`, `nav.pagination ul li a` (`aria-current`, `span.gap`).
- Footer: `footer.site-footer > .container > .footer-row` (`columns-1` to `columns-6`), each holding `nav[aria-label] > p + ul` for a links block and `.widget` for the rest. A links block with `widget: true` is `nav.widget.links > h2 + ul`, so widget styles apply to it.
- Sidebars: `.with-sidebar` (+`trailing`), `aside.sidebar.widgets`, `.widget.recent|.html|.term-list[data-taxonomy]` (blog `recent` items end in `span.meta` with the date), `span.count`, `.after`.
- Docs: `.with-sidebar > .side > nav.sidebar` (`input.filter`, `a.collection-home`, `p` group headings, `ul`), `p.filter-none`, `.pager`,
  `.topics > .topic` (topics listing).
- Forms (`<pluma-form>`): `form.form`, `.field` (+`half`, `checkbox`, `actions`), `.hidden-label`, `.field-error`, `.form-status` (+`error`), `button.button`.
  A site on a CSS framework sets `class`, `inputClass`, `buttonClass` on the form in `site.json` rather than restyling.
- Content classes every theme must style, usable inside bodies: `button` (+`primary`), `card`, `notice` (+`warning`), `columns`, `center`.

To remove a generated element a site does not want, hide it in `custom.css` (`.collection-home { display: none; }`). Do not ask for markup changes.

## Rules to follow

- **Contrast meets WCAG AA; keyboard focus is visible; motion respects `prefers-reduced-motion`; pages reflow on small screens with no horizontal page
  scroll.** (THM-3..6)
- **One content width**: use `--container-width` for header, pages and footer so the layout does not change between pages (THM-12). Fixed headers
  must not cover content or in-page link targets: clear them (padding on `.site-main` or `scroll-padding-top`) (LAY-6).
- **Dark mode**: dark values go under `:root[data-theme="dark"]` and `@media (prefers-color-scheme: dark)`; `data-theme="light"` always gives the
  light values; both must pass contrast. A light-only site (a migration of a light-only design) must define no dark values, or native controls render
  dark on a white page. Toggle is `colorScheme.toggle` in `site.json`.
- **No inline styles, `<style>` or inline scripts** in content or fragments: the Content-Security-Policy blocks them. Move values into CSS classes.
  External https style sheets (web fonts, icon fonts) are allowed only when listed in `site.json` `styles`; the engine then widens the policy to
  exactly their origins (fonts too). Self-hosting under `public/assets/` avoids third-party requests.
- **Specificity**: framework resets and old site stylesheets can outrank a single class. Raise specificity with a parent
  (`.site-main .field input`) before using `!important`; leave a comment when you must.
- Keep it uniform: form controls, the docs filter and any new input should share the same border, radius, background and focus style.
- Do not use theme CSS to change structure the engine owns (order of elements). Use CSS (`order`, grid) only for presentation.

## Method

1. Read `site.json` (`styles`, `header`, `colorScheme`, collections) and open the real page. Never guess markup from the class spec: view the HTML the
   engine produced.
2. Change tokens first; then component rules; then page-specific rules via `bodyClass`.
3. Verify in a browser at about 320, 375, 768 and 1300 px wide, light and dark if offered, including: header and menu, a long listing, an article,
   a form, the 404 page. Clear the browser cache or use a fresh profile when CSS seems unchanged.
4. Check the browser console for Content-Security-Policy messages, and run `pluma validate`.
