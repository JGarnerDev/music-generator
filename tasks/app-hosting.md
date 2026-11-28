---
type: doc
purpose: Notes for the P2 items, splitting the web app into its own deployable folder and hosting it on Cloudflare.
audience: [claude, human]
updated: 2026-11-28
---

# App split and hosting

Below the music work by decision (2026-08-14): the product is the music, and a better-hosted player does not make a loop sound less like the last loop.

React landed 2026-08-20: all four benches, `components/` `hooks/` `pages/` over `src/app/audio/`. What has to move is four entry points, four stylesheets and three folders.

## Split the web app into its own deployable folder

Composition happens through Claude in the repo; the app only needs to *play and export*. Carve `src/app` (+ its entry/HTML/build config) into a self-contained package so it deploys without the generation toolchain (`scripts/`, palette loader, `src/engine`'s authoring path) riding along. The dev-server APIs in `src/dev` are the seam to cut on: the deployed app has no session, voice, study or trash endpoint, and every write button already greys out on `useApi().canEdit`.

## Host on Cloudflare

Deploy the split app (Pages/Workers) so it's usable from a phone, not just `npm run app` on the desktop. In-app song-idea submission (P3) depends on it: a text prompt persisted somewhere free and low-friction (a Cloudflare KV/D1 binding, or an issue/gist write) for Claude to pick up later.
