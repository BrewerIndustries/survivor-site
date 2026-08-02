# Survivor Contestants

A single, fully self-contained page about U.S. *Survivor* (seasons 1–49): all
CSS/JS/data are inlined, no external requests, no build step. It shows charts of
estimated education by season, the most common contestant occupations and
education tiers, repeat-player / reality-TV crossovers, and a searchable,
filterable **contestant explorer**.

## Hosting

Deployed via **GitHub Pages** at:

- **Prod:** https://survivor.dabrewer.dev/  ← `main` branch
- **Dev:**  https://survivor.dabrewer.dev/dev/  ← `dev` branch

`.github/workflows/pages.yml` (on the `dev` branch) checks out both branches and
publishes `main` → `/` and `dev` → `/dev/`, writing the `CNAME`. Pushing to `dev`
redeploys automatically; promote to prod via a PR into `main`, then re-run the
workflow (or push `dev`). DNS is a Cloudflare CNAME
`survivor.dabrewer.dev → brewerindustries.github.io` (DNS-only).

The card on the Jarvis dashboard is auto-populated from `.jarvis.json`.

## Update the page

Edit `index.html` and push to `dev` (the Action rebuilds the dev site). Once it
looks right, open a PR to `main` for prod.
