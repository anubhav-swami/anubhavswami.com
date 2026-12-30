# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`AGENTS.md` holds the contributor-facing conventions (indentation, filename casing, commit style, manual test checklist). Read it too — the notes below cover only the cross-file architecture and gotchas that aren't obvious from a single file.

## What this is

A hand-written static personal website (Anubhav Swami) served from the repo root. No build system, no framework, no dependencies. GitHub Pages deploys `main` directly; `CNAME` points the site at `anubhavswami.com` and `.nojekyll` disables Jekyll processing.

## Local development

```sh
python3 -m http.server 8000   # serve repo root, then open http://localhost:8000
```

Test over HTTP, not `file://` (relative paths and CSP behave differently). There are no tests, linters, or CI — verify changes by hand across every root HTML page plus `404.html` at desktop and mobile widths, checking the browser console.

The CSP includes `upgrade-insecure-requests`, so CSS/JS/images may fail to load over plain HTTP from anything other than `localhost` (e.g. a phone hitting your LAN IP). Use browser device emulation for mobile checks.

## Architecture

Each page is a standalone `.html` file at the repo root. There is **no templating or partial system**, so the `<head>`, `<header class="site-header">` nav, and `<footer>` markup are copy-pasted into every page. A change to nav links, CSP, meta tags, or favicon must be applied to all of: `index.html`, `about.html`, `experience.html`, `speaking.html`, `blogs.html`, `photography.html`, `contact.html`, `404.html`.

The copies are not byte-identical, so a blind find-and-replace will miss some:
- `blogs.html`, `contact.html`, `photography.html`, and `404.html` put several `<head>` tags on one line, and the first three also have the nav on one line with slightly different spacing. The other pages are mostly one tag per line.
- Each page hardcodes `class="active"` on its own nav link (in addition to the JS highlighting).
- `404.html` has a reduced footer with no link columns.

Shared styling lives in `css/styles.css` and shared behavior in `js/main.js`, both linked on every page. Page-specific styling is mostly inline `style=""` attributes, plus `<style>` blocks in `index.html` and `blogs.html` — check those before assuming a rule in `styles.css` controls what you see (inline styles also override its media queries).

- **`css/styles.css`** — dark theme driven entirely by `:root` custom properties (colors, the orange→pink brand gradient `--ga`/`--gb`, spacing, radii, easing). Reuse these tokens rather than hardcoding values. Responsive rules are split across two sets of media queries near the end of the file (1024/768/480px): the main RESPONSIVE section, and a second set for the LAYOUT HELPERS grids. The 768px breakpoint is also hardcoded in `js/main.js` for the mobile nav; keep them in sync.
- **`js/main.js`** — dependency-free, runs after `DOMContentLoaded`. Contains: mobile nav overlay (moves `.nav-links` into `<body>` below 768px), active-nav-link highlighting by filename, `IntersectionObserver` fade-ins for `.fade-in`, stat counters for `.stat-number[data-target]`, and sticky-header shadow on scroll. It also initializes Google Analytics (`gtag` config) at the top of the file — GA init is deliberately here, not inline in the HTML, to satisfy CSP.

## Conventions that span files

- **CSP**: a strict `Content-Security-Policy` `<meta>` is duplicated in every HTML file. Adding any external origin (script, font, image, connection) means editing the CSP in every page. Keep JS dependency-free and inline-handler-free so `script-src` stays `'self' https://www.googletagmanager.com`. `404.html` intentionally omits `https://www.google-analytics.com` from `img-src`.
- **Cache busting**: only the favicon link carries a `?v=N` query string (currently `favicon.svg?v=4`); bump `N` in every file when replacing it. `styles.css`, `main.js`, and images are unversioned, so returning visitors may briefly see stale copies after a deploy. Commit history tracks these bumps ("bump cache to v4").
- **Google Analytics** is a placeholder: the measurement ID is `G-XXXXXXXXXX` in both `js/main.js` and each page's `googletagmanager.com` script tag. Replace in all locations together when a real ID is available.
- **Favicon** (`assets/icons/favicon.svg`) is an inline SVG with the initials "AS" on the brand gradient. History shows the initials have flip-flopped — treat "AS" as the intended value unless told otherwise.
- **SEO**: new public pages must be added to `sitemap.xml` (and their `og:url` kept in sync; pages have no `rel="canonical"` tag). `robots.txt` allows everything.
