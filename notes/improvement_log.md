# Improvement log

Small daily website improvements. Newest first.
Rollback: redeploy the "previous deploy" listed for that day in Netlify.

## 2027-01-03
- **No site changes or deploys today** (either site).
- **Deals check (live)**: Goodyear page at 1366px and 390px still shows "New deals coming soon" (end-of-year deals stay hidden) and the Goodyear deals & warranties section. No console errors, no failed files, no overflow, booking and enquiry forms present. check_live RESULT: OK. www redirects (301).
- **Goodyear national**: promotions page still "Promotion Closed". Only change: the Hobart store page map embed added "no imagery" tile text (snapshot updated). No new promotion, warranty or store-listing change.
- **Site 2 (Hobart IT Services)**: live checked at 1366/390px: no console errors, no failed files, no overflow. Quote form present.
- Forms: Goodyear booking (3, last 24 Nov) and enquiry (1, last 22 Dec). Hobart IT quote (3, last 6 Dec). No new submissions.
- Still pending Harshil's OK: remove the stale "End-of-year deals end/valid until 31 December 2026" lines from the terms list and the footer price note. Also pending: the next workshop deals (he supplies them).

## 2027-01-02
- **Codex follow-up** after the morning checks. Goodyear footer navigation now reads “Workshop deals” instead of “End-of-year deals”. The terms and footer price note remain unchanged pending confirmation. Commit b6c7cc4, live deploy 6b3836bd91d054d300fe2262, previous deploy 6b3417b10b59c1ffc6d2af83. Rechecked the live files, security headers, robots and sitemap, both registered forms and desktop link. Tested booking navigation and simulated enquiry retry on the downloaded page at 390 and 1366 px. No Hobart IT deploy.
- **Deals check (live)**: Goodyear page at 1366px and 390px still shows "New deals coming soon" (end-of-year deals hidden since 31 Dec) and the Goodyear deals & warranties section; no console errors, no failed files, no overflow; booking and enquiry forms present. www redirects (301).
- **Goodyear national**: promotions page still "Promotion Closed". Only change: Hobart store page map footer "©2026 Google" to "©2027 Google" (snapshot updated). No new promotion, warranty or store-listing change.
- **Site 2 (Hobart IT Services)**: live checked at 1366/390px: no console errors, no failed files, no overflow; quote form present.
- Forms: Goodyear booking (3, last 24 Nov) and enquiry (1, last 22 Dec); Hobart IT quote (3, last 6 Dec). No new submissions.
- Still pending Harshil's OK: remove the stale "End-of-year deals end/valid until 31 December 2026" lines from the terms list and footer price note.

