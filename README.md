# balaji.dev

Personal link hub for [balaji.dev](https://balaji.dev), deployed as a pure static HTML/CSS site via GitHub Pages.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Structure

- `index.html` & `assets/style.css` — Single-page hub linking to `blogs.balaji.dev`, `social.balaji.dev`, GitHub, resume (`assets/resume.pdf`), and personal projects.
- `<slug>/index.html` — Static redirect pages for the 17 long-form blog posts moved to `https://blogs.balaji.dev/<slug>` (plus `/about/` and `/tags/blog/`).
- `.nojekyll` — Disables Jekyll processing on GitHub Pages.
- `.github/workflows/pages.yml` — Deploys directly to GitHub Pages on push to `master`.
