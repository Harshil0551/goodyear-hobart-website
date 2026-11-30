# Improvement log

Small daily website improvements. Newest first.
Rollback: redeploy the "previous deploy" listed for that day in Netlify.

## 2026-12-01
- **Site 1 (Goodyear)**: added AutoRepair structured data (name, legal name, address, phone, email, map, Instagram, Afterpay; all already on the page). Opening hours were left out because the page code marks them "CONFIRM WEEKDAY HOURS". Why: helps Google show the business correctly in local results.
- **Site 1**: added a share image (`site/media/og-image.jpg`, made from the site's own logo, address and phone) and og:image/twitter tags. Why: links shared on Facebook, Messenger or SMS showed no picture.
  Deployed as 6b0ddc7e4af6d774ebf2a277 (check_live RESULT: OK, booking + enquiry forms still listed). Previous deploy: 6b051b7f4dbd50e3d92eed3d.
- **Site 2 (Hobart IT Services)**: prepared canonical, share tags and image, ProfessionalService structured data, robots.txt and sitemap.xml. **Not deployed.** The live HTML has Netlify's `data-netlify` form attribute stripped, so redeploying a mirror would drop the quote form's registration. Restoring that attribute counts as a form change and needs Harshil's OK first. Current deploy: 6b0d546203ebcd3da9c83a7c.

## Standing rules from Harshil
- 2026-12-01: never put a "4th tyre free" / buy-3-get-1 tyre offer on the website, and do not propose one.