## 2027-01-01
- **No site changes or deploys today** (either site).
- **Deals expiry check (live)**: the workshop's end-of-year deals (10% tyres, 20% labour, up to 25% detailing) hid by themselves after 31 Dec. Live page at 1366px and 390px shows "New deals coming soon" with the $279 combo, tyre cleaning ($120) and Goodyear promotions links; the three DEAL ticker items are gone; no console errors, no failed files, no overflow; booking and enquiry forms present. No cleanup redeploy needed.
- Still in the page text (not changed; terms wording needs Harshil's OK): the terms list and footer price note still say "End-of-year deals end/valid until 31 December 2026".
- **Goodyear national**: promotions page still "Promotion Closed" (cookie-banner line came back; snapshot updated). No new promotion, warranty or store-listing change.
- **Site 2 (Hobart IT Services)**: live checked at 1366/390px: no console errors, no failed files, no overflow; quote form present.
- Forms: Goodyear booking (3, last 24 Nov) and enquiry (1, last 22 Dec); Hobart IT quote (3, last 6 Dec). No new submissions.

## 2026-12-31
- **No site changes or deploys today** (either site). Last day of the workshop's end-of-year deals, so the live Goodyear page was left as is.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing) still show live. Tested the live page with the clock set to 31 Dec 8 pm and 1 Jan 2027 00:05 (Hobart), at 1366px and 390px: before midnight the deals show; after, "coming soon" shows, the $279 combo link stays, no console errors, no overflow, both forms present. Nothing to redeploy for expiry.
- **Goodyear national**: promotions page still "Promotion Closed" (only a cookie-banner line disappeared; snapshot updated). No new promotion, warranty or store-listing change.
- **Site 2 (Hobart IT Services)**: live checked: /, robots.txt, sitemap.xml, favicon.ico return 200; no console errors, no overflow, no broken images at 1366/390px; quote form present.
- Forms: Goodyear booking (3, last 24 Nov) and enquiry (1, last 22 Dec); Hobart IT quote (3, last 6 Dec). No new submissions.

## 2026-12-30
- **Codex verification** checked the 30 Dec Goodyear deploy and confirmed yesterday’s scrolling offer fix survives an open tab crossing midnight, with both forms still registered. Live robots.txt references the correct sitemap dated 30 Dec.
- **Workshop confirmation pending** before changing hours. The [national store page](https://www.goodyear.com.au/store-locator/goodyear-autocare-hobart) says Saturday 9 am to noon, the workshop site says 9 am to 1 pm, and [AutoGuru](https://www.autoguru.com.au/s/goodyear-autocare-hobart) says 9 am to 1.30 pm. The wizard offers a final Saturday drop-off at noon and accepts requests for Friday 1 January 2027. Confirm the workshop holiday exceptions and Saturday close before changing slots or structured data. No hours changed.
- **Site 1 (Goodyear)**: added "Will you beat a quote from another business?" to "Questions? Answered." and to the FAQ data Google reads (now 18 questions). Wording only from the existing Price beat section and its terms (genuine, current, written, itemised quote from a registered Australian business within 7 days; identical product with fitting and fees; not guaranteed; that job only; not combined with other offers). Links to the Price beat terms. No new promise. Sitemap date 2026-12-30. Why: Bob Jane, mycar and Bridgestone all advertise price guarantees; our answer was only in a banner.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, axe clean, terms link opens the Price beat terms). Deployed as 6b3417b10b59c1ffc6d2af83 (commit 1e997af); check_live RESULT: OK; new answer live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b32f1979ce8c16233ba79ad.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. Last day tomorrow; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: link-preview tags added to the home page: twitter:card (large image), og:image width/height/alt (alt copied from the existing laptop screenshot), og:site_name, og:locale en_AU. No visible change. Why: links shared on Facebook, LinkedIn, WhatsApp and X show a proper large preview.
  Mirror: all 22 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b34180be589f01ce795bf11; all 21 site paths return 200 live, tags live, form-name injected, no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b32c6fc2877e9131577338f.
- Harshil confirmed Saturday closing is 1:00 pm, so the website is right and was not changed. The AutoGuru listing (Sat 9:00–1:30) is wrong; he fixes it himself. He approved proposal 2 (ask customers for reviews, turn on AutoGuru online booking). That is his own admin; nothing to change on the site.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-29
- **Codex follow-up, Goodyear** fixed an open-tab expiry bug. The scrolling offers now drop the three expired deal items when the countdown ends, without a reload. No changes to current offers or rates. Commit 9876a60, production 6b32f1979ce8c16233ba79ad, previous deploy 6b32c634c743ceb173dd5c63. Checked the live HTML locally at 390 and 1366 px across midnight and after reload. Booking navigation and simulated enquiry failure/retry passed. Netlify still lists both forms. Live robots and sitemap agree.
- **Site 1 (Goodyear)**: fixed what the deals section shows after the end-of-year deals end (31 Dec). Before, the "New deals coming soon" message also wiped the links to the Service + Mini Detail combo ($279), tyre cleaning (all 4 for $120) and Goodyear promotions, which are ongoing, and left a stray "Swipe for more" hint on phones. Now only the heading and text change; the links stay and the hint goes. No change before 31 Dec.
  Tested locally with the clock set to now and to 1 Jan 2027, at 1366px and 390px (no console errors, no overflow, both forms present, ticker drops the three DEAL items after the end date). Deployed as 6b32c634c743ceb173dd5c63 (commit 6e2a978); check_live RESULT: OK; security headers present; booking and enquiry forms still listed. Previous deploy: 6b3173820ded840de1541d28.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. 2 days left.
- **Site 2 (Hobart IT Services)**: the empty top-left cell of the price comparison table now has hidden text "Compared" for screen readers (axe "empty-table-header" fixed). The 7 preview pages (/samples, /work) now wrap their title and intro line in a `<header>` landmark (axe "region" fixed). Full-page screenshots of all 8 pages at 1366px and 390px are pixel-identical before and after.
  Mirror: all 22 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b32c6fc2877e9131577338f; all 13 checked paths return 200 live, changes live, one form-name field, axe clean live on home and previews, no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b319fbfc8601dce5507097c.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-28
- **Codex follow-up, Hobart IT** deployed 6b319fbfc8601dce5507097c. Previous deploy 6b3173b7305598fc107fffe2. Keep align-self:center on summary::after in future builds to prevent overflow on narrow phones. Only this CSS line changed in the 22 live files. Checked all seven previews and FAQ toggles from 320 to 1366 px. Netlify still recognises quote with nine fields and honeypot. Validation, failure and retry passed with simulated responses. Actual notification delivery remains unverified.
- **Goodyear verification** confirmed live robots.txt points to the canonical sitemap.xml and the sitemap lists the homepage. No redeploy needed.
- **Site 1 (Goodyear)**: added "Do you do car detailing?" to "Questions? Answered." and to the FAQ data Google reads (now 17 questions). Wording from the existing Car detailing section (External Car Wash, Mini Detail, Full Detail and what each includes), the booking extras (car wash, tyre cleaning) and the membership's member savings and 2 free car washes. No prices in the answer (it points to the section), so it can't go stale. Sitemap date 2026-12-28. Why: detailing was the only main service without an FAQ answer.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, axe clean, FAQ data parses). Deployed as 6b3173820ded840de1541d28 (commit 17c01ee); check_live RESULT: OK; new answer live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b302373140aba629e0d69cf.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. 3 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: the Lazy Brunch phone screenshot on the home page now uses a smaller copy (`img/lb-phone-sm.jpg`, 420px wide, 80 KB instead of 194 KB). It is shown at most 132px wide, so it looks the same. The original stays for the Lazy Brunch work page and its "full image" link. Why: faster page on phones.
  Mirror: all 22 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b3173b7305598fc107fffe2; all 22 paths return 200 live, new image loads (420px), no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b30239a9b5669700ee8f207.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-27
