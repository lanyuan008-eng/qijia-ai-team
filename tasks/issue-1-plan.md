# Issue #1 — Execution Plan (Phase 1 audit, corrected)

Source: Phase 1 read-only audit 2026-12-02 (chat only) + Chen's raw-HTML corrections the same day.
Scope: qijiastone.com public pages only. No live-site or GitHub changes were made in Phase 1.
Rule: "exists but quality needs optimization" is different from "missing/unverified".

## P0 — Company confirmation first

### P0-1 Editorial notice everywhere
- Evidence: https://qijiastone.com/ , /products, /capabilities, /products/granite-slabs, /products/countertops, /products/project-panels, /zh, /zh/products — "imagery, specifications and capability descriptions are industry illustrations pending formal confirmation by Qijia Stone."
- Also: "INDUSTRY APPLICATION STUDIES · MATERIAL TBC", /projects — "Project, material and fabrication details remain subject to confirmation."
- Fix: Chen confirms facts/photos per page; remove the notice per page only after confirmation; replace illustrative images with real factory/product photos.
- Verify: re-crawl the page, notice is gone; photo source/date recorded.

### P0-2 Core numbers have no source
- Evidence: https://qijiastone.com/about — Since 2000, founded 26 April 2000, 2,000,000+ m²/year, 500+ partners, markets CHINA · JAPAN · KOREA · MIDDLE EAST · EUROPE · NORTH AMERICA · SOUTH AMERICA. Only note: "based on Qijia's 2026 company profile."
- Evidence: homepage FAQ — MOQ 20–25 tonnes / 250–300 m² per 20ft container, lead time 15–25 days / 25–40 days, thicknesses 18/20/30 mm, 30% T/T deposit, free samples 100×100 / 150×150 mm, factory ~60 km from Xiamen Port.
- Fix: confirm each number or change it to "per quotation"; add a source where possible.
- Verify: Chen-signed confirmation sheet; AI-check the core questions after the fix and compare the citation with the confirmed version.

### P0-3 Duplicate FAQ + conflict with guide (impact: to-be-assessed)
- Evidence: https://qijiastone.com/ and https://qijiastone.com/contact have the same 10 FAQs verbatim.
- Evidence: https://qijiastone.com/guides/granite-procurement says "This guide does not state a universal minimum order or lead time", while the FAQ gives a universal MOQ/lead time.
- Fix: keep one canonical FAQ version, link the other page to it; reconcile MOQ/lead-time wording; FAQPage only on the canonical page if used.
- Verify: raw HTML canonical + FAQPage check on both pages; GSC index check. Do NOT assert duplicate content necessarily dilutes weight — assess with GSC evidence.

### P0-4 Index visibility is uncertain (not proven)
- Observed: direct search finds the homepage; site:qijiastone.com returned no results in the search tool used.
- This is not proof of non-indexing. No GSC access was available in Phase 1.
- Fix: connect GSC, check index coverage for the ~36 sitemap URLs.
- Verify: GSC Pages report, per-URL status.

## P1 — Exists, quality to optimize (corrected)

### P1-1 H1 — homepage exists
- Confirmed by Chen (raw HTML): homepage has a unique H1 "Granite supply and fabrication."
- Remaining: check H1 uniqueness on /products, /capabilities, /about, /materials/*, /guides/* by raw HTML only. Do not assert missing from text extraction.
- Observed in text: G603/G654/G664 share the same H2 "Specify the application, then the stone." — rewrite per page.
- Verify: raw HTML, one H1 per page, distinct from title.

### P1-2 Material pages: 4 of 20
- Evidence: https://qijiastone.com/products says "Twenty granite materials"; sitemap has detail pages only for G603, G654, G664, G682.
- Each detail page is thin (~30 lines in text extraction), no spec table (density, water absorption, strength, etc.).
- Fix: confirm which 20 are actually available, then add detail pages by priority, each with specs, finishes, applications, sample and quote entry.
- Verify: company list; sitemap + internal links point to new pages.

### P1-3 Internal links: material cards do not link to detail pages
- Observed in text: homepage and /products material cards use "REQUEST A QUOTE", no link to /materials/g603-sesame-white etc. in the extracted text.
- Fix: make material names link to their detail pages; add related-material links on detail pages.
- Verify: re-crawl homepage/products, click material names.

### P1-4 Alt text — exists, quality is the issue
- Confirmed by Chen (raw HTML): all 21 homepage images have alt text.
- Quality issue: hot-badge.png alt is "Popular" (repeated); product images are "Illustrative Granite Slabs application" etc.
- Fix: specific alts, e.g. "G603 Sesame White polished granite slabs, Nan'an factory"; empty alt for decoration.
- Verify: raw HTML alt list, 10-image spot check, no "Popular"/"Illustrative" generic alts remain.

### P1-5 Title/meta/canonical/JSON-LD — homepage exists
- Confirmed by Chen (raw HTML): homepage title, meta description and self canonical exist; /zh has Chinese title/description and self canonical; homepage has 4 JSON-LD scripts: FAQPage, LocalBusiness, Organization, WebSite.
- Remaining quality checks: meta uniqueness/length per page; canonical self-reference per page; JSON-LD validity (FAQPage matches visible FAQ; LocalBusiness address/phone/hours match footer); hreflang on pages (sitemap hreflang is confirmed, page hreflang is not yet).
- Verify: view-source / GSC URL inspection; Rich Results Test spot-check on homepage, a product page and a G603 page.

### P1-6 Sitemap/robots — exist, return 200
- Confirmed by Chen: robots.txt and sitemap.xml both return 200; sitemap contains EN/ZH hreflang.
- Earlier "lastmod inconsistency / collapsed format" was a text-extraction artifact, withdrawn as a defect.
- Remaining: raw XML lastmod consistency is a low-priority check.
- Verify: raw XML validation; all ~36 URLs return 200.

### P1-7 Naming / finishes inconsistency
- Evidence: FAQ lists 7 finishes; /products and /guides/granite-finishes list 16.
- Evidence: countertops recommend "Bala White", which is not in the 20-material list; G636 is "Pink Granite" in EN and "溪东石" in ZH; G682 is "Yellow Rust" in EN and "山东锈石" in ZH.
- Fix: Chen provides a CN/EN stone-name table; unify names.
- Verify: per-page check against the table.

## P2 — Lower priority
- Product pages are mostly "how to enquire", with no spec table, size range, MOQ, lead time or packing per product. Add a spec table + 3 real Q&As per product.
- Only 2 guides exist (/guides/granite-procurement, /guides/granite-finishes). Add author/update date, then 3–5 guides by keyword priority.
- /contact form was not visible in text extraction; privacy says enquiries go via Netlify Forms. Verify with a real browser: form submits, works on mobile, shows confirmation.
- Mobile/performance: no CWV data in Phase 1. Run Lighthouse/PageSpeed on homepage, /products and a G603 page (mobile).
- robots.txt allows AI-training crawlers (Google-Extended, GPTBot, CCBot, Amazonbot, etc.). This is a policy decision, not a technical defect. Chen to confirm intent: search citation only, or training allowed too.

## What cannot be guaranteed
- "Core keywords enter Google top 3 pages", AI citation, traffic or enquiry growth cannot be guaranteed. They depend on competition, algorithm, indexing and backlinks.
- Verifiable acceptance is: fixes above are done with evidence, GSC baseline is recorded, and no ranking claim is recorded without GSC/AI-check evidence.
