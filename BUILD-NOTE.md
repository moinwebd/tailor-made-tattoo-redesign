# BUILD NOTE — Tailor Made Tattoo redesign demo

**Business:** Tailor Made Tattoo — tattoo & piercing studio, Woolloongabba, Brisbane QLD, Australia
**Own site:** https://www.tailormadetattoo.com.au/ (homepage + /piercing page opened live 4 Dec 2026)
**Demo folder:** `~/workspace/redesign-demos/tailor-made-tattoo/`
**Status:** Files only — NOT published, NO repo created, NO email sent.

## Design direction — "Ink & Paper" (tattoo-poster editorial)

Chosen before coding, per the pro-standards skill. A tattoo studio lives on
ink, so the design is built like a tattoo flash sheet / gig poster, not a
corporate template:

- **Palette (3 max):** bone paper `#F2EDE4`, black ink `#141210`, one blood-red
  accent `#B01E24` used sparingly (numbers, prices, rules). Dark ink sections
  alternate with paper sections.
- **Type:** Oswald (condensed display, uppercase, poster feel) + Inter (body) +
  JetBrains Mono (eyebrow labels "01 // SERVICES", prices, hours). Oversized
  stacked hero type — "TAILOR / MADE / TATTOO" with an outlined middle line.
- **Layout rhythm:** asymmetric editorial — giant hero type + side stat rail,
  red marquee strip of styles, numbered service rows (not cards), piercing
  prices laid out as a "flash sheet" grid with small SVG jewellery icons,
  big quote blocks on Reviews, hours table on Contact.
- **Signature motion:** marquee strip + staggered IntersectionObserver reveals
  + hero clip/line reveals; `prefers-reduced-motion` disables animation.
- **No photos anywhere:** the studio's own homepage has NO images at all, and
  the task forbids stock photos, other studios' photos and hotlinking. The
  visual is type, rule lines and hand-drawn SVG line-art only (needle + thread
  motif in the hero, ring/stud/barbell icons in the flash sheet, TM monogram
  favicon). No gallery page was built — there is no portfolio work to show
  without inventing it, and a fake gallery would misrepresent the studio.
- **No artists.html page:** the studio's own site names NO individual tattoo
  artists (only "a roster of experienced tattoo artists" + piercer Rachel D.).
  Directory lists name several artists, but per the content rule those are
  NOT used as a roster page. Rachel D. (piercer, on the own site) is profiled
  on Services/About; founder Peta Jameson is named on About with sources.

## Pages (5)

1. `index.html` — hero, marquee, 4 service rows, Why Tailor Made (own-site
   bullets), accessibility, location, 2 review teasers, CTA.
2. `services.html` — custom tattoos + styles; piercing with the FULL price
   list from the own site (29 items, flash-sheet grid) + aftercare; cosmetic
   prices; paramedical; jewellery.
3. `about.html` — 10+ years at one address, founder Peta Jameson, piercer
   Rachel D., accessibility, location/served suburbs, press quotes.
4. `reviews.html` — 4.9★ / 335+ Google reviews, 10 real quoted reviews with
   reviewer name, date and source.
5. `contact.html` — NAP, hours table, directions link, demo form (submit is
   blocked with a clear "nothing was sent" message + real phone/email).

Every page: disclaimer banner (top) + disclaimer in footer, link to
https://moinweb.info; 1 h1; unique title/meta/OG; JSON-LD TattooParlor
schema; semantic HTML; SVG icons only, zero emoji.

## Facts used + sources

| Fact | Source |
|---|---|
| 43 Annerley Road, Woolloongabba QLD 4102; Tue–Sat 11:00–17:30; walk-ins; Sun–Mon private bookings only; phone 0423 176 620; email infotailormadetattoo@gmail.com | Own site homepage (fetched 4 Dec 2026) |
| "Established… over 10yrs… at 43 Annerley road since the beginning"; custom tattoos, piercing, cosmetic & paramedical; styles black & grey realism, ornamental, fineline; accessibility (wheelchair access, secure parking, semi-private spaces, height-adjustable beds); served suburbs CBD, South Brisbane, Kangaroo Point, Greenslopes, Coorparoo, Camp Hill | Own site homepage |
| Piercer Rachel D.; "Say Something Sharp" Wed–Sat; saysomethingsharp@gmail.com; titanium-grade jewellery; single-use needles; full 29-item piercing price list; 8-week healing, 5-week check-up; aftercare rules; studio line (07) 3844 3268 | Own site /piercing page (fetched 4 Dec 2026) |
| 4.9★, 335 Google reviews | Google Business Profile via getinked.net (updated June 2026) |
| 10 review quotes (Chelsea, Rafael, phut, Rob, Lisa, Alex, Bernice, Lacey; Nathan & Kristy Zanatta, Cypress Reeves) with dates | Public Google reviews republished on au.oceaniabiz.com and iloveaussie.com |
| Founder Peta Jameson; "one of the best" (Urban List); "Founder, Peta Jameson welcomes any first-timers" (Tatt Lab); Sam Walters 17+ yrs (Urban List) | theurbanlist.com, tattlab.com.au |
| Cosmetic prices: ombre/powder brows $600, lip blush $550, touch-up (2–4 wks) $220, areola re-pigmentation from $300 | inklocate.com, stated as "pricing from the studio's website" — NOT directly fetched from the own site (see flags) |
| Tattoo from $100 + deposit; free touch-ups within 4 months for custom tattoos | thebestbrisbane.com; tattlab.com.au |
| "Ask everyone you know… at least a quarter of them will say Tailor Made" | The Urban List, 10 of Brisbane's Best Tattoo Studios |

