# Waco Water Damage Restoration — Lead Generation Site

Static site for Lead Smart Inc, rank-and-rent, Waco, Texas, Water Damage Removal.
Built: 23 Dec 2026. Owner: Sunera Sandaruwan, sunerasandaruwan1@gmail.com.
Status: DEPLOYED live 24 Dec 2026 at https://waco-water-damage.netlify.app/ (Netlify project waco-water-damage, renamed 24 Dec 2026 from sunny-pie-36df49, GitHub Sunera25/waco-water-damage-restoration, branch main). No tracking number yet. Do not send
homeowners to this site until the Lead Smart tracking number is in place.

## Lead Smart approval requirements, 25 Dec 2026

Lead Smart Support emailed 25 Dec 2026 (info@leadsmartinc.com). The email
checked the link on the application (waco-water-damage.netlify.app) and
said:

- A custom domain is REQUIRED before approval. A free subdomain such as
  .netlify.app, .pages.dev, .workers.dev, or .chatgpt.site cannot be
  approved. The custom domain is the gate to approval, not a purchase
  after the first paid call. The $0 start plan is dead as written.
- The site must be live on that custom domain with a Privacy Policy, a
  Terms of Service page, a dedicated Disclaimer page, and a clear referral
  disclosure stating that the site connects callers with independent
  third-party service providers.

- Privacy Policy: done, live since 23 Dec 2026.
- Terms of Service: added 26 Dec 2026, `terms-of-service.html`, effective
  26 Dec 2026, operator Sunera Sandaruwan.
- Disclaimer: added 26 Dec 2026, `disclaimer.html`, dedicated page,
  effective 26 Dec 2026, operator Sunera Sandaruwan.
- Referral disclosure, exact sentence used in the footer of every page,
  in the hero of the home, About, Terms of Service and Disclaimer pages,
  and in a Referral Disclosure section of the Privacy Policy:
  "This site connects callers with independent third-party service providers."
- Site is still on https://waco-water-damage.netlify.app/ until a custom
  domain is bought. Do NOT reply to Lead Smart with the Netlify subdomain
  as the finished site, and do NOT claim the custom domain requirement is
  met until the custom domain is live and the site is deployed on it.

What remains: buy a custom domain for about $12 a year, point it to
Netlify, replace waco-water-damage.netlify.app with the new domain
everywhere in this folder, uncomment the 301 redirect in `netlify.toml`,
redeploy, then reply to Lead Smart Support with the new URL.

## What is in this folder

16 HTML pages, plus `styles.css`, `sitemap.xml`, `robots.txt`, `netlify.toml`.

| File | Page |
|---|---|
| `index.html` | Home: Water Damage Restoration in Waco, TX (1,141 visible words) |
| `emergency-water-damage-restoration-waco-tx.html` | Emergency, 24/7 (1,016 words) |
| `flood-damage-restoration-waco-tx.html` | Flood Damage Restoration (929 words) |
| `water-damage-removal-waco-tx.html` | Water Damage Removal (929 words) |
| `burst-pipe-water-damage-waco-tx.html` | Burst Pipe Water Damage (925 words) |
| `water-extraction-and-drying-waco-tx.html` | Water Extraction and Drying (899 words) |
| `ceiling-leak-water-damage-waco-tx.html` | Ceiling Leak Water Damage (920 words) |
| `basement-flooding-waco-tx.html` | Basement Flooding (917 words) |
| `water-damage-after-a-storm-waco-tx.html` | Water Damage After a Storm (932 words) |
| `mold-after-water-damage-waco-tx.html` | Mold After Water Damage, information only (938 words) |
| `service-areas.html` | Service Areas, 10 towns and 9 ZIPs (898 words) |
| `about.html` | About, lead-generation disclosure (558 words) |
| `contact.html` | Contact, Netlify Form, hours 24/7 (331 words) |
| `privacy-policy.html` | Privacy Policy, effective 23 Dec 2026 (552 words, plus a Referral Disclosure section added 26 Dec 2026) |
| `terms-of-service.html` | Terms of Service, effective 26 Dec 2026 (1,161 article words) |
| `disclaimer.html` | Disclaimer, dedicated page, effective 26 Dec 2026 (870 article words) |

Every service page has one H1 with the keyword, 2–4 H2s, a unique title tag
and meta description, 5 FAQs with FAQPage schema, a call to action above the
fold and at the bottom, and related-page links. Home has 6 FAQs. Service Areas
has 4 FAQs. Schema: ProfessionalService on home, Service schema on the 9
service pages, FAQPage on 11 pages, BreadcrumbList on all 16 pages.

## Payout re-check, 23 Dec 2026 — read this first

