# Tint Addicts — Demo Marketing Site

Demo-first marketing site for **Tint Addicts**, an owner-operated automotive window tint shop in **Winter Haven, FL** (Polk County). Built by Wilson Innovations to pitch a clean, modern site — the business currently has **no website**. Owner: **Chris**.

## Live
- https://wilsoninnovations.net/tint-addicts/ (GitHub Pages; github.io URL redirects)

## Business facts used (from their Google Business Profile — nothing invented)
- Phone: (407) 391-4110 — `tel:+14073914110` / `sms:+14073914110`
- Address: 820 Cambridge Dr, Winter Haven, FL 33881
- Rating: 4.9 stars across 56 Google reviews (shown; ≥4.4 threshold met)
- Hours: Monday–Saturday 9:00 AM – 6:00 PM, Sunday Closed (normal hours — no softening needed)
- Services referenced only from real reviews/photos: automotive window tint (cars/trucks/SUVs),
  smoked tail lights & accent tint, custom/specialty glass (incl. a home mini-fridge glass house call),
  heat & UV rejection, privacy/shade options. Chris referenced factually only — no owner-personality section.
- GBP primaryType is "Car repair and maintenance service"; reviews are 100% window tint / tail lights /
  novelty glass, so the site is positioned as auto window tint.

## Reviews (verbatim, lightly normalized; first name + last initial)
Nico Z., Stanly L., Tom, C., Cruz S. — all 5-star, pulled from Google. Tom's line is used in the pull-quote divider.

## Design — TIER 2 "Night Shift" showpiece
- Palette: **deep near-black + charcoal with a vivid hot-magenta accent** ("smoked glass, turned up").
  Distinct from every tint sibling — G&B (parallel build) lime-green, Sarasota copper, Kool-Kote arctic-cyan,
  DJs crimson, Peduzzi platinum, Magic violet, Alley Cat acid-green, Bayou teal, Thee-Tint amber-gold,
  Nicks electric-blue, etc.
- Fonts: **Secular One** (display) + **Heebo** (body/UI), via Google Fonts — no tint sibling uses this pair.
- Living hot-magenta aurora background (3 drifting blurred blobs) + film-grain overlay, disabled under
  reduced motion / simplified on small screens.
- Gradient text fills on headline words, giant outlined ghost "TINT" behind hero, glass cards with glow
  edges, gradient magenta CTAs with shine sweep, one-shot blur/transform scroll reveals (all reduced-motion gated).
- Sections: sticky glass header (icon-only call button ≤600px, flush right), hero (full stack visible with no
  scroll at 1440×900 and 1366×768), glass stat band, benefits grid, "the work" feature, tail-lights/glass
  feature, services grid, review pull-quote divider, reviews grid, visit/location + hours, CTA band, footer.
- No contact form, no bottom call bar, no owner-personality section, no invented facts/prices/licenses.

## Images — ALL OWN GOOGLE BUSINESS PROFILE PHOTOS
All 10 GBP photos are authored by "Tint Addicts" (real work). 7 were selected, re-encoded with PIL to ≤350KB,
and visually verified against their alt text:
- `hero.jpg` — white Honda Civic + branded "TINT ADDICTS" trailer (p00)
- `charger.jpg` — charcoal Dodge Charger Scat Pack, pink lip (p08)
- `taillights.jpg` — blue Honda with smoked tail lights (p05)
- `jeep.jpg` — dark Jeep Grand Cherokee, divider bg (p09)
- `bmwx3.jpg` — blue BMW X3, CTA bg (p04)
- `outlander.jpg` — silver Mitsubishi Outlander in bay (p06)
- `bmwe36.jpg` — teal BMW E36 in shop (p02)

**No stock / Unsplash imagery was used at all** — so no stock IDs are introduced to the portfolio
(the global Unsplash dedup grep is moot for this build; nothing to collide with the parallel G&B build).
Painted-phone check: the only visible branding is the blurred/illegible trailer text in the hero photo;
no conflicting phone number appears. Ship GBP-only (407) 391-4110.

## Technical
- `noindex` meta (DEMO — remove when live; see comment in `<head>`)
- Open Graph + Twitter `summary_large_image`, absolute og:image (hero) at the live URL
- AutomotiveBusiness JSON-LD (phone, address, hours, 4.9/56 aggregateRating)
- Semantic HTML, alt text, AA-minded contrast, reduced-motion reveals, lazy-loaded images, works from `file://`
- Verified with puppeteer-core + Edge at 390px and 1440px: zero horizontal overflow; hero stack fully visible
  with no scroll at 1440×900 and 1366×768.