- **Site 1 (Goodyear)**: added "Do you supply farm, earthmover or industrial tyres?" to "Questions? Answered." and to the FAQ data Google reads (now 16 questions). Wording from the existing Farm, earthmover & industrial tyres line in Tyres & Parts and its "prices on request". No price given. Sitemap date 2026-12-27. Why: rural and trade customers search for this, and the answer was only in a small line.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, axe clean). Deployed as 6b302373140aba629e0d69cf (commit abab072); check_live RESULT: OK; new answer live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b2ed084516a5f56d4d00a6f.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. 4 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: the project title in the "Recent work" window at the top (#wt) is now a level-2 heading instead of level 3, with CSS added so it looks exactly the same (before/after screenshots at 1366px and 390px pixel-identical). Why: headings no longer skip a level after the main title (axe "heading-order" fixed), so screen-reader users get a clean outline.
  Mirror: all 21 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b30239a9b5669700ee8f207; all 21 paths return 200 live, change live, no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b2ed0aea5a9e17e083ade72.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-26
- **Site 1 (Goodyear)**: added "Do you do wheel alignments?" to "Questions? Answered." and to the FAQ data Google reads (now 15 questions). Wording from the existing Wheel alignment service card, the booking form's "add alignment" option, the quote-before-work answer and the members' free alignment with 4 tyres. No price given (the site has none). Sitemap date 2026-12-26. Why: people search this, and no Hobart competitor answers it on their page.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, FAQ data parses). Deployed as 6b2ed084516a5f56d4d00a6f (commit 33cedf3); check_live RESULT: OK; new answer live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b2d7efb02f37b135905cc27.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. 5 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: added FAQ structured data (FAQPage) built word for word from the 7 questions already on the page. No visible change. Why: helps Google and AI search tools pick up the answers (outsourcing, timing, fixing other people's sites, Google ranking).
  Mirror: all 21 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Tested at 1366/390px (no console errors, no overflow, quote form present, both JSON-LD blocks parse). Deployed as 6b2ed0aea5a9e17e083ade72; all 20 site paths return 200 live, FAQPage live, one form-name field; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b2d7f764a501ddd5f2706bf.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-25
- **Site 1 (Goodyear)**: added two answers to "Questions? Answered." (and to the FAQ data Google reads): "Do you test and replace car batteries?" and "Do you replace brake pads and rotors?". Wording taken from the existing Batteries and Brakes service cards and the members' 10% off parts and labour. Sitemap date 2026-12-25. Why: people search these questions, and mycar advertises batteries; now our page answers them.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, axe clean, FAQ data parses with 14 questions). Deployed as 6b2d7efb02f37b135905cc27 (commit 12ef7fb); check_live RESULT: OK; new answers live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b2c5aa78cd1070844410987.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live. 6 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: the light grey used for small notes and captions (`--mute`) is darker (#8a8a83 to #6b6b65), so 21 bits of small text (price notes, captions, the 3D plan labels) now pass the readability contrast standard (was 3.1:1, now 4.7:1). Why: easier to read on phones; flagged by axe.
  Mirror: all 21 files came down (sample/work pages moved back to folder/index.html; robots.txt and sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b2d7f764a501ddd5f2706bf; all 20 site paths return 200 live, change live, one form-name field, no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b2c2dfc685e69533d5a178d.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-24
- **Codex follow-up, Goodyear**. Published 6b2c5aa78cd1070844410987 (source 8b592e2). Rollback 6b2c2d697dec94526e9ada90. Closed booking dialog now inert. Opening moves focus inside and disables background interaction until close. Escape and close return keyboard focus to the opener. Chromium at 390 and 1366 passed on source and the freshly downloaded production page, including selecting detailing and advancing without submission. Netlify still lists both forms. Security headers, icons, robots and sitemap rechecked. No pricing or promotion changes.
- **Hobart IT**. Verified 6b2c2dfc685e69533d5a178d. All 21 paths returned 200. Local simulations on the downloaded page passed for quote validation, failure, retry and success at both widths. No email delivery test. Neither site has new entries since the 23 Dec check.
- **Site 1 (Goodyear)**: the site icon is now real files (`/favicon.svg`, `/favicon.ico`, `/apple-touch-icon.png`, same yellow-ring artwork) instead of being written inside the page. Sitemap date 2026-12-24. Why: Google can't use an icon written into the page, so search results showed a blank icon; iPhones saving the site to the home screen now get a proper icon; browsers stop getting a "not found" for /favicon.ico.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, axe flags only the booking pop-up #wiz as before). Deployed as 6b2c2d697dec94526e9ada90 (commit 9e18008); check_live RESULT: OK; the three icon files return 200 live; security headers present; booking and enquiry forms still listed. Previous deploy: 6b2adc4fb7527f70eb68410f.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show live in the ticker and deals section. 7 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: added business details for Google (ProfessionalService structured data: name, web address, email, phone, Hobart / Australia-wide, and the page's own description; all already on the page). Why: helps Google show the business correctly in local results.
- **Site 2**: the sideways-scrolling price comparison table can now be scrolled with a keyboard (it is a named, focusable region "How the price stacks up"). No visual change. Why: fixes axe "scrollable-region-focusable" on phones.
  Mirror: all 21 files came down (sample/work pages moved back to folder/index.html; sitemap.xml fetched separately). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf. Deployed as 6b2c2dfc685e69533d5a178d; all 20 site paths return 200 live, structured data and region present, one form-name field, no console errors or overflow at 1366/390px; quote form still listed (9 fields, honeypot on, 3 submissions, last 6 Dec). Previous deploy: 6b2adc7d3a0003efe889731b.
- No new form submissions on either site since the 22 Dec enquiry.

## 2026-12-23
- **Site 1 (Goodyear)**: the business details Google reads (AutoRepair structured data) now include the site logo and the same one-line description already used as the page's Google description. No visible change. Sitemap date 2026-12-23. Why: gives Google a logo and summary to show for the business.
  Tested locally at 1366px and 390px (no console errors, no overflow, both forms present, structured data parses; axe flags only the booking pop-up #wiz as before). Deployed as 6b2adc4fb7527f70eb68410f (commit a3531c7); check_live RESULT: OK; security headers present; booking and enquiry forms still listed. Previous deploy: 6b298a13ed1cff41a1cd1397.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site. 8 days left.
- **Site 2 (Hobart IT Services)**: page content is now wrapped in a `<main>` landmark (from after the hero to before the footer). Before/after full-page screenshots at 1366px and 390px are pixel-identical. Why: screen-reader users can jump straight to the content (axe "landmark-one-main" fixed). Tried replacing the empty top-left table header with a plain cell, but that removed a 1px border line, so reverted.
  Mirror: all 21 files came down (wget saved the /samples and /work pages as .html files; moved back to folder/index.html). Restored `data-netlify="true" netlify-honeypot="bot-field"` on #qf before deploying. Deployed as 6b2adc7d3a0003efe889731b; all 20 site paths return 200 live, `<main>` present, one form-name field, no console errors or overflow at 1366/390px; quote form still listed in Netlify (9 fields, honeypot on). Previous deploy: 6b29b855f812ec3b96101a8f.
- Netlify shows a new **enquiry** submission on Site 1 (22 Dec 16:12 UTC). Not opened.

## 2026-12-22
- **Codex follow-up, 10:38 Hobart, Site 2 only**. Harshil approved routine deployments and restoring the form on 21 Dec. Published hobart-itservice deploy 6b29b855f812ec3b96101a8f. Previous deploy for rollback 6b0d546203ebcd3da9c83a7c. Refresh the old mirror before editing. Keep the seven new directories under /work and /samples (each has index.html). All seven paths previously returned 404 and now serve labelled static previews using the existing images. The 3D sample is a still. Also added canonical, share metadata, mobile alt text, robots.txt and sitemap.xml. All 21 files returned 200 on fresh production requests. Netlify retained the same quote form, nine fields and honeypot. Source needs data-netlify="true" netlify-honeypot="bot-field" on #qf. Netlify injects the hidden form-name on publish. Local Chromium at 390 and 1366 passed before and after processing including simulated validation, failure, retry and success. No live submission or email delivery test. No new form entries on either site.
- **Site 1 verification**. Confirmed Claude's 6b298a13ed1cff41a1cd1397 is current and robots, sitemap, key assets and forms are present. No duplicate deploy. No outbound contact or promotion changes.
- **Site 1 (Goodyear)**: the Netlify connector worked again, so the tested batch from 7–18 Dec is now **live** (robots.txt and sitemap.xml, screen-reader deal headings, WebP photos and video cover, heading order, contrast and underline fixes, ticker/call-bar landmarks, map name, countdown label, opening hours in structured data). No new edit today, so the 15-day backlog went out on its own. Why: those changes were sitting untested on the live server.
  Deployed as 6b298a13ed1cff41a1cd1397. Local and live checks at 1366px and 390px: check_live RESULT: OK (no console errors, no CSP violations), no overflow, both forms in the page; robots.txt and sitemap.xml now 200; security headers present; booking and enquiry forms still listed in Netlify. Previous deploy: 6b1471cebc18fc9af2ac1de0.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) show on the live site in the ticker and deals section. 9 days left.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute). Mirror checked: all 12 files came down, none empty, quote form in the page, two phone screenshots still have empty alt text. Netlify lists the quote form with 3 submissions (last 6 Dec).

