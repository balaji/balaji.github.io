# CLAUDE.md

This file provides guidance when working with code in this repository.

## About

Personal landing hub at [balaji.dev](https://balaji.dev) — pure static HTML/CSS deployed directly to GitHub Pages on push to `master` via `.github/workflows/pages.yml` (`.nojekyll` disables Jekyll).

Long-form blog posts now live in a separate repository for `blogs.balaji.dev`, and microblogs live on Mastodon at `social.balaji.dev`.

## Local Preview

```bash
python3 -m http.server 8000
```

## Architecture

- `index.html` — Single-page link hub (profile bio, links to Blog, Social, GitHub, Resume, Email, and Personal Projects section).
- `assets/style.css` — Shared stylesheet with light/dark theme tokens (`prefers-color-scheme` + `light-dark()`).
- `assets/resume.pdf` — Resume PDF linked from the hub.
- `404.html` — Static 404 page.
- `<slug>/index.html` — Static HTML redirects (`<meta http-equiv="refresh">` + `window.location.replace`) for the 17 blog posts moved to `https://blogs.balaji.dev/<slug>`, plus `about/index.html` and `tags/blog/index.html`.
- `kamal-70-films.html` — Standalone static page preserved at `/kamal-70-films.html`.
