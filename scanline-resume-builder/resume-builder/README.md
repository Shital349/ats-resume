# Scanline — Resume Builder & ATS Scanner

A single-page resume builder with a live preview, a heuristic ATS-readiness
scanner, and one-click export to PDF and Word (.docx). No backend, no build
step — it's one static `index.html`.

## Deploy to Netlify (2 minutes)

**Option A — drag and drop**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder into the browser window
3. Netlify gives you a live URL immediately (you can rename the site in
   Site settings → Change site name)

**Option B — Netlify CLI**
```bash
npm install -g netlify-cli
cd resume-builder
netlify deploy --prod
```

**Option C — connect a Git repo**
1. Push this folder to a GitHub repo
2. In Netlify: "Add new site" → "Import an existing project" → pick the repo
3. Build command: leave blank · Publish directory: `.`

## What's inside
- `index.html` — the entire app (HTML/CSS/JS, no build tools needed)
- `netlify.toml` — publish + security header config

## How the ATS scan works
It's a fully client-side heuristic engine (no API calls, no data leaves the
browser):
- **Keyword match** — extracts the most frequent meaningful words from a
  pasted job description and checks how many appear in the resume
- **Structure** — checks for a summary, experience, 5+ skills, complete
  contact info, and education
- **Impact** — measures how many bullet points start with a strong action
  verb and contain a number/metric
- **Formatting** — flags resume length and empty bullet sections; layout is
  guaranteed single-column and table-free, which is what real ATS parsers
  read most reliably

This is a rules-based scorer, not a call to a language model — so it works
identically once deployed on Netlify with zero configuration or API keys.
If you'd like it to give generative rewrite suggestions from an LLM later,
that would need a small serverless function (e.g. a Netlify Function) to
hold an API key server-side, since browser code can't safely hold one.

## Customizing
Colors, fonts, and layout live in the `<style>` block at the top of
`index.html`; app logic is in the `<script>` block at the bottom.
