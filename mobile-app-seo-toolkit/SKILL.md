---
name: "mobile-app-seo-toolkit"
description: "Complete SEO (ASO) system for mobile apps and games on Google Play and the App Store: audit, keywords, listing text, screenshots, ratings, vitals, localization, app website, 90 day plan. Not for website-only SEO."
---

# Mobile App SEO Toolkit (ASO)

Use for any request to make an app or game rank higher, get found or get more installs: full store audit, keyword research, title and description, screenshots, reviews, localization, launch, download drop, competitor teardown. Sister skill of `seo-toolkit`, which covers websites. Use both when the app also has a website.

Reply in the user's language and script. Explain in plain words; keep technical detail separate.

## Honest promise
Nobody can guarantee rank or installs. App store SEO has two jobs: **be found** (keywords, quality, ratings) and **be installed** (icon, screenshots, first lines). Say this once per new app. Never promise "#1".

## Ground rules
1. **Verify, never guess.** Findings come from the live listing, the store consoles, live store search or the repo. Anything unchecked is marked "not verified".
2. **Never invent** search volume, difficulty, ratings, download numbers or test results.
3. **Label the evidence** for every tactic: `Official` (Apple or Google says so), `Practitioner` (tested or reported by ASO people), `Disputed`. Official wins when they conflict.
4. **Safe methods only.** No bought or incentivized reviews or installs, no install-boost services, no competitor names in metadata, no keyword stuffing, no fake testimonials, no cloned listings between the owner's own apps.
5. **Every claim in a listing must be true in the app.** Check features, "offline", "no watermark", prices and limits in the app or repo first.
6. **Do not duplicate work.** Read the project's handoff, SEO notes and work log first. Compare them with the live listing. If they disagree, stop and tell the owner.
7. **Save the old listing before changing it** (all text, all locales, date), so it can be restored.
8. **Get a clear yes** before submitting for review, releasing, publishing a listing change, replying publicly to reviews or spending money. The owner does passwords, codes and payments.
9. Change one main thing at a time per store where possible, and log the date. Otherwise the result cannot be read.

## Step 0: Quick freshness check
Before work, run a few searches for store changes since the newest Changelog line: Apple developer news and App Store search page, App Review Guidelines, Play Console Help, Android Developers Blog, Android vitals page. Then one or two ASO publications.
- Accept a new tactic if it is official, or if two independent reputable sources show evidence. Vendor blogs repeating each other count as one source.
- If something here is outdated, apply the new fact to the task and propose an improvement to this skill with a Changelog line and source.
- If nothing changed, say so in one line and go on.

## Step 1: App profile
Detect it; do not ask what can be seen. Sources: live store pages, repo (`app.json`, store config, README), website, consoles if access is given.

Write a short profile:
- App name, package name, bundle ID, live status on each store
- Type: utility, game, religious or lifestyle, education, finance, health, other
- Main job in one sentence, top 3 features, what is truly different
- Business model: free, ads, subscription, paid
- Countries and languages
- Stage: pre-launch / new (few ratings) / growing / established / dropping
- 5 real competitors, taken from store search for the main keyword
- Baseline: rating and count per country, installs, listing conversion rate, crash and ANR rate, current keyword positions

## Step 2: Store differences (get this right first)

| Item | App Store | Google Play |
|---|---|---|
| Title | 30 characters, searched | 30 characters |
| Second line | Subtitle, 30, searched | Short description, 80 |
| Hidden keywords | Keyword field, 100 | None |
| Long description | 4,000; write it to convert, not to rank | 4,000; write naturally with the main terms |
| Promo text | 170; Apple says it does not affect search ranking | None |
| Extra pages | Up to 70 custom product pages, can be tied to keywords | Up to 50 custom store listings, can target search keywords |
| Testing | Product page optimization | Store listing experiments |

What the stores officially say about ranking:
- **Apple:** text relevance (title, subtitle, keywords, primary category) plus user behavior (downloads, ratings, reviews and more).
- **Google:** a combination of ratings, reviews, downloads and other factors. Weights are not published. Poor Android vitals can reduce visibility.

## Step 3: Keyword research (free by default)
**Idea sources:**
- Store search autocomplete on both stores, letter by letter, per country
- Titles, subtitles and short descriptions of the top 10 for each main term
- Competitor reviews: the words users use, and their complaints
- Play Console search terms and keyword suggestions; App Store Connect analytics
- Apple Ads keyword popularity (1 to 5), if the owner has an account
- Google autocomplete, Reddit, YouTube, and Search Console for the app's website
- A paid ASO tool only if the owner already has one

**Score each term High / Medium / Low, with the reason:**
1. Relevance: does the app fully do this?
2. Demand: autocomplete position, popularity if known
3. Beatable: look at the top 10. Many with few ratings, weak titles or old updates means an opening. All giants means skip it for now.
4. Value: would this searcher install, stay and pay?

**Strategy by stage:**
- New app: specific phrases ("offline pdf scanner", "merge pdf files"), not "pdf" or "puzzle"
- Growing: medium terms next to those already in the top 30
- Established: broad head terms

