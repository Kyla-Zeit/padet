# PADet — Professional Alliance for Development Ethiopia

A marketing and information website for PADet, the Professional Alliance for Development Ethiopia, built with Next.js, React, TypeScript, and Tailwind CSS, and deployed as a static site to GitHub Pages. The page covers PADet's work in areas including sexual and reproductive health and child safeguarding, and it lists Addis Ababa, Ethiopia, as its location.

## Visit the site

Live site: **https://kyla-zeit.github.io/padet/**

No account or sign-up is required.

## Honest scope

- This is a static information site. There is no donation processing, membership system, or database behind it.
- The phone number shown on the page, `+251 11 XXX XXXX`, is a placeholder that must be replaced with PADet's real number before this site is relied on publicly. The email address shown is `info@padet.org`.

## Run locally

Requirements: Node.js 20 or newer.

```bash
npm ci
npm run dev
```

Open http://localhost:3000. To produce the static export that GitHub Pages serves, run `npm run build`; the output is written to `out/`.

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which installs dependencies with npm, builds the static export, and deploys it to GitHub Pages. Pull requests run `.github/workflows/ci.yml`, which verifies the same build without deploying.

## Licence

No licence file is included, so no licence to reuse this code or content is granted. It is published as a portfolio project for review.
