# Relico SEO/GEO Improvement Log

Cadence: 1 article / 2 days. Check this file first to avoid cannibalization and to rotate categories.

## Coverage map (as of 2026-11-17)
- Furniture: 4 posts (well covered, avoid)
- General ID / valuation / app-intent (pseo): ~12 posts (saturated)
- Silver: hallmarks (1)
- Toys: 1
- Glass: 2 (pseo)
- Porcelain: NEW (this entry)
- Gaps / backlog: jewelry hallmarks & costume jewelry, antique clocks/watches, pottery vs porcelain, coins/militaria, cameras, rugs, art prints/lithographs, regional hallmark guides (British silver date letters), Sri Lanka/South Asia antiques

## Log
| Date | Slug | Primary keyword | Category | Notes |
|---|---|---|---|---|
| 2026-11-17 | antique-porcelain-marks-identification-guide | antique porcelain marks | Porcelain | 1,430 words, table, FAQ x5, links to fake-vs-real, marks-decoding, price, glass. Image reused (no network to verify new Unsplash IDs). |

## Notes / next steps
- No analytics access (no GA MCP). GA is G-K8VF3WQQ8W; review Search Console manually and record top pages here.
- Next topic suggestion: "Antique Jewelry Hallmarks and Gold Marks" (jewelry gap), then cross-link from silver hallmarks post.
- Consider unique imagery per post; several posts share the same Unsplash image.

## 2026-11-17 SEO consolidation (see data/seoLayer.ts)
- 15 thin/overlapping posts removed from the index and 301-redirected (next.config.ts) to pillars: valuation guide, photo guide, furniture styles guide, glass beginners guide.
- Expanded: silver hallmarks, real-vs-fake, marks & symbols, vintage glass.
- Added cluster-based related articles, auto FAQPage + BreadcrumbList JSON-LD, real dateModified, "Updated" label, single author (Isuru).
- Sitemap uses real post dates; stale public/sitemap-static.xml deleted.
- Rule going forward: do not publish a new URL if it duplicates an intent in the clusters; expand the pillar instead.

## 2026-11-17 (second run)
| 2026-11-17 | antique-jewelry-hallmarks-gold-marks-guide | antique jewelry hallmarks | Jewelry | ~1,700 words, 2 tables, FAQ x5, links to silver hallmarks, real-vs-fake, valuation. Added to "marks" cluster. Unsplash image 1515562141207 unverified (no network). |
- Backlog next: antique clocks/watches, pottery vs porcelain, British silver date letters, rugs, lithographs, Sri Lanka/South Asia antiques.

## 2026-11-23
| 2026-11-23 | how-to-identify-antique-clocks-guide | how to identify antique clocks | Horology | ~1455 words, table, FAQ x5, links to marks, furniture, real-vs-fake, valuation, photo. Added to collectibles cluster. Image unverified (no network). |
- Backlog next: pottery vs porcelain, British silver date letters, rugs, lithographs, cameras, Sri Lanka/South Asia antiques. Still no analytics access.

## 2026-11-25
| 2026-11-25 | how-to-identify-antique-rugs-guide | how to identify antique rugs | Textiles | ~1,400 words, table, FAQ x5, links to real-vs-fake, photo, valuation. New category (textiles). Image reused from clocks post (no network to verify a rug image; replace with unique rug art). Added to collectibles cluster. |
- Backlog next: pottery vs porcelain, British silver date letters, lithographs/prints, cameras, coins, Sri Lanka/South Asia antiques. No analytics access still.

## 2026-11-25
| 2026-11-25 | how-to-identify-antique-rugs-guide | how to identify antique rugs | Textiles | ~1,400 words, table, FAQ x5, links to real-vs-fake, photo, valuation. New category (textiles). Image reused from clocks post (no network to verify a rug image; replace with unique rug art). Added to collectibles cluster. |
- Backlog next: pottery vs porcelain, British silver date letters, lithographs/prints, cameras, coins, Sri Lanka/South Asia antiques. No analytics access still.

## 2026-11-29
| 2026-11-29 | british-silver-date-letters-how-to-date-hallmarked-silver | british silver date letters | Silver | ~1,330 words, 2 tables, FAQ x5, checklist; links to silver hallmarks, real-vs-fake, valuation, jewelry hallmarks, marks decoding. Added to marks cluster (cross-links to/from silver hallmarks via cluster related blocks). Image reused from silver post (no network). |
- Backlog next: pottery vs porcelain, lithographs/prints, cameras, coins, Sri Lanka/South Asia antiques. Still no analytics access; unique imagery per post still outstanding.