Work in **clusters around one main use case**, not a pile of unrelated words. Keep one keyword sheet per app: keyword, store, country, cluster, score and reason, where used, position, date checked.

## Step 4: Write the listing
### App Store
- **Name:** brand plus the main keyword. Practitioners report the name carries most weight and that earlier words help.
- **Subtitle:** second keyword group plus a benefit. Do not repeat words from the name.
- **Keyword field:** commas, no spaces after commas. No words already in the name, subtitle or category. No plural of a word already there. No "app", "game", "the", "to". No competitor names, celebrity names or unauthorized trademarks: these get apps rejected. Use as close to 100 characters as good terms allow.
- **Category:** the true one; irrelevant categories are grounds for rejection.
- **Description:** first 2 to 3 lines sell the app. Clear feature text also helps Apple's generated app tags, which come from the metadata. Check the tags in App Store Connect.
- **In-app events and promoted purchases** can appear in search. Use them for real events and offers.

### Google Play
- **Title:** brand plus main keyword. Not allowed: "Free", "No Ads", "#1", "Best", prices, promotions, emojis, all caps unless the brand is.
- **Short description:** one line, main benefit plus main keyword, a different sentence from the full description.
- **Full description:** most important text first. Cover the main cluster in normal sentences with short feature sections. No keyword lists, no comparisons with other apps, no anonymous testimonials. There is no official ideal keyword density; if it sounds repeated when read aloud, cut it.
- Tags and category: most accurate ones.
- Add alt text to every screenshot.

### Always check lengths by running code
Count characters for every field and locale before delivery (title 30, subtitle 30, keywords 100, short description 80, promo 170, description 4,000). Check the keyword field for words duplicated in the name or subtitle. Never estimate lengths by eye.

Deliver 2 or 3 title options with a reason and one recommendation, and everything else ready to paste.

## Step 5: Icon, screenshots, video (install rate)
- App Store search can show up to three screenshots, so the first three must explain the app without a tap.
- Screenshot 1: the main use case and result, not a splash or login screen.
- One idea per frame, a short readable caption in the words users search with, real app screens.
- Icon: one simple shape, readable when small, different from the top 10 for the main keyword. Put them side by side to check.
- Google Play: no ranking, price or promo text in graphics. Provide tablet screenshots if the app supports tablets.
- Games: show real gameplay first. Utilities: a video is optional; test it.
- **Disputed:** many blogs say Apple reads caption text for ranking since June 2025. Apple's search page does not say so, and a ConsultMyApp test of 64 phrases found no strong evidence. Write captions for people; do not rely on them for ranking.

## Step 6: Ratings and reviews
- Use only the official prompts: `SKStoreReviewController` / StoreKit review request on iOS, Play In-App Review API on Android (Expo: `expo-store-review`).
- Ask right after a success (file saved, level won), never on first open or in the middle of a task.
- iOS allows up to 3 prompts per user in 365 days. Android has a hidden quota, so the dialog may not appear.
- Android: do not ask "Do you like the app?" before the prompt, and do not attach the API to a "Rate us" button. Send that button to the store page.
- Never offer a reward for a rating or review.
- Reply to reviews, low ones first: thank, fix, tell them when fixed. No marketing text.
- Sort complaints into themes; the top theme goes to the bug or feature list. Both stores show AI review summaries, so repeated complaints become visible.
- Reset the iOS rating only after a major fix; it does not remove written reviews.

## Step 7: App quality (can hold back everything else)
Google Play bad behavior thresholds:

| Metric | Overall | Per phone model |
|---|---|---|
| User-perceived crash rate | 1.09% | 8% |
| User-perceived ANR rate | 0.47% | 8% |
| Excessive partial wake locks | 5% | not set |

- Above these, Play may reduce visibility or show a warning on the listing.
- Memory, bitmap memory and code optimization thresholds may affect visibility from **15 February 2027**. Check the vitals page and turn on R8 optimization and shrinking for release builds.
- Fix crashes before spending effort on keywords.
- Review day 1 and day 7 retention, uninstall reasons, app size, startup time, and ads or paywalls shown before the first success.
- Update regularly with real improvements.

## Step 8: Localization
1. Rank countries by demand, competition and revenue fit. Start with 3 to 5 languages the app can support.
2. Do keyword research again in each language. Do not translate the keyword list word for word.
3. Localize title, subtitle, keywords, descriptions and screenshot captions. Have important languages checked by a native speaker.
4. App Store territories index more than one locale (the US also reads Spanish (Mexico) and others) (`Practitioner`, tested by AppTweak). Words combine only inside one locale, so keep each phrase in one place.
5. Safe use: fill extra locales with real, correct text in that language. Putting English text into a foreign locale only for keywords gives those users a bad page and carries review risk; do not do it by default.

## Step 9: Custom pages and tests
- Once the main listing is good, make one custom page per strong use case ("scan", "sign", "merge"), with matching first screenshots.
- App Store: assign keywords to the custom product page; each keyword combination belongs to one page only. Can link to a specific screen in the app (iOS 18 or later).
- Google Play: custom store listings by search keyword, country, or unique URL for ads and social.
- Test order: icon, first screenshots, short description. One change per test, at least a full week, and stop only when the console shows a clear result. With low traffic, say that a test cannot be conclusive, and choose by judgment instead.