## 2026-12-21
- **Site 1 (Goodyear)**: no new change today. The Netlify connector refused its sign-in again (15th day running), so the tested changes from 7–18 Dec are still not live (robots.txt still 404 live). Held back new edits until the waiting batch can be deployed. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready" and in the ticker; booking and enquiry forms still in the live page. 10 days left; the page hides them by itself after 31 Dec.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-20
- **Site 1 (Goodyear)**: no new change today. The Netlify connector refused its sign-in again (14th day running), so the tested changes from 7–18 Dec are still not live (robots.txt still 404 live). Held back new edits until the waiting batch can be deployed. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-19
- **Site 1 (Goodyear)**: no new change today. The Netlify connector refused its sign-in again (13th day running), so the tested changes from 7–18 Dec are still not live (robots.txt still 404 live). Held back new edits so the waiting batch doesn't keep growing untested on the live server. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-18
- **Site 1 (Goodyear)**: the business details Google reads (AutoRepair structured data) now include the opening hours already shown on the page (Mon–Fri 8:00–5:00, Sat 9:00–1:00, Sun closed). No visible change. Sitemap date 2026-12-18. Why: Google can show the right hours in search results.
  Tested locally at 1366px and 390px: check_live RESULT: OK (no console errors, no CSP violations), no overflow, both forms present, structured data parses. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (12th day running). Live site is still the old deploy, so the changes from 7–18 Dec are waiting (robots.txt still 404 live). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-17
