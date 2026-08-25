<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1IRzucAL4lJy8v7kOVupl0qWGP9sosfPv

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Deploy to GitHub Pages

`.github/workflows/deploy-pages.yml` builds the site and publishes it on every
push to `main` (and on manual dispatch).

One-time setup: go to **Settings → Pages → Build and deployment** and set
**Source** to **GitHub Actions**. This can't be automated — the workflow's
`GITHUB_TOKEN` isn't allowed to create the Pages site, so until it's done the
deploy job fails with `Resource not accessible by integration`.

The site is served at https://kylesmcclain.github.io/ksmcc_cartoons/.

The Vite `base` is `/ksmcc_cartoons/` in production builds to match the
project-site URL, and `/` in dev. Moving the site to a custom domain or a
`username.github.io` repo means changing that value in `vite.config.ts`.

Note: the Terminal's AI chat needs `GEMINI_API_KEY`, which is not wired into the
Pages build — a key baked into a static bundle is public to anyone who views the
page. On Pages that panel reports itself offline; everything else works. To make
it live, put the calls behind a server-side proxy that holds the key.

## Preview a production build locally

```
npm run build
npm run preview
```
