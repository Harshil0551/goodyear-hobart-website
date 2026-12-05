# Improvement log

Small daily website improvements. Newest first.
Rollback: redeploy the "previous deploy" listed for that day in Netlify.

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
