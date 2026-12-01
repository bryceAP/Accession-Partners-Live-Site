# Accession Partners — Live Website

This repo is the live public site for Accession Partners, served by GitHub Pages at **accession-partners.com** (see `CNAME`).

## How this site works
- Plain static site: everything lives in `index.html` (inline CSS/JS) plus image, favicon, and video assets in the repo root.
- No build step, no package manager, no framework. What's committed is what's served.
- GitHub Pages deploys from `main`. Changes are live ~1–2 minutes after a push.

## Editing workflow
- Commit and push directly to `main`. No branches or pull requests unless asked.
- Before pushing anything beyond a trivial text/typo fix, show the diff and get a go-ahead.
- Keep commit messages short and descriptive (e.g. "Update Who We Serve copy").
- Don't rename or delete existing asset files without checking `index.html` for references (filenames contain spaces and parentheses; reference them exactly).
- Don't touch `CNAME` unless explicitly asked; changing it breaks the custom domain.

## Content guidelines
- Copy should be factual and plain, not promotional, consistent with an RIA's public-facing materials.
- Any performance figures, AUM, or fund-specific claims must come from the user; don't invent or update numbers.

## Page sections (by id in index.html)
`hero`, `who-we-are`, `who-serve`, `our-scale`, `home-cta`, `how-it-works`, `construction`, `impact`
