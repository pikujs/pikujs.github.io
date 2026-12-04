# pikujs.com

Personal site of **Nirmaan J Sarkar** — Engineer · Adventurer · Hobbyist — and the
homepage of **Pikujs Solutions**, the one-person practice he builds under.

Plain static HTML, CSS and ~40 lines of JavaScript. No framework, no build step,
no client-side rendering: everything you read is in the markup, so search engines
and link previews get the real page.

Live at [pikujs.com](https://pikujs.com) on GitHub Pages.

## Structure

```
index.html          homepage — hero, what I do, work, history, about, off the clock, contact
resume/index.html   full CV            → /resume/
work/               one page per project, linked from the homepage cards
privacy/index.html  privacy policy     → /privacy/
terms/index.html    terms of use       → /terms/
404.html            404, served by GitHub Pages
css/site.css        one stylesheet for every page
js/palette.js       palette switching only
img/                hero, photos
robots.txt          sitemap pointer, blocks /mockups/ and /docs/
sitemap.xml         public URLs
```

## Project pages

A card either links to `work/<slug>.html` or, if there is nothing worth reading,
stays a `<div class="card">` with no `href`. **Never link a card to a repository
that does not contain the thing the card claims.**

To add one: copy `work/herdr-agent-gateway.html`, change the `<title>`,
`description`, `canonical`, `og:*` URLs, the `.label`, `<h1>`, `.lede`, the fact
table and the sections. The body uses the same `.doc` styles as `privacy/`, so
there is no new CSS to write. Then update `sitemap.xml` and push.

Each page opens with a fact table — repository, lifespan, status, what replaced
it — because a case study that has to be decoded is not a case study.

## Placeholders

Unfinished sections are marked `<!-- TODO(piku): … -->` in the HTML. They do not
render, and every one of them is a hook to expand later:

```sh
grep -rn 'TODO(piku)' work/ resume/
```

Delete the comment when the section is written.

## Palettes

Three, switchable from the control in the bottom-right corner or with keys `1`/`2`/`3`:

| palette | role |
|---|---|
| `paper` | warm off-white, the light default |
| `night` | dark default |
| `duotone` | high-contrast red, opt-in only |

First load follows the OS: `prefers-color-scheme: dark` → `night`, otherwise
`paper`. An explicit click is stored in `localStorage` and wins from then on.
The palette is applied by an inline snippet in `<head>` so there is no flash of
the wrong theme; `js/palette.js` only handles the buttons, keys and OS changes.

## Local preview

The site is origin-rooted (`/css/...` is avoided, but `privacy/` and `terms/` are
directories), so serve the repo root rather than opening the file directly:

```sh
python3 -m http.server 8088
# then open http://localhost:8088/
```

## Deploying

Push to `master`. GitHub Pages serves the repo root; `CNAME` points at
`pikujs.com`. There is nothing to build — what is committed is what is served.

`mockups/` and `docs/` are git-ignored working notes (design iterations, a
direction-research report) and never deploy.

## Adding a project

The work grid is hand-written HTML in `index.html`: copy an existing `<a class="card">`
block, set `data-cat` to `Software`, `Research` or `Creative`, and update the tags,
title, summary and `href`.

A card has exactly one job: get a reader to a page that is worth the click. If the
project has a story, that story is a `work/` page. If it does not, the card is a
`<div>` with no `href` and shows a year — it is a list entry, not a link.

## Credits

- Header photo and the guitar/trekking shots are his own.
- Typefaces: Instrument Serif and Inter Tight via Google Fonts.
- Layout and copy are original; nothing is left from the site's earlier
  Bootstrap/jQuery theme.
- `img/resume.pdf` is a 2019 student CV and is **not linked** from anywhere. The
  `/resume/` page replaced it. Delete the file once nothing points at it.

MIT licensed — see [LICENSE](LICENSE).