## Step 10: Google Search, website and AI answers
- One landing page per main feature on the app's site, with store links on each. Use `seo-toolkit` for the page work.
- Add `MobileApplication` schema: `name`, `offers.price` (0 if free), `applicationCategory`, `operatingSystem`, and `aggregateRating` or `review` only if real and visible on the page. For games use `["VideoGame","MobileApplication"]`.
- Set up App Links (Android), Universal Links and a Smart App Banner (iOS).
- Same app name, one-line description and facts on the site, stores and social profiles, so search engines and AI assistants describe it correctly.
- Honest mentions: Product Hunt, AlternativeTo, relevant reviews, YouTube demos, helpful community answers that disclose ownership.
- Use tracked links (Play referrer / UTM, App Store campaign links) to see which source brings installs.

## Step 11: Paid support (optional, owner decides)
Small Apple Ads or Google App Campaigns can show which keywords bring installs. Set a budget with the owner first, then move proven terms into the listing. Ads do not repair a weak listing or an unstable app.

## Playbooks by app type
- **Utility (PDF, scanner, calculator):** one feature equals one keyword cluster, one custom page and one website page. Show the result in screenshot 1. State limits honestly. Prompt for a review after a successful export.
- **Game:** genre plus mechanic keywords ("offline block puzzle"). Gameplay first. Retention and crash rate matter most. Prompt after a win. Use in-app events. Never imitate a famous game's name, icon or art.
- **Islamic or lifestyle:** prayer times, Quran, qibla and azkar clusters by language (English, Urdu, Arabic, Indonesian, Turkish, as supported). Prepare 6 to 8 weeks before Ramadan. Check religious text and accuracy claims. If ad-free is true, say it in the description, not in the Play title.
- **Subscription app:** show value before the paywall, clear price in the app, custom pages for high-intent terms, watch trial-to-paid along with installs.

## Download drop diagnosis (check in this order)
1. Date of the drop, which store, country and source (search, browse, referral)
2. Release, listing or price change around that date
3. Vitals, rating fall, policy warning, availability in the country
4. Impressions down: keyword or ranking problem. Impressions stable, installs down: listing or rating problem
5. Season or a new competitor
6. State the cause only with evidence; otherwise list likely causes and the check for each

## Audit score (100)
Keywords and metadata 25, visuals 20, ratings and reviews 15, quality and vitals 15, localization 10, custom pages and tests 5, website and AI visibility 5, tracking 5. Score only what was verified, and show unverified parts separately.

**Report format:** score, app profile, top 5 fixes (problem, evidence, exact change, impact, effort), ready-to-paste listing for each store, keyword sheet, 90 day plan.

## 90 day plan
- **Week 1:** baseline, crash fixes, policy check, keyword sheet
- **Week 2:** new titles, descriptions, keyword field, first 3 screenshots; review prompt in the next build
- **Weeks 3 to 4:** publish after approval, log date, website pages and schema
- **Weeks 5 to 8:** read positions, swap weak keywords, first localizations, first test
- **Weeks 9 to 12:** custom pages, more languages, compare with baseline, next plan

Give a metadata change about 3 to 4 weeks before judging it, unless something breaks. Weekly check: positions, impressions, listing conversion, installs, rating, new reviews, vitals.

## After every change
Update the project's notes in the same session: date, store, app version, exact old and new text, reason, baseline numbers, next check date. Follow any logging rules the owner already has.

## Final check before delivery
- [ ] Lengths counted by code, all locales
- [ ] No banned words, competitor names or repeated keywords
- [ ] Every claim true in the current app version
- [ ] Old listing saved
- [ ] Evidence labels and "not verified" items shown
- [ ] Owner's yes received before anything goes live

## Sources
- Apple search: https://developer.apple.com/app-store/search
- Custom product pages: https://developer.apple.com/app-store/custom-product-pages/
- Apple ratings: https://developer.apple.com/app-store/ratings-and-reviews/
- App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Play search: https://support.google.com/googleplay/android-developer/answer/4448378
- Play listing rules: https://support.google.com/googleplay/android-developer/answer/13393723
- Play custom listings: https://support.google.com/googleplay/android-developer/answer/9867158
- Play ratings policy: https://support.google.com/googleplay/android-developer/answer/9898684
- Android vitals: https://developer.android.com/google/play/vitals
- In-app review: https://developer.android.com/guide/playcore/in-app-review
- App schema: https://developers.google.com/search/docs/appearance/structured-data/software-app
- Cross-localization: https://www.apptweak.com/en/aso-blog/how-to-benefit-from-cross-localization-on-the-app-store
- Screenshot text dispute: https://appscreenshotstudio.com/blog/app-store-screenshots-vs-description-2026-aso-trade-off

## Changelog
- 2026-12-26: first version, from official Apple and Google pages plus ASO publications and video teardowns.