- **Site 1 (Goodyear)**: the "how to book" video's cover picture is now a WebP copy (`site/media/how-to-book-poster.webp`, 27 KB, was a 53 KB JPG; same picture, same size; the JPG is kept). Sitemap date 2026-12-17. Why: a bit less to download on phones.
  Tested locally at 1366px and 390px: check_live RESULT: OK (no console errors, no CSP violations), no failed files, no overflow, both forms present, cover picture loads. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (11th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–17 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-16
- **Site 1 (Goodyear)**: the two links in the note under the Goodyear warranties section (goodyear.com.au/warranty and /promotions) are now underlined, via one selector added to the main stylesheet (generated section and promotions data not touched). Why: links no longer rely on colour alone (axe "link-in-text-block").
- **Site 1**: the offers ticker is now a named region and the phone Call/Book bar is a named navigation landmark ("Call or book"); it was a plain div, now a nav with the same class and buttons. Sitemap date 2026-12-16. Why: screen-reader users can find them; axe "region" warnings gone.
  Tested locally at 1366px and 390px: no console errors, no overflow, both forms present; full-page before/after screenshots differ only in the two underlines. axe now flags only the booking pop-up (#wiz, needs Harshil's OK). **NOT DEPLOYED**: the Netlify connector refused its sign-in again (10th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–16 Dec are waiting. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, no missing images, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-15
- **Site 1 (Goodyear)**: the green "Members save" badges in the detailing section are a shade darker (#0d7f45, the same green already used for member prices), so they pass the readability contrast standard (was 4.0:1, now 4.6:1). Why: easier to read on phones in sunlight; flagged by the automated accessibility check (axe).
- **Site 1**: the "Find my tyres" heading is now a level-2 heading (was level 3 straight after the main heading). Styles set so it looks the same: before/after screenshots at 1366px and 390px are pixel-identical. Sitemap date 2026-12-15. Why: tidy page outline for screen readers and search engines.
  Tested locally (served over http) at 1366px and 390px: no console errors, no overflow, both forms present; axe no longer flags contrast or heading order. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (9th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–15 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-14
- **Site 1 (Goodyear)**: the Google map now has a proper name for screen readers ("Map showing Goodyear Auto Care Hobart, 94–96 Brisbane St, Hobart TAS 7000") instead of just "Map". No visual change. Sitemap date 2026-12-14. Why: screen-reader users know what the map shows before they enter it.
  Tested locally at 1366px and 390px: no console errors, no overflow, both forms present. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (8th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–14 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page.

## 2026-12-13
- **Site 1 (Goodyear)**: the "Show all brands & products" button on phones now tells screen readers whether the list is open or closed (aria-expanded) and which list it controls. No visual change. Sitemap date 2026-12-13. Why: screen-reader users hear "collapsed/expanded" when they tap it.
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, button toggles correctly, both forms present. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (7th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–13 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site under "Get road-trip ready"; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, none empty, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-12
- **Site 1 (Goodyear)**: seven sub-headings that jumped from a main heading straight to the smallest level now sit at the right level (h4 to h3): "New customers", "Our members", "Part not in stock?", "What we check", "Pick your service", "Get your quote", "We do the rest". Their styles were extended to match, and before/after screenshots at 1366px and 390px are pixel-identical. Sitemap date 2026-12-12. Why: screen-reader users and search engines get a tidy page outline.
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, both forms present. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (6th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–12 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-11
- **Site 1 (Goodyear)**: the deals countdown is now marked as a timer with a label ("Time left until these deals end on 31 December 2026"). No visual change. Why: screen readers now say what the ticking numbers are, and don't announce every second. Sitemap date 2026-12-11.
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, both forms present. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (5th day running). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so the changes from 7–11 Dec are waiting (robots.txt still 404 on the live site). Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-10
- **Site 1 (Goodyear)**: the two "full terms" links in the Goodyear warranties section ("Goodyear's full warranty policy", "Full Tyre Protection Plan terms") and any promotion links there are now underlined. Done with one line in the main stylesheet, so the generated section and the promotions data were not touched. Sitemap date 2026-12-10. Why: links no longer rely on colour alone (last item flagged by yesterday's accessibility check apart from the booking pop-up).
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, both forms present. Committed on top of a727542. **NOT DEPLOYED**: the Netlify connector refused its sign-in again (4th day). Live site is still deploy 6b1471cebc18fc9af2ac1de0. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site; booking and enquiry forms still in the live page.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-09
- **Site 1 (Goodyear)**: the green "member price" notes in the tyre/parts shop ("Free alignment with 4 tyres", "FREE — no charge", "10% off", 46 spots) are a shade darker (#0d7f45), so they now pass the readability contrast standard (was 4.1:1, now 4.7:1). The "Terms and conditions apply" links and the footer terms links are now underlined, so they don't rely on colour alone. Sitemap date 2026-12-09. Why: easier to read on phones in sunlight and for people with low vision; found by an automated accessibility check (axe).
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, both forms present. Committed a727542 (on top of bf05b58 and e0e723f). **NOT DEPLOYED**: the Netlify connector never connected this run (3rd day). Live site is still deploy 6b1471cebc18fc9af2ac1de0. Next run: deploy main first.
- Still flagged by the accessibility check, not changed: the hidden booking pop-up can still be reached with the Tab key (that's the booking form, so it needs Harshil's OK); two links in the generated Goodyear section aren't underlined (that section is rebuilt by build_goodyear.py).
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down.

## 2026-12-08
- **Site 1 (Goodyear)**: the three homepage photos are now served as WebP (`site/media/hero-*.webp`, same pictures and size), about 200 KB lighter in total (794 KB to 592 KB); the JPGs are kept in the folder. Sitemap date updated to 2026-12-08. Why: the top of the page shows sooner on phones.
  Tested locally at 1366px and 390px: no console errors, no failed files, no overflow, both forms present. Committed bf05b58 (on top of yesterday's e0e723f). **NOT DEPLOYED**: the Netlify connector never connected again this run (2nd day). Live site is still deploy 6b1471cebc18fc9af2ac1de0, so yesterday's robots.txt/sitemap and deal-heading changes are also not live. Next run: deploy main first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site.
- **Site 2 (Hobart IT Services)**: not changed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; Netlify also unavailable). Mirror checked: all 12 files came down, quote form still in the page, two phone screenshots still have empty alt text.

## 2026-12-07
- **Site 1 (Goodyear)**: added `robots.txt` and `sitemap.xml` (both were missing; Google got a 404). Why: tells search engines the page exists and where the sitemap is.
- **Site 1**: the three deal headings now read "10% Off tyres", "20% Off labour", "Up to 25% Off detailing" to screen readers and search engines (hidden text; the big number is hidden from screen readers so it isn't read twice). No visual change. Why: before, the headings said only "Off tyres" etc.
  Tested locally at 1366px and 390px: no console errors, no overflow, both forms present. Committed e0e723f. **NOT DEPLOYED**: the Netlify connector needed signing in again and never connected this run. Live site unchanged (current deploy 6b1471cebc18fc9af2ac1de0). Next run: deploy this commit first.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show on the live site.
- **Site 2 (Hobart IT Services)**: not deployed (still waiting on Harshil's OK to restore the quote form's Netlify attribute; also Netlify unavailable). Mirror checked: all 12 files came down, quote form still in the page.

## 2026-12-06
- **Site 1 (Goodyear)**: the 7 outside links (Google reviews, Maps, Instagram, Goodyear Tyre Finder) now tell screen-reader users they "open in a new tab" (hidden text, no visual change). The Goodyear deals section was left alone (it is generated by tools/build_goodyear.py). Why: people using screen readers aren't surprised by a new tab.
- **Site 1**: shortened the Google description to 163 characters (it was 190 and got cut off in results). Same facts, minus "$850 Boost Membership", which is still on the page. Why: more of the line, including "Book online.", should now show in Google.
  Deployed as 6b1471cebc18fc9af2ac1de0 (check_live RESULT: OK; booking and enquiry forms still listed). Previous deploy: 6b13b8fd3e17d53fcbd98c18.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show under "Get road-trip ready".
- **Site 2 (Hobart IT Services)**: not deployed; still waiting on Harshil's OK to restore the quote form's Netlify attribute. Live site checked: all 12 files came down, no console errors, no overflow at 1366/390px, quote form still registered (0 submissions). Two phone screenshots still have empty alt text.

## 2026-12-05
- **Site 1 (Goodyear)**: added a "Skip to main content" link (it only appears when someone presses Tab) and a clear yellow-and-navy focus ring on links and buttons. Why: people who use a keyboard or switch device can see where they are on the dark sections, and can jump past the menu. No visual change for mouse and touch users.
  Deployed as 6b1320fde195ae8299f33b1a. check_live printed RESULT: OK, and the booking and enquiry forms are still listed. Previous deploy: 6b11d06e3a80877a3657e201.
- **Site 1, approved by Harshil in chat (5 Dec)**: deals section heading is now "Get road-trip ready" (same 10/20/25% deals to 31 Dec). Added the **Service + Mini Detail combo $279** (save $30, normally $309; not with other offers), booked as a general service with the combo noted. Tyre cleaning is now **"Make your wheels pop": all 4 for $120** (single tyre $40, members $25 a tyre); the booking estimate uses $120 for 4. Both added to the ticker, with links from the deals section. Ongoing, no end date.
  Deployed as 6b13b8fd3e17d53fcbd98c18 (check_live RESULT: OK; booking and enquiry forms still listed). Previous deploy: 6b1320fde195ae8299f33b1a.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show.
- **Site 2 (Hobart IT Services)**: not deployed; still waiting on Harshil's OK to restore the quote form's Netlify attribute. Live site checked: all files came down (10 images, page, favicon), no console errors, no overflow at 1366/390px, quote form still registered. Two phone screenshots still have empty alt text.

## 2026-12-04
- **Site 1 (Goodyear)**: added FAQ structured data (FAQPage) built word for word from the 12 questions already in the "Questions? Answered." section. Why: it helps Google and AI search tools pick up the answers on prices, the membership, roadworthies and pick-up.
- **Site 1**: the footer logo now has its own image address and loads only when someone scrolls down (lazy loading). Its size settings were also corrected to the real 480×173. Before, it waited for a script to copy the header logo. Why: one less job when the page first opens, and the logo still shows if the script fails.
  Deployed as 6b11d06e3a80877a3657e201. check_live printed RESULT: OK, and the booking and enquiry forms are still listed. Previous deploy: 6b107dfce830aeb61cdca37e.
- **Deals check**: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show.
- **Site 2 (Hobart IT Services)**: not deployed. It is still waiting on Harshil's OK to restore the quote form's Netlify attribute. The live site was checked:
  - All 11 files downloaded.
  - No console errors, and nothing spills off screen at 1366px or 390px.
  - The quote form is still registered.

## 2026-12-03
- **Site 1 (Goodyear)**: moved the 7 built-in fonts to `site/fonts/*.woff2` and the logo to `site/media/logo.webp`, resized from 882px to 480px wide, its display size. Preloaded the two main fonts. Fonts are cached for a year (`_headers`). The page dropped from 442 KB to 175 KB, with no visual change. Why: the page shows sooner on phones, and returning visitors re-use the cached fonts.
  Deployed as 6b107dfce830aeb61cdca37e (check_live RESULT: OK; booking and enquiry forms still listed). Previous deploy: 6b0f2db84552593d4d1d62ac.
- Deals check: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) still show.
- **Site 2 (Hobart IT Services)**: not deployed; still waiting on Harshil's OK to restore the quote form's Netlify attribute. Live site checked: all 11 files came down, no console errors, no overflow at 1366/390px, no broken images, quote form still registered. Still to do: 2 phone screenshots have empty alt text.

## 2026-12-02
- **Site 1 (Goodyear)**: the three homepage photos are now separate files in `site/media/` (hero-hilux/ranger/commodore.jpg) instead of being embedded in the page, and the first photo is preloaded. The page itself dropped from 1.5 MB to 0.44 MB. Same photos, no visual change. Why: the page shows sooner on phones, and Google rewards faster pages.
  Deployed as 6b0f2db84552593d4d1d62ac (check_live RESULT: OK; booking and enquiry forms still listed). Previous deploy: 6b0ddc7e4af6d774ebf2a277.
- Deals check: the workshop's own deals (10% off tyres, 20% off labour, up to 25% off detailing, to 31 Dec 2026) are still showing.
- **Site 2 (Hobart IT Services)**: not deployed. It is still waiting on Harshil's OK to restore the quote form's Netlify attribute. The live site is healthy: no console errors, no overflow, quote form registered. Ready once he says yes: 2 of 9 images need alt text, plus the SEO pack prepared on 1 Dec.

## 2026-12-01
- **Site 1 (Goodyear)**: added AutoRepair structured data (name, legal name, address, phone, email, map, Instagram, Afterpay; all already on the page). Opening hours were left out because the page code marks them "CONFIRM WEEKDAY HOURS". Why: helps Google show the business correctly in local results.
- **Site 1**: added a share image (`site/media/og-image.jpg`, made from the site's own logo, address and phone) and og:image/twitter tags. Why: links shared on Facebook, Messenger or SMS showed no picture.
  Deployed as 6b0ddc7e4af6d774ebf2a277 (check_live RESULT: OK, booking + enquiry forms still listed). Previous deploy: 6b051b7f4dbd50e3d92eed3d.
- **Site 2 (Hobart IT Services)**: prepared canonical, share tags and image, ProfessionalService structured data, robots.txt and sitemap.xml. **Not deployed.** The live HTML has Netlify's `data-netlify` form attribute stripped, so redeploying a mirror would drop the quote form's registration. Restoring that attribute counts as a form change and needs Harshil's OK first. Current deploy: 6b0d546203ebcd3da9c83a7c.

## Standing rules from Harshil
- 2026-12-01: never put a "4th tyre free" / buy-3-get-1 tyre offer on the website, and do not propose one.
