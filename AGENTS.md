# Repository Guidelines

## Project Structure & Module Organization

This repository is a static personal website deployed from the repository root. Each top-level HTML file represents a page: `index.html` is the home page, while `about.html`, `experience.html`, `speaking.html`, `blogs.html`, `photography.html`, and `contact.html` provide supporting content. Shared presentation lives in `css/styles.css`, and shared browser behavior lives in `js/main.js`. Store photographs and profile images under `assets/images/` and icons under `assets/icons/`. Deployment metadata includes `CNAME`, `.nojekyll`, `robots.txt`, and `sitemap.xml`.

## Build, Test, and Development Commands

There is no package manager or compilation step. Run a local HTTP server from the repository root:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Do not rely on opening HTML files directly because browser security and path behavior can differ under `file://`. Use `git diff --check` before committing to catch whitespace errors, and inspect changes with `git diff`.

## Coding Style & Naming Conventions

Use two-space indentation in HTML, CSS, and JavaScript. Preserve semantic HTML, accessible labels, descriptive image `alt` text, and the existing section-comment style. Use lowercase kebab-case for new page and asset filenames (for example, `conference-talk.html`). CSS classes should also use kebab-case. Prefer existing CSS custom properties from `:root` over introducing repeated colors, spacing, or timing values. Keep JavaScript dependency-free, use `const`/`let`, and attach behavior after `DOMContentLoaded`. Avoid inline event handlers; update the Content Security Policy when adding a genuinely required external origin.

## Testing Guidelines

No automated test framework or coverage target is configured. Manually verify every changed page at desktop and mobile widths, including navigation, links, images, animations, keyboard focus, and the browser console. For site-wide edits, check all root HTML pages plus `404.html`. Confirm that new public pages and canonical URLs are reflected in `sitemap.xml` when appropriate.

## Commit & Pull Request Guidelines

Recent history uses short, imperative, lowercase summaries such as `harden security: ...` and `add hero image preload...`. Follow that pattern, keep each commit focused, and explain the user-visible outcome. Pull requests should include a concise summary, testing notes, linked issue when applicable, and before/after screenshots for visual changes. Call out changes to analytics, CSP, `CNAME`, SEO metadata, or deployment files explicitly.
