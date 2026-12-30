# Fold website

The landing page for [Fold](https://github.com/raindotdev/Fold), a desktop Chromium extension for Parul University eLearning. Astro builds a static site, and Tailwind CSS handles the base styling and layout. There is no backend or client-side JavaScript.

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Run `npm run build` to generate `dist/`, then `npm run preview` to inspect the production output. The download button links to a pinned GitHub release. Update `releaseVersion` in `src/pages/index.astro` after a new Canary ZIP is published.

## Deploy to Vercel

After pushing the site to GitHub, import `raindotdev/fold-website` in Vercel. Leave the root directory at the repository root, use the **Astro** framework preset, and select Node.js 24. No environment variables are needed. Set `main` as the production branch; other branches can deploy as previews.

**Fold — Made by Shashi.** The logo and screenshot come from the [Fold extension repository](https://github.com/raindotdev/Fold) and retain its [attribution terms](public/LICENSE.txt).
