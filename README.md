# Word Correction — WordRight

A single-page, self-contained English spelling/vocabulary game (Quiz, Spelling, Library, Progress tabs). No build step, no dependencies — it's one static `index.html` file using vanilla JS, CSS, and `localStorage` for saving profiles.

## Deploying on Vercel

This is a static site, so no framework preset or build command is needed:

1. Import this repo in Vercel.
2. Framework Preset: **Other**.
3. Build Command: leave empty.
4. Output Directory: leave empty (repo root).
5. Deploy.

Vercel serves `index.html` at the root URL automatically as long as it's named `index.html` and lives at the repo root (previous versions of this file were named with spaces/parentheses, which caused the deployed site to 404 at `/`).

## Local preview

Just open `index.html` in a browser, or serve the folder with any static file server:

```bash
npx serve .
```
