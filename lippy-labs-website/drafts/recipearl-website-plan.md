# Recipearl website plan (record)

Website and app roadmaps are independent. Stability first, cost control second, new features third. $0 additional spending.

## Stage status
- **Stage 0 (accuracy fixes): PUBLISHED Dec 4, 2026** (site commit cb83792; rollback = revert cb83792, previous main 3a3b4f7).
  Privacy box rewritten (no "anonymous", no "only/never"), "no tracking" removed, "Never lose a recipe" -> "Safety nets",
  import wording, "Helping keep your recipes safe" heading (menu: "Keeping recipes safe"), 0.7 and 0.8 included.
- **Privacy policy corrections:** full before/after prepared Dec 4 (draft branch privacy-corrections, 9 changes, one file); revision 2 prepared (support-email wording, own-systems sentence, Billing "not yet verified"); drafted (8 sentences: "anonymous", "never/only", phone-to-phone transfer,
  Google Play Billing diagnostics). Awaiting separate approval. PRIORITY, to keep website, policy and Play Data Safety consistent.
- **Stage 1: PUBLISHED Dec 4, 2026** (site commit d68737d; rollback = revert d68737d, previous cb83792): new headline, plum strip, icons, 3 feature cards, compact privacy box, SEO + og-recipearl.jpg, dark-mode link contrast fixed.
- **Privacy policy corrections rev 2: PUBLISHED Dec 5, 2026** after App Claude's no-conflict confirmation (covers 0.35.2-beta1). Site commit 5161532; rollback = revert 5161532 (previous d68737d).
- **Next policy update needed when 0.35.x reaches testers/public:** add Share Recipe / Copy Recipe Text (notes off by default, ratings never included) and receiving photos from the Share menu; separate review.
- **Stage 2 (C3): design APPROVED Dec 5 2026, built and saved, ON HOLD.** Branch `stage2-c3` in patevan9.github.io (commit f7cf8bd), not merged to main. **Publish only when the advertised 0.35 features (Share Recipe, ratings, Paste Recipe Text) reach testers**, then: fast-forward main, push, verify deploy + app-ads.txt hash. Rollback = revert that commit.
  - Beta links: Step 1 https://groups.google.com/g/recipearl , Step 2 https://play.google.com/apps/testing/com.lippyrobotics.recipearl
  - 398-recipe count approved for display; page says screens show a sample collection and Recipearl starts empty (don't imply recipes are included).
  - Food photos are AI demo images, labelled on the page and on Facebook images. Not tested recipes, not customer photos.
  - Dark mode added (live page had it). Wording kept present tense.
  - Verified Dec 5: 17/17 images load at 320-1440 px, light and dark; AI note not clipped; no sideways scroll; links OK.
  - Promo graphics saved in `recipearl-promo/` (8 Play screenshots, dark settings last; feature graphic 1024x500; Facebook 1080x1080, 1080x1350, cover 1640x624). Source screenshots are 727 px wide (not full-res originals).
- ~~Stage 1 REQUIRED accessibility fix (recorded Dec 4, 2026):** dark-mode red link in the Recipearl privacy box is 4.2:1; must reach at least 4.5:1 (proposed #f07a80 = 5.8:1).
- **Stage 1 (basic SEO):** approved to prepare only. Title: "Recipearl Recipe Manager for Android | Save Recipes".
  Share image 1200x630 approved. Separate preview, tests and publishing approval.
- **C3 (future official website):** foundation agreed; not started.

## Design consideration for Stage 1 / C3 (recorded Dec 4, 2026)
The new Stage 0 privacy box is much longer than the original. Explore a more compact, welcoming presentation
(for example a short reassuring summary with the details one tap away, or icon rows) WITHOUT removing
important disclosures or weakening transparency. Technical detail belongs in the full privacy policy.

## C3 decisions
- Headline "Your recipes. Your kitchen. Your way."; app colors; warm cookbook look; family recipe section.
- Membership section and its menu links fully hidden until the plan is approved. No Lifetime references.
- Original AI demo food photos + original recipes (with ChatGPT), loaded into the app; genuine light and dark screenshots.
  AI photos labelled; never presented as family or customer photos.
- Language infrastructure built in but hidden until the app supports another language.
- Claims rechecked against the version testers actually have before any publish. Present-tense wording only
  (no "never/forever"), because of future Ask AI, membership and possible optional ads.
- Accessibility (Atkinson Hyperlegible, large text and buttons, WCAG AA), phone performance and SEO are top priorities.

## Future features: separate privacy review required (recorded Dec 4, 2026)
Ask AI, Discover Recipes, Connected AI, Recipearl Picks, Community and any advertising (including optional rewarded ads)
each need their own privacy review, privacy policy update and Play Data Safety update BEFORE release.
Never describe them on the website or in the policy as available until they are released to users.

## Outstanding
- Play Console: confirm 0.31.1-beta1 review finished; Data Safety declares ML Kit (device/other IDs, diagnostics) and Billing diagnostics.
- Exact Google Play Billing Library diagnostics: STILL UNVERIFIED (outstanding investigation; disclosure kept in the policy as 'not yet verified').
- Dark-mode contrast: red privacy link in the Recipearl privacy box is 4.2:1 (fix proposed for Stage 1).
- Homepage ClearBG section says "No tracking" (not part of Stage 0; ClearBG is a separate app, review separately if wanted).
- TalkBack check on Patrick's phone.

## Rename to Lippy Tech Labs (published Dec 7, 2026)
- Website-wide: name "Lippy Tech Labs", support email lippytechlabs@gmail.com, new gear logo (assets/labs-logo.png, favicons). Commits 0fe5dda + 4e026c8 on main; rollback = revert both.
- Unchanged on purpose: domain lippyroboticslabs.com, Play package IDs com.lippyrobotics.*, app-ads.txt.
- Privacy policies (Recipearl, ClearBG) "Last updated" set to December 7, 2026.
- Stage 2 draft branch stage2-c3 also updated (commit 0b3d706); still on hold.
- Patrick's manual steps: Gmail forwarding old -> new, vacation responder moved to new Gmail, Play Console developer name/email, Stripe business name/support email, in-app emails (each app's own Claude, next update).
- Dec 9, 2026: rename finished on the other sites. Tolliver site (Patevan9/lippyrobotics.github.io, 6be4881: name, email, embedded logo, privacy date Dec 8). Rollabop site (Patevan9/rollabop-website, 9a779d2: name, supportEmail, privacy lastUpdated 2026-12-08). Homepage Tolliver link (06bf869). Tolliver "Get Help" form uses Formspree form mqevwnjl; destination email is set in Patrick's Formspree account (he changes it). Pre-existing small-phone sideways scroll on several Tolliver pages and CAPTRAZE (not caused by rename, left alone).
- ClearBG Installer 1.1.3 published Dec 7 (bd9ec51); 1.1.2 backup in scratchpad.

- Dec 9, 2026: Tolliver support form fix published (lippyrobotics.github.io main bd30dd1): auto-scroll to "Message sent", button shows "Message sent ✓", empty email error box hidden, high-contrast success box. Live file hash verified.
- Dec 9, 2026: CAPTRAZE page overhaul published (patevan9.github.io main 11fb1ff): early-testing status, Beacons/Energy Grid/Overdrive/Reactor, 6 modes (all planned; Map Hub long-term), Play Your Way features, roadmap at Early testing. Kept 18+ gate, Crater Junction, Map Hub, no pay-to-win. Removed weapons list and fighter roster. Homepage card updated. Live hashes verified; app-ads.txt unchanged.
- Dec 9, 2026: CAPTRAZE roadmap ticks made solid bright green (main c608465). Live verified.
- Dec 9, 2026: Hearthwell Kitchen demo recipe site DRAFT on patevan9.github.io branch hearthwell-kitchen (e4e14b4), path /hearthwell-kitchen/ (noindex, not linked, not in sitemap). Stand-in photos from Stage 2 until Patrick sends ChatGPT photos (1536x1024). Build/test scripts in drafts/hearthwell-kitchen/. Not published.
- Dec 9, 2026: Hearthwell Kitchen PUBLISHED (patevan9.github.io main 34ae2c5) at lippyroboticslabs.com/hearthwell-kitchen/. All 13 live files match; JSON-LD images live (200); Share uses canonical live URLs; noindex; not in nav or sitemap. Main, CAPTRAZE, Recipearl, ClearBG, Tolliver, Rollabop, app-ads.txt, robots, sitemap unchanged. Docs: drafts/hearthwell-kitchen/README.md.
- Dec 10, 2026: Home page Google site name published (main 799611c): WebSite JSON-LD name "Lippy Tech Labs" with alternateName old name; Organization alternateName "Lippy Robotics Labs". Patrick to Request indexing in Search Console.
- Dec 10, 2026: CAPTRAZE 18+ age gate REMOVED (main 40a380e). Not an adults-only game: expected rating Teen/Mature (IARC at release), arcade blood optional, Clean default, offline only, no chat. Wording "Expected rating: Teen/Mature. Arcade blood can be switched off." on CAPTRAZE hero, rule 04 "Clear about content", homepage card and Explore list. CAPTRAZE page still noindex (Patrick to decide).
- Dec 10, 2026: CAPTRAZE mobile polish published (main 328a2e3): dark scrim behind hero text on <=860px, section scroll-margin-top 84px. Live verified.

- Dec 10, 2026: CAPTRAZE key art and official icon PUBLISHED (patevan9.github.io main 791fbe3). Page hero is now the 1024x500 key art (title kept for screen readers), homepage card uses it, official icon is the favicon and homepage icons. Live hashes verified; app-ads.txt unchanged.
- Dec 10, 2026: Sitemap PUBLISHED (main e55de2f): added 11 Tolliver pages + CAPTRAZE; removed noindex from CAPTRAZE page (now indexable). Live verified. Tolliver repo canonicals/sitemap still use patevan9.github.io (301 to new domain) - optional future tidy-up.
- Dec 14, 2026: Recipearl NOW ON GOOGLE PLAY update PUBLISHED (main 3991c23): status text, white Play badge (recipearl/google-play-badge-white.png) on Recipearl page + homepage section, footer link, Explore list link. Live verified.

## Next website phase (agreed Dec 15, 2026) - planning, nothing built yet
- Order: (1) Patrick sends verified Free vs Premium feature list from Recipearl Claude; (2) refresh Stage 2 draft (branch stage2-c3) with Free vs Premium comparison, purple and gold Premium styling with a gold crown (matching the app's Premium look), real current screenshots, FAQ, "on Google Play" status; plus Privacy and Terms updates; (3) SEO (app + FAQ structured data, no ratings until real) and helpful tutorial pages, separate draft; (4) Supabase Community decision document only (no project, no code).
- Confirmed facts: Recipearl is public on Google Play. US Premium: $9.99 first year for eligible new subscribers, then $14.99 a year. No public lifetime membership. No ads in Free or Premium. Existing recipes stay accessible after Premium ends.
- Rules: only advertise features available now; keep the cozy look; Free must look generous; $0 running costs; nothing published until Patrick approves the draft.
- Dec 15, 2026: Stage 2 Premium draft BUILT, NOT PUBLISHED (patevan9.github.io branch stage2-c3, commit b02dcb5; main merged in so publish is a fast-forward). Free vs Premium cards (palette #4A1466 #7E2D8A #D9B26F #EFE3CF #2F1E2F, gold crown, "Billed annually", Unlimited highlight boxes), "Your recipes are always yours", comparison table, 10-question FAQ, Google Play badges, new 1.0.1 screenshots (outdated Add screen removed), Deleted Recipes / More > Membership wording. Privacy + Terms updated for 1.0.1 (Premium section, sharing into Recipearl, recipe sharing, card details). Sitemap dates 2026-12-15. Tests: 320-1440 px, light/dark, 0 problems; app-ads.txt unchanged. Screenshots: drafts/recipearl-premium-screens/. Awaiting "Publish the Recipearl Premium page".
- Dec 15, 2026: Patrick APPROVED the visual design of the Premium draft (stage2-c3 b02dcb5). Keep it as the foundation for future Premium features (add a card line + table row; no redesign). No further visual changes. Waiting on Recipearl Claude for 3 privacy checks (backup contents; shared text with a link visiting the site; keep exact ML Kit wording, no "anonymous"), then correct wording, show Patrick the final text changes, and wait for "Publish".
- Dec 15, 2026: Privacy corrections made after Recipearl Claude verified 1.0.1 (stage2-c3, see drafts/recipearl-privacy-before-after.md): full backup contents, shared link vs text-with-link, ML Kit categories incl. identifier (not anonymous) + Google disclosure link, removed 'no tracking' on Support. Open: confirm which ML Kit text-recognition library 1.0.1 uses. Then Patrick reviews wording; publish only on 'Publish'.
- Dec 16, 2026: Recipearl Claude approved privacy wording vs 1.0.1; added cookie sentence; ML Kit wording trimmed to categories confirmed from Google's page (developers.google.com blocked in this environment, not read directly; library variant still unconfirmed). Draft commit 5e59e59. Patrick's follow-ups: Play Console Data safety must say ML Kit data includes an identifier; app About > Privacy still says 'anonymous' (needs app update by Recipearl Claude).
- Dec 16, 2026: Checked app repo (read-only): every 1.0.1 branch uses com.google.mlkit:text-recognition:16.0.1 (BUNDLED Latin model, not Play services; a unit test blocks the Play-services variant) and com.android.billingclient:billing:9.1.0. App AboutScreen.kt line 116 still says 'anonymous usage and performance information' - fix belongs to Recipearl Claude. Data safety categories still to confirm against Google's pages.
- Dec 16, 2026: Recipearl Premium page PUBLISHED (patevan9.github.io main 5e59e59, fast-forward from stage2-c3; rollback = reset main to 3991c23 or revert). 30 live files match by SHA-256; live pages tested 320-1440 light/dark, 0 problems; app-ads.txt unchanged (4dfafd569020f4ba). Play Data safety links to /recipearl/privacy.html: keep that address. App 1.0.2 (code 200301, internal testing) fixes in-app 'anonymous' wording. Billing 'Purchase history' Data safety still being checked by Patrick/Recipearl Claude. lippyroboticslabs.com added to this environment's allowed hosts for live checks.
- Dec 16, 2026: Play Data safety FINAL (Patrick): Device or other IDs + Diagnostics; collected, not shared, required, Analytics; encrypted in transit. Billing: no Purchase history/financial info declared (Play Billing payment data exempt; purchase status kept on phone). Live privacy policy consistent; its 'Billing diagnostics not yet verified' sentence kept (cautious, not contradictory).
- Dec 16, 2026: SEO step 1 DRAFT (patevan9.github.io branch recipearl-seo, 70692ce, not published): MobileApplication + FAQPage JSON-LD (no ratings; FAQ text generated from page), new meta/og description (free, meal planning), 'Recipearl Recipe Manager for Android' moved inside the h1 (pixel-identical at 320/412/1280 light+dark). Tests 0 problems; app-ads unchanged. Next: tutorial pages (2 pilot).
- Dec 17, 2026: SEO step 1 PUBLISHED (main 70692ce, ff from recipearl-seo; rollback = revert 70692ce). Live hash matches, live JSON-LD parses (MobileApplication, FAQPage), live tests 0 problems, app-ads unchanged. Patrick: Search Console > Request indexing for /recipearl/.

- Dec 17, 2026: Tutorial pages drafted on patevan9.github.io branch `recipearl-guides` (not live). /recipearl/guides/save-recipes-from-websites.html and /recipearl/guides/family-recipe-cards.html, with Patrick's in-app videos 01 and 02, step pictures cut from those videos, HowTo + Breadcrumb JSON-LD, both sitemaps, and links from the Recipearl footer and Support page. All checks pass (6 widths, light/dark). Family-cards step 1 has no picture (video shows the old menu bar). Waiting for "Publish the Recipearl tutorial pages".
- Dec 17, 2026: Tutorial pages PUBLISHED (main aebff15). Patrick confirmed the video music was made by Claude. Live hashes match, live checks pass, app-ads.txt unchanged (4dfafd569020f4ba). Later: add an "Add a Recipe" screenshot to family-cards step 1.
- Dec 23, 2026: Tolliver phone menu fix PUBLISHED (lippyrobotics.github.io main 0f43d6c): menu wraps under logo on About/FAQ/Support/Privacy/Licensing at <=700px; home face label wraps <=400px. Live verified, no sideways scroll at 320/360/412.
- Dec 25, 2026: Privacy page PUBLISHED (main 0b69ea9): new "Ratings and reviews" (In-App Review; reminder dates stay on the phone) and "Sending us feedback" sections; Last updated December 25, 2026. Verified live.
- Dec 26, 2026: Combined-release draft branch `recipearl-release` started (patevan9.github.io). Holds the new FAQ "How well does Recipearl read recipes from photos?" (Patrick wording, page + hidden Google FAQ). NOT live: publish only with the combined public release after Patrick approves. The 1.0.6 update (comparison table, cards, slogans, screenshots) will be built on this same branch.
- Dec 26, 2026: 1.0.6 website update added to `recipearl-release` (afd2615): slogans, ad-free line, grouped comparison table, new Free/Premium card lines, saved plans after Premium ends, smart import features with honest limits, 2 new tiles (Measurements, Send Feedback), FAQ updates, SEO title/description, Support "Add, then From a Website". Based on build 200550 (not yet approved for Production). Gallery screenshots unchanged: waiting for Patrick's phone screenshots. NOT live.
- Dec 26, 2026: Pre-publication checks on `recipearl-release`: 20-recipe limit and $9.99/$14.99 consistent; Premium card contrast lowest 5.8:1 (button 7.8:1); pinch-zoom allowed, screenshots 600px; offline FAQ now names what needs internet; all 14 Play links = one working URL (play.google.com added to Default env with approval). Still waiting: final Production build check + Patrick's screenshots.
- Dec 26, 2026: Patrick's 6 screenshots added to `recipearl-release`: slideshow now 9 (added Week, Day, new Shopping List, Find Duplicates, Measurements/Metric; old shopping shot removed). 800px webp, same 9:19 shape (no stretch/crop). Find Duplicates: 5 website-photo thumbnails (one with brand packaging) softened. Meal servings dialog shot not used (same as Metric one). Flagged: Week shot shows "Title: Creamy Crab Fettuccine Alfredo" and "Crock Pot". New shots light-only.
- Dec 26, 2026: Patrick: no blurred thumbnails (looks like an image-loading problem). He will send a new Find Duplicates screenshot with own/AI photos and a cleaner Week screenshot. Swap both in before publishing; the blurred version must NOT go live. No dark-mode shots or other design changes needed.
- Dec 26, 2026: New Find Duplicates screenshot (Patrick's late mother's recipes, no blur) swapped in (5785a51). Patrick's 2 square (tablet-shape) Day/Shopping shots not used: they would be cropped in the phone frame; current phone-shaped Day and Shopping stay. Still waiting: cleaner phone-shaped Week screenshot.
- Dec 27, 2026: Clean Week screenshot swapped in. All screenshots final. Remaining before publish: confirm features against the final Production build, then Patrick's final approval.
- Dec 27, 2026: 200560 passed phone testing, merged into app main, NOT public yet. Pre-check: in-app comparison on main matches the website draft exactly; FREE_LIMIT 20. Play page now: version 1.0.6, "Updated" Dec 22, 2026 (= 200460). Version name stays 1.0.6, so confirm 200560 by Patrick's word or a newer "Updated" date. Then: final comparison, report, wait for "publish".
- Dec 28, 2026: Tolliver privacy policy draft (lippyrobotics.github.io branch `tolliver-privacy`): Patrick's new text in the existing block design; effective Dec 28, 2026; website GTM note kept. Email used: lippytechlabs@gmail.com (attached text said lippyroboticslabs@gmail.com; asked). Flagged: terms.html still names OpenAI/Anthropic. NOT live.
- Dec 29, 2026: Tolliver privacy policy PUBLISHED (lippyrobotics.github.io main 66e0e4b). Live matches; effective Dec 28, 2026; lippytechlabs@gmail.com; Patrick fixed the in-app email. Terms page still names OpenAI/Anthropic (flagged, not changed).
- Dec 29, 2026: PUBLISHED Tolliver privacy (effective Dec 29, reply reports via Google Forms) and Terms of Use (effective Dec 28; Gemini only; beta free, 7-day trial, $19.99 one-time). lippyrobotics.github.io main b9689d2, live hashes match. Terms URL for Play Console: https://lippyroboticslabs.com/lippyrobotics.github.io/terms.html
- Dec 30, 2026: PUBLISHED Tolliver privacy Data deletion section (URL .../privacy.html#data-deletion) + "Intended for adults 18 and over"; effective Dec 30. Commitments written by me, Patrick approved publishing: delete-on-request within 30 days; reports/emails kept max 12 months. In-app policy not changed (Tolliver Claude may want to match).
- Dec 30, 2026: PUBLISHED new Tolliver icon (eyes, blue) from Tolliver_Icon_1024.png: favicon 32, icons 192/512, manifest, og-image 512 (was the Lippy gear logo), ?v=2 cache-bust. Nav/footer gear logo unchanged. lippyrobotics.github.io main 7387f1a. Next: Tolliver Play feature graphic 1024x500 (Patrick to say who designs).
- Dec 30, 2026: PUBLISHED Tolliver animated face restyle (slate-blue, dark brows/smile, like new icon) on Tolliver site (main 49c4675, canvas colours only) and main site (main 338f0a5, SVG face + assets/tolliver-icon.png). Main site main is separate from recipearl-release draft (both touch index.html; merge later).
- Dec 31, 2026: PUBLISHED Tolliver price 7 days free then $19.99 one-time on Tolliver site (12 spots incl. JSON-LD) and main site price box ("Not on sale yet" removed per Patrick). Mains 63de343 / 2465a17.
- Jan 2, 2027: PUBLISHED main site Tolliver box: "Now in closed testing. When released: free for 7 days, then $19.99, one-time purchase." (main 2e6e24a). Tolliver is in closed testing; Patrick working on Tolliver's own LLM.
