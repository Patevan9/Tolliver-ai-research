# Lippy Tech Labs websites — START HERE (hand-off)

Last updated: December 15, 2026. Read this first in any new conversation about
Patrick's websites. Then read `drafts/recipearl-website-plan.md` (full change log).

## About Patrick (how to work with him)

- Patrick is disabled, dyslexic, and has low vision. Keep replies **short and plain**.
  Use simple steps and screenshots. He is not a programmer.
- Company name: **Lippy Tech Labs** (renamed from Lippy Robotics Labs, Dec 7, 2026).
- Support email shown on the sites: lippytechlabs@gmail.com (public).

## Standing rules (always)

1. **Never publish without approval.** Make a draft branch, test it, send screenshots,
   then ask: "Should I publish the X to the live website?" Patrick replies "Publish the X".
2. **Preserve `app-ads.txt` exactly** (main site). SHA-256 starts with `4dfafd569020f4ba`.
   Check it before and after every publish.
3. **Keep costs at $0.** No purchases, paid services, or spending. Never make a private
   repo public. Stability first, cost control second, new features third.
4. **Do not touch the Android apps** and never trigger app builds. The Recipearl app repo
   (Patevan9/recipe-manager-android) is private and read-only for us. Never push to it.
5. Keep the domain **lippyroboticslabs.com**, the `/lippyrobotics.github.io/` path and the
   `com.lippyrobotics.*` app IDs unchanged.
6. No fake reviews or ratings. No permanent promises. AI pictures are labelled as AI.
7. Never ask Patrick to paste passwords or keys into the chat.
8. No extra branches, features or costs beyond what he asks for.

## Which website lives where

| Website | GitHub repo | Live address |
|---|---|---|
| Main site (homepage, Recipearl, ClearBG, CAPTRAZE, Hearthwell) | Patevan9/patevan9.github.io | lippyroboticslabs.com |
| Tolliver | Patevan9/lippyrobotics.github.io | lippyroboticslabs.com/lippyrobotics.github.io/ |
| Rollabop | Patevan9/rollabop-website (Eleventy) | lippyroboticslabs.com/rollabop-website/ |

All three are public repos, served by GitHub Pages from `main` (costs $0).

Main-site sections: `/recipearl/`, `/clearbg/`, `/glucose-privacy.html`, `/captraze/`,
`/hearthwell-kitchen/` (demo recipe site; noindex, not linked, not in sitemap on purpose).

## How to publish (the routine)

1. Branch from `main` in the right repo (e.g. `recipearl-on-play`).
2. Preview: `python3 -m http.server 8792` from the repo root.
3. Test with Playwright at widths 320, 360, 412, 820, 1280, 1440: no sideways scroll,
   no broken images, no 4xx errors.
4. Screenshots to Patrick, wait for "Publish the …".
5. `git merge --ff-only` the branch into `main`, push.
6. Check the live files until their SHA-256 matches (and app-ads.txt is unchanged).
7. Add one line to `drafts/recipearl-website-plan.md` and push this repo's branch.

## Current state (Dec 15, 2026)

- **Recipearl:** now on Google Play. Dec 16: Premium redesign published (main 5e59e59): Free vs Premium, gold crown, recipes-always-yours, FAQ; privacy/terms updated for 1.0.1. Keep /recipearl/privacy.html address (Play Data safety links to it).
  (play.google.com/store/apps/details?id=com.lippyrobotics.recipearl). Site shows
  "Now on Google Play" with a white Play badge. Main commit 3991c23.
- **Rollabop:** on Google Play.
- **CAPTRAZE:** game in development, early testing. Page has new key art and the official
  icon. Expected rating "Teen/Mature. Arcade blood can be switched off." No 18+ gate.
  Now indexable by Google and in the sitemap.
- **Sitemap:** lippyroboticslabs.com/sitemap.xml (24 pages incl. Tolliver and CAPTRAZE).
  Patrick submitted it in Google Search Console on Dec 10.
- **Google name:** site tells Google its name is "Lippy Tech Labs". Old name in Google
  results fades as Google refreshes.

## Waiting on Patrick / open ideas (do nothing unless he asks)

- Recipearl Stage 2 website redesign (branch `stage2-c3`) is **ON HOLD**. No redesigns.
- Optional tidy-up: Tolliver pages' own "canonical" tags and sitemap still use the old
  patevan9.github.io address (it redirects, so it works). Changing it means editing the
  Tolliver site, which needs his approval.
- The Gemini text copy of the CAPTRAZE page is out of date (still mentions 18+).
- His manual account steps from the rename (Gmail forwarding, Play Console / Stripe names).

## Line to paste into a new conversation

> Please read `lippy-labs-website/HANDOFF.md` and `lippy-labs-website/drafts/recipearl-website-plan.md`
> in my Tolliver-ai-research repo (Patevan9/Tolliver-ai-research, branch `ccr-357da6f5-haeb8w`), then help me with my websites. Same rules as before.

---
Copyright © 2026 Patrick Evan Lippy. All rights reserved.
