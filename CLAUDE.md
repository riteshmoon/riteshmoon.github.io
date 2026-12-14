# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Static personal academic portfolio site for Ritesh Y. Moon (PhD researcher, University of Birmingham). Deployed on GitHub Pages at `https://riteshmoon.github.io`. Push to `origin/main` deploys live — no CI step, no build step.

## Deployment

```
git add <files>
git commit -m "..."
git push origin main
```

No build step. All CSS/JS is hand-written and used as-is.

## Site structure (multi-page, research-profile design)

Redesigned in December 2026 as a research-led academic profile (top navigation, hero with research statement, schematic data figures), replacing the August 2026 navy sidebar layout. The site's identity is **streamflow · reservoirs · river temperature**. Each page is a standalone HTML file sharing the same header, CTA band and footer markup.

| Page | Nav label | Purpose |
|---|---|---|
| `index.html` | Home | Hero (statement, portrait, links), Fig. 1 research schematic (catchment → reservoir → downstream river, with numbered theme markers), three research themes, approach, news, selected outputs |
| `research.html` | Research | Headline + intro; themes with anchors `#streamflow` (01), `#reservoirs` (02), `#river-temperature` (03), each with motivation, approach, a Focus/Interests row and a captioned CONCEPTUAL figure; Methods and expertise (`.capabilities`); Research outputs (public only); Collaboration band (custom `cta()` text). River temperature content is deliberately broad: do not add unpublished findings, methods, datasets or manuscript details |
| `publications.html` | Publications | Outputs grouped by year with type badges |
| `education.html` | Background | Education, experience, awards, training (two-column CV rows) |
| `teaching.html` | Teaching | Teaching support |
| `contact.html` | Contact | Contact cards (no CTA band on this page) |

There's no templating engine: the `<header class="site-header">`, `<section class="cta">` and `<footer class="site-footer">` blocks are duplicated across all six files; only `aria-current="page"` on the matching nav link differs. **When editing the header, CTA, footer, social links or CV link, update all six files.**

The home-page schematic is generated as inline SVG (styled by `.schematic .sc-*` rules). The small line charts are inline SVGs (schematic, illustrative data, captioned as such). They are styled by the `svg .ln/.air/.sim/.nat/.ax/.band/.thr/.rain/.lab` rules in `style.css`. If real figures from papers become available, replace a schematic with an `<img>` inside the same `<figure class="figure-card">`.

## File structure and what to touch

| Path | Purpose |
|---|---|
| `*.html` (six pages) | Page content — the only source of truth |
| `assets/css/style.css` | All styling (design tokens in `:root`, header, hero, figures, themes, publications, CV rows, responsive rules) |
| `assets/js/script.js` | Mobile nav toggle only |
| `assets/css/fontawesome-all.min.css` + `assets/webfonts/` | Font Awesome 5 icons |
| `images/portrait.jpg` | Head-and-shoulders crop shown in the home hero |
| `images/profile.jpg` | Original full photo, used for `og:image` |
| `images/logo.svg`, `images/logo.png` | Logo (water drop split by a hydrograph line: blue water below, orange heat above). The header mark and favicon are inline copies of it in each page |

Google Fonts (`Source Serif 4` headings, `Inter` body, `IBM Plex Mono` labels/eyebrows) are loaded from `fonts.googleapis.com` in each page's `<head>`.

The sibling folder `Z:\website\html5up-dimension\` holds the original unmodified HTML5 UP template for reference; never edit it.

## Design system (assets/css/style.css)

- Palette: `--river` deep river blue (primary), `--water` streamflow blue, `--thermal` burnt orange for river-temperature accents and active nav underline, `--ink` headings, `--paper` warm off-white background, `--mist` pale water wash.
- Theme colour coding: `.t-temp` (thermal orange), `.t-flow` (water blue), `.t-res` (river blue) set `--c` for cards and research sections.
- Layout: `.container` max 1120px. Header is sticky; below 820px the nav collapses behind `.nav-toggle`.
- Reusable components: `.eyebrow`, `.btn`/`.btn-primary`, `.figure-card`, `.theme`, `.approach`/`.step`, `.news`, `.pubs`/`.pub`/`.badge`, `.year-group`, `.theme-detail`/`.facts`, `.schematic`, `.toolkit`, `.cv-row`/`.entry`, `.contact-grid`/`.contact-card`.
- Only state facts that are in the CV; new news items go at the top of the home-page `.news` list.

## Rules for all edits

- Every `target="_blank"` link must include `rel="noopener noreferrer"`.
- Keep the header, CTA and footer identical across pages except for `aria-current="page"` on the current nav link.
- Keep `assets/css/style.css` as the single stylesheet — don't reintroduce per-page `<style>` blocks or resurrect the old template CSS.
- Update `og:url` / `canonical` meta tags to match the actual filename when adding a new page.