Last verified, 22 Dec 2026: Water Damage Removal in Waco, TX, **$182.50 in
9 ZIPs: 76701, 76702, 76703, 76704, 76705, 76706, 76707, 76708, 76710**.
An earlier stricter check on the same day found $182.50 in only 6 of those
9 ZIPs, so the 9-ZIP figure was already a borderline pass.

Re-check attempted today, 23 Dec 2026: the public payout file
(`https://affiliate-bid-coverage.leadsmartinc.com`) was fetched and still
lists Water Damage Removal as an active offer, top payout $497.50 nationally
(Phoenix, AZ), data updated 2 days ago. The page itself warns that payouts
change through the day and fewer buyers are active outside 8am–5pm CST.
**The Waco ZIP-level rows could NOT be re-verified in this build session:**
the page defaults to a top-payout sort and its filters are JavaScript-driven,
and a direct data-API attempt timed out and needed an approval that timed
out, so it was not retried.

Do not treat $182.50 as guaranteed today. Before submitting the Lead Smart
application, and before buying a domain, re-check the payout file during
8am–5pm CST and record the live Waco ZIPs and payout that day. If live
coverage drops below 3 ZIPs, or the payout drops below $35, stop and
re-validate before spending anything. The niche has NOT been changed on
the basis of today's partial check.

## Deploy to Netlify, $0 start

1. Go to Netlify, Sites, "Add new site", "Deploy manually". Drag this whole
   folder onto the drop zone. No build command, no build settings. Publish
   directory is the folder itself.
2. Netlify gives a subdomain, for example
   `waco-water-damage.netlify.app`. The site files currently use
   that address as the canonical base. If Netlify assigns a different
   subdomain name, replace it everywhere with the command in "Custom domain"
   below, using the assigned subdomain as the new address.
3. Check every page loads, then check the contact form: submit a test
   message. Netlify Forms only works once the site is deployed on Netlify.
   Form submissions go to sunerasandaruwan1@gmail.com.
4. Submit `sitemap.xml` to Google Search Console and Bing Webmaster Tools
   on day 1. Verify the site in Search Console first.
5. SSL is on by default on Netlify. Check the padlock on every page.

## Replace the phone placeholder (do this when Lead Smart approves)

The Lead Smart tracking number is NOT in this site yet. Application status
is "received", not approved. Every call button shows the placeholder
`[LEAD SMART TRACKING NUMBER]`, and every `tel:` link uses the token
`LEADSMARTTRACKINGNUMBER`. No real US phone number is anywhere in the site,
and Sunera's personal Sri Lanka number is not on the site.

When the tracking number arrives, run these two replacements in every
`.html` file in this folder, then redeploy:

1. Replace `LEADSMARTTRACKINGNUMBER` with the tracking number in digits
   only, for example `12145550134`, no spaces, no dashes, no plus sign.
   That fixes every `tel:` link.
2. Replace `[LEAD SMART TRACKING NUMBER]` with the tracking number in
   display form, for example `(214) 555-0134`. That fixes every visible
   call button and the contact page.

Optional, same step: add the tracking number as `"telephone"` inside the
ProfessionalService schema on `index.html` and the Service schema on the
9 service pages. The schemas currently have no telephone field, so nothing
breaks if this step is skipped.

Test after replacing: tap a call button on a phone, check it dials the
Lead Smart tracking number, and check the number is answered 24/7.

## Custom domain, REQUIRED before Lead Smart approval (25 Dec 2026)

The $0 start plan is dead as written. Lead Smart requires a custom domain
before approval, so buy the domain NOW, before replying to Lead Smart,
not after the first paid call. Do NOT buy a domain until the Waco coverage
is re-checked during 8am to 5pm CST on Mon 28 Dec, per the payout note
below, and stop if coverage drops below 3 ZIPs or payout below $35.

1. Buy a `.com` domain for about $12 a year, for example
   WacoWaterDamage.com, WaterDamageWacoTX.com, or WacoWaterDamageRestoration.com.
   No hyphen if possible.
2. In Netlify, Site settings, Domain management, add the custom domain and
   point the domain DNS to Netlify as Netlify instructs.
3. Replace the old subdomain address everywhere in this folder with the new
   domain, including canonical links, sitemap, robots.txt, and schema URLs.
   From inside this folder, run:
   `find . -type f \( -name '*.html' -o -name '*.xml' -o -name '*.txt' \) -exec sed -i 's/waco-water-damage.netlify.app/NEW-DOMAIN-HERE/g' {} +`
   Replace `NEW-DOMAIN-HERE` with the new domain, without `https://`.