## What could NOT be verified

- **Cosmetic prices** were not fetched directly from the own site (no cosmetic
  subpage URL surfaced in search); they come via inklocate, which says they
  are from the studio's website. Treat as "to confirm at booking" — the demo
  says so on the page.
- **Tattoo $100 starting rate + free 4-month touch-ups** are from editorial
  guides (thebestbrisbane, Tatt Lab), not the own site. Same caveat on-page.
- **Review count:** 335 (getinked, June 2026) vs 347 (brisbane10, undated).
  Demo uses "335+" and notes the count grows.
- **Artist roster:** directory sources (inklocate) list Sammy Winks, Mana Tyne,
  Tyler Dawn, Devan, plus review-named artists (Sam, Edward, Bonnie, Hana,
  Levi, Rhys, Connor, Rach, Sam Walters). NONE appear on the studio's own
  site, so no artist roster is shown in the demo. If Moin/Peta confirm names,
  an artists page can be added.
- **Piercing-page portfolio images:** the own /piercing page says "IMAGES ABOVE
  ARE EXAMPLES OF OUR PIERCERS WORK" — so the piercing page does carry some
  images, even though the homepage has none. Binary images could not be
  retrieved in this build environment (text fetch only), so none are included.
  If the parent agent can download them via a browser, they could be added to
  `assets/images/` and placed with the piercing section — they are the
  studio's own work, so they are allowed.

## FLAGS for Moin

1. **Founder spelling — Jameson vs Jamieson.** The Urban List and Tatt Lab
   both write "Peta Jameson". inklocate writes "Peta Jamieson". The studio's
   own site does not print her surname anywhere I could fetch. The demo uses
   **Jameson** (two independent editorial sources) and flags the conflict on
   the About page. Confirm with Peta before outreach.
2. **Postcode conflict — 4102 vs 4101.** Own site says **4102**; several
   directories (inklocate, getinked, brisbane10) say 4101. Demo uses 4102
   (own site wins). Worth one glance at Google Maps before sending.
3. **No portfolio on the current site is the whole pitch** — the demo shows
   the studio's own words, prices and reviews in a design that finally looks
   like a tattoo studio, but it deliberately contains NO portfolio images,
   because the studio's site has none to reuse and stock/fake work is banned.
   The outreach email should offer to build the gallery from the studio's own
   Instagram/work once Peta replies — that is the honest next step, not a
   weakness to hide.
4. **Second phone (07) 3844 3268** appears only on the piercing page (aftercare
   section). Included on Contact as "studio line" — if it is outdated, remove.

## Self-review (skill §4 checklist)

- [x] No generic AI-template section; skeleton is editorial/poster, distinct
      from recent demos (no hero + 3 cards, no slider, no FAQ).
- [x] Design follows the niche (ink/paper, flash sheet, marquee of styles).
- [x] Zero emoji; all icons inline SVG, consistent 2px stroke.
- [x] Copy is the business's own or sourced + cited; nothing invented.
- [x] Staggered reveals, hover states, reduced-motion respected.
- [x] Display/body/mono type pairing, visible scale.
- [x] Mobile-first CSS; 360px single-column, no horizontal scroll (verified
      by code inspection — no fixed widths, grids collapse at breakpoints).
- [x] 1 h1 per page, heading order, alt/aria on SVGs, focus states, contrast
      (ink on bone ~15:1; red on bone ~5.9:1 for large/display text).
- [x] Unique title/meta/OG/JSON-LD per page; all internal links valid
      (checked by script below).
- [x] Disclaimer twice per page (banner + footer) with moinweb.info link.
- [x] 5 pages only — no artists/gallery page, because no own-site content
      exists for one.