## 2026-12-01
| 2026-12-01 | pottery-vs-porcelain-how-to-tell-the-difference | pottery vs porcelain | Porcelain/Ceramics | ~1,150 words, table, checklist, FAQ x5, links to porcelain marks, price, real-vs-fake, photo. Added to marks cluster. Image reused (no network). |
- Backlog next: lithographs/prints, cameras, coins, Sri Lanka/South Asia antiques. Still no analytics access.

## 2026-12-03
| 2026-12-03 | antique-prints-identification-engraving-etching-lithograph | antique prints identification | Prints | ~1,250 words, table, checklist, FAQ x5, links to is-something-antique, valuation, real-vs-fake. Added to collectibles cluster. Image reused (no network). |
- Backlog next: cameras, coins, Sri Lanka/South Asia antiques. Still no analytics access.

## 2026-12-05
| 2026-12-05 | how-to-identify-antique-coins-guide | how to identify antique coins | Coins | ~2,079 words, 2 tables (era manufacturing methods + Sheldon 1-70 grading), mint marks (US/UK/Commonwealth/EU/non-Western), non-destructive metal tests, counterfeit detection, checklist, FAQ x5, 5 internal links (is-something-antique, marks-decoding, silver-hallmarks, real-vs-fake, valuation). Custom workbench artwork saved to `public/blog/how-to-identify-antique-coins.jpg`. Added to collectibles cluster. |
- Site & conversion improvements shipped:
  - Fixed `next.config.ts` `images.remotePatterns` (`antiqueidentifier.site`) and switched custom blog artwork paths to local `/blog/...` with absolute URL normalization in `app/blog/[slug]/page.tsx` for OG, Twitter cards, and `BlogPosting` JSON-LD.
  - Fixed 3 internal links in older posts (clocks, pottery-vs-porcelain, prints) that pointed to 301-redirected merged slugs so they link directly to canonical pillar URLs.
  - Added interactive category filter pills on `/blog` (`components/BlogIndexClient.tsx`) to improve topic discovery and dwell time.
  - Added `<StoreLinks />` instant-appraisal conversion card at the bottom of blog articles (`app/blog/[slug]/page.tsx`) plus `twitter` `summary_large_image` and `publishedTime`/`modifiedTime` OpenGraph fields.
  - Updated `/blog` `lastModified` in `app/sitemap.ts` dynamically from the newest post date.
- Backlog next: vintage cameras identification & valuation, antique bronze vs brass vs copper (and spelter), pocket watches, Sri Lanka / South Asia colonial & Dutch-era antiques. Still no GA/PostHog API access in environment; monitor Search Console & App Store Connect campaign `ct=relico-landing`.

## 2026-12-07
| 2026-12-07 | how-to-identify-antique-cameras-guide | how to identify antique cameras | Cameras | ~1,570 words, 2 tables, checklist, FAQ x5, links to is-something-antique, marks-decoding, real-vs-fake, valuation, clocks. Added to collectibles cluster. Image generator was at capacity, so a hand-coded SVG engraving-style plate is used (public/blog/how-to-identify-antique-cameras.svg); replace with custom art later. |
- Backlog next: Sri Lanka/South Asia antiques, antique glass bottles, vintage watches, antique silverware patterns. Still no analytics access.

## 2026-12-09
| 2026-12-09 | antique-bronze-vs-brass-vs-copper-how-to-tell | antique bronze vs brass vs copper | Metalwork | ~1,350 words, comparison table, home tests, spelter warning, regional section, FAQ x5, 4 internal links. Custom SVG engraving. New category (metalwork). |
- Backlog next: pocket watches, Sri Lanka/South Asia colonial & Dutch-era antiques, antique glass vs crystal. Still no analytics access.

## 2026-12-19
| 2026-12-19 | how-to-identify-antique-pocket-watches-guide | antique pocket watch identification | Horology | ~1,570 words, hallmark table, checklist, FAQ x5, 4 internal links (clocks, jewelry hallmarks, silver date letters, valuation). Custom SVG plate. |
- Backlog next: Sri Lanka/South Asia colonial antiques, glass vs crystal, antique silverware patterns. Still no analytics access (10-day gap since last post).

## 2026-12-23
| 2026-12-23 | dutch-colonial-sri-lanka-antiques-identification-guide | dutch colonial sri lanka antiques | Furniture/Regional | ~1,250 words, 2 tables, FAQ x5, 4 internal links (real-vs-fake, furniture styles, silver hallmarks, marks decoding, valuation). Custom SVG plate. Regional niche tied to Sri Lanka app store market; low competition. |
- Backlog next: glass vs crystal, antique silverware patterns, South Asian brass/lac. Still no analytics access; monitor Search Console for this niche as a signal.
