# Full Site SEO Audit

**Audit date:** 2026-12-06
**Scope:** Full-site technical and on-page review of the Blooming Systems Astro site, including all 22 content HTML outputs, source templates, sitemap/robots endpoints, and a live crawl of `https://www.bloomingsys.com/`.
**Business type:** IAM and enterprise identity consultancy.

## Audit Summary

**Directional score: 74/100 (Good); score confidence: Low.** Source inspection and crawlability are strong, and the local build now has unique titles, descriptions, canonicals, one H1 per content page, and social metadata. The score is held back by the blog's placeholder links and lack of article routes, case-study evidence and depth signals, and unavailable live performance measurements. This is a directional audit score, not a ranking or traffic measurement.

### Top issues

1. `/blog/` advertises articles and topic links that lead to `#`; no article pages exist in the route set.
2. `/case-studies/` presents a “representative” scenario with broad industry and employee-size claims, without a named, attributable client or sourced results.
3. Live Core Web Vitals and deployed technical state could not be fully confirmed; Google's PageSpeed API rate-limited the request.

### Top opportunities

1. Publish substantive, expert-reviewed IAM articles and connect them from the insights page.
2. Add specific, verifiable case studies and named expertise/author information where available.
3. Create an `llms.txt` file only if the organization wants to provide a curated machine-readable site guide; it is currently absent but is not an indexing requirement.

## Findings

| Area | Severity | Confidence | Finding | Evidence | Fix / status |
|---|---|---|---|---|---|
| Crawlability | Pass | Confirmed | Live robots rules allow crawling and declare the sitemap. | `robots.txt` returned HTTP 200; sitemap index URL present; crawl found 23 pages and 22 unique internal URLs. | No fix needed. Confirm sitemap includes all intended canonical pages in Search Console. |
| Internal links | Pass | Confirmed | Live crawl found no broken or redirected links among 22 checked. | Broken-link script: 22 healthy, 0 broken, 0 redirected, 0 timed out. Internal link report counted 506 links. | Keep links monitored as pages are added. |
| On-page metadata | Pass after local fixes | Confirmed | The technologies route previously inherited generic homepage title/description; legal descriptions were short and governance titles duplicated. | Build output check now finds 22 content pages, 22 unique titles, no missing descriptions, no descriptions under 120 characters, and exactly one H1 per page. | Fixed in the local source. Deploy before treating live metadata as corrected. |
| Social metadata | Pass after local fix | Confirmed | The shared default pointed to missing `/images/og-image.png`. | Live social audit returned 77/100 and emitted `https://www.bloomingsys.com/images/og-image.png`; that asset is absent from `public/images`. | Local default now points to the existing `/images/identity-control-isometric.png`. Deploy and check its public URL and share preview. |
| Structured data | Warning | Confirmed | `WebSite` schema advertised a `SearchAction` for `/?s=...`, but no search experience exists in the route set. | `SchemaOrg.astro` contained the SearchAction; no search page or implementation was found. | Removed the SearchAction locally. Core Organization/WebSite/WebPage/BreadcrumbList JSON-LD remains. |
| Structured data validation | Unknown | Confirmed limitation | The bundled schema validator could not complete validation because it errors on the `@type` array used by the homepage LocalBusiness markup. | `validate_schema.py` raised `TypeError: unhashable type: 'list'` on generated homepage HTML. | Validate JSON-LD with Schema.org Validator or Google Rich Results Test; do not treat this tool error as a schema defect. |
| Content / blog | Warning | Confirmed | Blog links imply article and topic destinations but link to `#`; no individual post routes are present. | `src/pages/blog/index.astro` has `href="#"` on featured article, topic list, and article CTAs; route inventory contains only `/blog/`. | Publish useful, attributed posts with real URLs and descriptive internal links, or remove/disable the placeholder links until posts exist. |
| Content / case studies | Warning | Confirmed | Case-study content reads like an illustrative scenario but combines industries and employee ranges without attribution or evidence. | `/case-studies/` labels an architecture “representative” and states “Financial Services / Enterprise Healthcare / Global Manufacturing” with 10k–50k+ employees. | Clearly label hypothetical examples and avoid implying customer outcomes; publish attributable client stories and measurable results where authorized. |
| Content depth / expertise | Warning | Likely | Some service and solution pages appear concise and repeat broad claims, which may limit competitive usefulness and expertise signals. | Page source contains short hero copy and repeated generalized benefit language; no word-count/CWV analytics or query data were available. | Expand pages with concrete process, scope, implementation detail, limitations, and expert review. Use real credentials and citations only when substantiated. |
| AI search readiness | Info | Confirmed | Live `/llms.txt` and `/llms-full.txt` both return 404. | `llms_txt_checker.py` response. | Optional: add a concise guide to key pages if useful for the organization. Robots currently allow crawlers by inherited `*` rules. |
| Performance / CWV | Unknown | Confirmed limitation | No LCP, INP, or CLS result could be collected. | PageSpeed API returned a rate-limit response after retries. | Recheck with PageSpeed Insights or Search Console CrUX after API limits clear. No performance score is claimed here. |
| Live/deployment status | Unknown | Confirmed limitation | Local source/build changes are not deployed by this audit, and live checks reflect the currently published site. | Live social output still referenced the old missing image; local source now uses an existing image. | After deployment, verify homepage and `/technologies/` HTML, canonical URLs, OG image response, sitemap, and robots rules. |

## Verification performed

- `npm run build`: passed; Astro generated 23 pages and `sitemap-index.xml`.
- Generated HTML inspection: 22 content HTML pages, all with unique titles, descriptions, canonical URLs, and one H1; no descriptions below 120 characters.
- Live robots check: HTTP 200, crawl allowed, sitemap declared.
- Live internal link crawl: 23 pages crawled, 22 unique URLs, 506 internal links.
- Live broken-link check: 22/22 healthy.
- Live social metadata check: 77/100 before local correction; identified the missing default social image.
- Live PageSpeed request: rate-limited; CWV values unknown.
- Bundled schema validation: blocked by validator handling of array-valued `@type`; schema still needs external validator review.
- `git diff --check`: passed.

## Environment and data limitations

No Google Search Console or analytics data was available, so rankings, impressions, clicks, conversions, and actual organic query performance were not assessed. The direct web reader could not open the live homepage; bundled requests did reach the live site. PageSpeed was rate-limited. Some optional SEO scripts initially hit Windows console encoding errors; UTF-8 reruns succeeded for robots, llms.txt, internal links, and social metadata.
