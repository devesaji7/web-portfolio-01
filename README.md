# Atelier Engineering Portfolio

A heavyweight, editorial developer portfolio and case study platform. Next.js App Router, TypeScript strict, Tailwind CSS, lazy Three.js, static export.

![Desktop preview](docs/preview-desktop.jpg)

<img src="docs/preview-mobile.jpg" alt="Mobile preview" width="270">

**Config Studio:** `https://studio.your-handle.example` (replace with your configurator URL)

## Deploy

[![GitHub Pages](https://img.shields.io/badge/Use_template-GitHub_Pages-111113?style=for-the-badge&logo=github)](https://github.com/your-handle/atelier-portfolio/generate)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-handle/atelier-portfolio)
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://dash.cloudflare.com/?to=/:account/pages/new/provider/github)

| Host | Build command | Output | Variables |
| --- | --- | --- | --- |
| GitHub Pages | handled by `deploy.yml` | `out` | set Pages source to GitHub Actions |
| Cloudflare Pages | `npm run build` | `out` | `STATIC_EXPORT=true`, `NEXT_PUBLIC_SITE_URL`, `NODE_VERSION=22` |
| Vercel | `npm run build` | framework default | `STATIC_EXPORT=true`, `NEXT_PUBLIC_SITE_URL` |

> **One-time GitHub Pages setup:** in the repository, open **Settings → Pages** and set **Source** to **GitHub Actions** (the workflow token cannot create the Pages site for you). Until then, the `deploy.yml` workflow still builds and uploads the site artifact, but skips the deployment step with a warning. After enabling Pages once, re-run the workflow and every push to `main` deploys automatically.

## Make it yours

| File | Controls |
| --- | --- |
| `config/portfolio.config.ts` | identity, socials, toggles, experience, skills, projects, lab, contact |
| `config/theme.config.ts` | preset (`atelier`, `cobalt`, `graphite`), default mode, switching, corners |
| `config/seo.config.ts` | site URL, title template, X handle, llms.txt, Schema.org |

Empty social strings hide their icon. Empty `experience`, `education`, `endorsements` or `lab` arrays hide their sections.

### Write an article

Drop a Markdown file into `content/writing/`. No code changes.

```md
---
title: My article
date: "2026-01-20"
summary: One line.
category: Notes
tags: [one, two]
cover: https://example.com/photo.jpg
featured: false
---
```

### Add a case study

Add an entry to `projects`, then create `content/work/<slug>.md` with the same slug.

### Showcase extractor

Runs automatically at the start of every production build (from `next.config.ts`). Run it alone with `npx tsx scripts/sync-projects.ts`. It blocks private and loopback addresses, times out after 5 seconds, caches thumbnails in `public/cache/projects/` and falls back to local images.

### Replace the images

Put a portrait photographed on a solid green background at `assets-src/portrait.png`, then run `npx tsx scripts/build-assets.ts`. This regenerates the hero cutout, avatar, icons and social card. The included portrait and photographs are AI generated placeholders.

### Creator attribution

Edit the values in `scripts/encode-attribution.ts`, then run `npx tsx scripts/encode-attribution.ts`. The checksum stops accidental breakage and casual edits. It cannot stop someone who has the source code.

## Develop

```bash
npm ci
npm run dev
npm run build
STATIC_EXPORT=true npm run build
```

Sample people, companies, metrics and endorsements are fictional. Replace them before publishing.

## License

MIT
