# 2026 Central New York Real Estate Conference — Landing Page

Static landing page for Kenwood's 2026 Central New York Real Estate Conference.

## Structure

- `index.html` — the full landing page (self-contained: inline CSS/JS, Google Fonts via CDN, no build step required).
- `vercel.json` — static hosting config (clean URLs).

## Deploying to Vercel

This is a zero-config static site.

1. In the [Vercel dashboard](https://vercel.com/new), import this GitHub repository.
2. Framework preset: **Other** (no build command, no output directory needed — `index.html` is served from the repo root).
3. Deploy.

Alternatively, from this directory with the [Vercel CLI](https://vercel.com/docs/cli) and an authenticated account:

```bash
npx vercel --prod
```
