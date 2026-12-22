# Recipearl website: 1.0.6 update proposal (Dec 22, 2026)

Status: PROPOSAL ONLY. Nothing changed on the website. Source of truth: the app's own in-app
"Compare Free & Premium" list (CompareScreen.kt on app main, version 1.0.6) and release notes.

## When to publish
Only after 1.0.6 is live for everyone on Google Play Production. The release notes say 200460 is promoted
after the 200440 review, so it is not public yet. Patrick tells us when Play shows 1.0.6.

## 1. Fix now (rule: no competitor names)
The website names another recipe app 5 times. The app itself now says "recipe export files from other recipe apps".
- index.html "little things" card: "Import from another app / Copy Me That export files."
  -> "Import from another app / Recipe export files (ZIP)."
- index.html Free card: "...photos of printed recipes and Copy Me That export files"
  -> "...photos of printed recipes and recipe export files from other apps"
- index.html FAQ (and its hidden Google copy): "Recipearl can import Copy Me That export files"
  -> "Recipearl can import ZIP recipe export files from other recipe apps"
- privacy.html: remove "(for example, a Copy Me That export file)". Meaning unchanged.
This fix could be published on its own, before 1.0.6 goes live.

## 2. Free and Premium comparison table (same design, rows only)
Recipes
- Recipes you can save: Up to 20 / Unlimited (unchanged)
- Add from websites, photos, text or export files: both
- Find Duplicates (compare side by side, with Undo): both  NEW
- Collections, categories, search and ratings: both
- Deleted Recipes and Undo Last Edit: both
Cooking and measurements
- Change servings, cooking mode and step timers: both
- Show recipes in US, UK Imperial or Metric: both  NEW
- Convert one amount: Premium  NEW
- Measurement Converter (cups, grams, ounces, oven temperatures): Premium  NEW
Meal planning
- Plan this week and next week: both (was "Meal planning" row)
- Plan further ahead: Premium
- Servings and measurements for each meal: both  NEW
- Print your week, with Large print: both  NEW
- More print layouts for your week: Premium  NEW
- Save and reuse meal plans: Premium  NEW
- Edit and copy your saved meal plans: Premium  NEW
- Copy and paste meals and whole days: Premium  NEW
- Share This Week: Premium  NEW
Shopping list
- Add ingredients and your own items: both
- Combined amounts from your Meal Plan: both  NEW
Print, share and back up
- Print and Save as PDF, share recipes: both
- Back up and restore: both
Also kept: Help & Tutorials, works offline; Account needed: No; Ads: None; Gold crown; Price row.
Table rows get small group headings (Recipes, Cooking..., etc.) styled like the existing table header,
so the longer table stays easy to read. This is the only small visual addition. Ask Patrick first.

## 3. Premium card (approved pattern: add card lines)
Keep the two gold boxes (Unlimited recipes, Unlimited meal planning). Add under "Everything in Free, plus:":
- Saved meal plans: save, reuse, edit and duplicate your weekly plans
- Copy and paste a meal or a whole day
- Share This Week and more print layouts
- Measurement Converter: cups, grams, ounces and oven temperatures
Free card: add "Find Duplicates", "US, UK Imperial or Metric measurements", "Combined shopping list from your
meal plan", "Print your week, with Large print".

## 4. Other page text
- "Gentle safety nets": add Find Duplicates.
- "Little things": "Meal planning: Plan this week and next." -> "Meal planning: Swipe between weeks and pick
  recipes by photo." Add "Measurements: US, UK Imperial or Metric."
- "What does Premium add?" FAQ: list the new Premium features.
- "What happens if Premium ends?" FAQ + "Your recipes are always yours" box: add "Your saved meal plans stay too:
  you can still view, rename, print and delete them" (from the 1.0.6 notes).
- Rate Recipearl and permanent recipe IDs: not advertised as features (an in-app link and an internal
  improvement). "Safer backup and restore" is already covered by "Back up and restore".
- Not mentioned anywhere: Smart Import (not released), the grocery shopping idea, Owner Premium.

## 5. Screenshots (real phone, from Patrick)
The gallery keeps its design; 3 new slides are added (5 -> 8):
1. Meal Plan, Week view with the date strip (light)
2. Find Duplicates comparison screen (light)
3. A recipe shown in Metric, with the "Servings and measurements" panel open (light)
Optional: the same 3 in dark mode. Use sample recipes only, no personal photos or names.

## 6. SEO
- Meta and Google description: "Recipearl is a free recipe manager and meal planner for Android. Save recipes
  from websites and photos, plan meals, make shopping lists and keep your collection on your phone."
- Title: "Recipearl: Recipe Manager and Meal Planner for Android" (check the current title first).
- FAQ hidden labels regenerate from the new FAQ text. Sitemap dates updated.
- Later, separate: a third guide page "How to plan a week of meals on Android".

## Patrick's decisions (Dec 22, 2026)
- PERMANENT: no competitor names or branding anywhere on the website. Branding fix drafted on branch
  `recipearl-branding` (5e07161), waiting for approval.
- Approved: category groups in the comparison table; cozy design, colors and gold Premium kept; feature text,
  cards, FAQs and SEO as proposed; make clear that recipes and saved meal plans stay after Premium ends;
  prominently say Free and Premium are both ad-free.
- New slogan to place: "Smart enough to help. Simple enough to enjoy." Supporting line: "Your kitchen. Your
  recipes. No ads. Ever."
- Patrick will send the 3 screenshots. Also showcase the improved Shopping List and Saved Plans.
- Never announce: Smart Import improvements, Instacart, anything unreleased.
- The full update is published only after 1.0.6 is live on Google Play and Patrick approves the draft.
- Dec 22, 2026: Branding fix PUBLISHED (main 5e07161). Live: 0 mentions on all 6 Recipearl pages incl. hidden FAQ labels; only 4 files changed; all 22 other site files match; app-ads.txt unchanged; lippyrobotics.github.io untouched. Slogan placement approved and kept in the larger proposal.