4. In `netlify.toml`, uncomment the `[[redirects]]` block and replace
   `www.example.com` with the new domain, so the old subdomain 301-redirects
   to the new domain. That preserves most of the ranking.
5. Redeploy, then update the URL in Lead Smart, Google Search Console, and
   any directories, all on the same day.

## Lead Smart application — what to fill in

- Service choice: Water Damage is NOT in the application dropdown
  (20 options, verified 23 Dec 2026, closest is Biohazard Cleanup, which is
  not the same service). Select **General / not sure**, not Plumbing, and
  ask Lead Smart which option maps to Water Damage Removal in Waco.
- Traffic sources: **Website / SEO only**. Do not check Facebook
  Marketplace, Google Business Profile, Paid Ads, Social Media, or Other.
- Website URL: paste the live Netlify site URL from the deploy step above.
- Email: sunerasandaruwan1@gmail.com. Payout account name: K D S Sandaruwan.
- Payout method: Bank in another country. Payout email field: put
  sunerasandaruwan1@gmail.com. Do not put a full bank account or routing number.
- Government ID and a selfie holding the ID are required uploads.
- Do not submit a second application: status was already "received" when
  checked 23 Dec 2026 at 02:35 Colombo. If this is the same application,
  update it or wait for review instead of submitting again.

Still unconfirmed with Lead Smart, ask before or at application time:
billable rule for Waco Water Damage (pay-per-call with a minimum call
duration, usually 90 seconds, or pay on appointment), wire fee and minimum
for Sri Lanka, and tax form (likely W-8BEN).

## Compliance notes

- No banned words in site copy, checked by script: "same day", "free",
  "discounts", "guarantees", "deals". The word "freeze" / "freezing" appears
  on the burst pipe page in the ordinary sense of frozen pipes; the check
  is word-boundary, so that is not the banned word "free".
- No first-person provider language in site copy, checked by script: no
  "I", "we", "us", "our" as words. All copy is third person, for example
  "Local water damage professionals in Waco" and "Call this number to get
  a quote."
- No fake jobs, reviews, testimonials, address, or Google Business Profile.
  No copied photos, logos, or phone numbers. No images at all in this build,
  by design; licensed stock photos can be added later with alt text.
- The mold page is information only. There is no Lead Smart mold removal
  offer in Waco, and the page says so.
- Lead Smart's own customer script is: "I do advertising for local
  contractors. Please call the number to get a quote." The site paraphrases
  that in third person, because the site copy must not use "I". Sunera
  should use Lead Smart's exact wording when speaking to a customer
  directly, not the site's paraphrase.
- No Facebook Marketplace, no paid ads, no link farms, no Craigslist, no
  text or email marketing, no telemarketing. Traffic is Website / SEO only.

## Verification, run on this build

- All 16 pages + styles.css + sitemap.xml + robots.txt + netlify.toml
  served locally and returned HTTP 200 with the correct title.
- 0 errors from the build checks: unique titles (16/16), unique meta
  descriptions (16/16), one H1 per page, required CTA text on every page,
  FAQPage on 11 pages, Service schema on 9 pages, ProfessionalService on
  10 pages, BreadcrumbList on 16 pages, sitemap lists all 16 pages,
  phone placeholder on all 16 pages, 0 real phone numbers, 0 banned words,
  0 first-person words in visible copy.
- Word counts: service pages 899–1,016 visible words each (target 800–1,500),
  home 1,141, service areas 898, about 558, contact 331, privacy 552, terms of service 1,161 article words, disclaimer 870 article words.

## Remaining nits and open items

- No photos. The site is text only. Add licensed stock photos later if
  wanted, with alt text like "water damage restoration Waco TX".
- The contact form action reloads `/contact.html` after submit. Netlify
  intercepts the submit and shows its own confirmation. Test it after deploy.
- The site must not be shown to homeowners as a working call site until the
  Lead Smart tracking number replaces the placeholder.
- Waco payout must be re-checked during 8am–5pm CST before the application
  is submitted (see "Payout re-check" above).
- Lead Smart service choice for Water Damage is still unconfirmed in
  writing. Use General / not sure and ask them.
- Day 90 kill rule from the starter plan still applies: if the site is not
  in the top 20 for "water damage restoration Waco TX" or "water damage
  removal Waco TX" with at least 1 qualified call, or at least 5 total calls
  with 2 over 90 seconds, by Day 90, stop and pivot to Longview Mold or
  Tyler Mold as site 2.

## Related files

- Requirements: `~/workspace/your_files/LeadSmart_Waco_Site_Requirements.md`
- Starter plan: `~/workspace/your_files/LeadSmart_Waco_Water_Damage_Starter_Plan.md`
- Full scan detail: `~/memory/topics/lead-smart.md`
