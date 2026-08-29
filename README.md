# jamie-portfolio

Personal site for Jamie Houston — AI &amp; software engineer.

Three projects, each written up as an honest engineering case study
(problem → constraints → architecture → decisions → what I'd change → role):

- **Forge** — a personal operating system with an AI mentor. Vanilla JS, Supabase
  (Postgres + Auth + Edge Functions), Claude API. Live at
  [forges.fit](https://forges.fit). ([source](https://github.com/jamiehouston8/forge-app))
- **Automated video pipeline** — topic string in, finished narrated video out, no
  manual editing. ~12 idempotent Node/Python stages + Remotion. Archived.
- **AI ecosystem — The Timebank** — in progress from Sept 2026.

## Build

Static HTML/CSS with two small inline scripts (a theme toggle). No framework, no
build step. Fonts from Google Fonts; everything else is in the repo.

```
# serve locally
python -m http.server 8000
```

Deployed on Netlify.
