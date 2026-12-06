# SEO Action Plan

Priorities are ordered by impact and dependency. The local metadata/schema fixes have already been made and need deployment to affect the live site.

## Immediate: deploy and verify local fixes

1. **Deploy current source changes.** The shared Open Graph image now references an existing asset, `/technologies/` has page-specific title/description, the duplicate identity-governance title is unique, privacy/terms descriptions are substantive, and unsupported SearchAction markup was removed.
   **Impact:** High | **Effort:** Low | **Type:** Quick win
2. **Post-deploy smoke check.** Confirm the OG image returns HTTP 200; inspect homepage and `/technologies/` titles, descriptions, canonical tags, robots directives, and JSON-LD; check sitemap and robots endpoints.
   **Impact:** High | **Effort:** Low | **Dependency:** Deploy first

## High: make content destinations real

3. **Replace blog placeholders.** Add useful IAM articles with author/expert review and real URLs, link topics to relevant content, and remove `href="#"` placeholders. If posts are not ready, keep teaser cards non-clickable.
   **Impact:** High | **Effort:** Medium/high | **Type:** Strategic
4. **Clarify case-study claims.** Label the existing scenario as illustrative, or replace it with authorized client evidence. Add the actual challenge, work performed, measurable outcome, timeframe, and attribution only where verified.
   **Impact:** High | **Effort:** Medium | **Type:** Strategic

## Medium: improve expertise and measurement

5. **Add depth to priority service/solution pages.** Explain audience, use cases, delivery steps, integrations, decisions, and expected outcomes in concrete terms; have a qualified practitioner review. Avoid adding filler to meet word counts.
   **Impact:** Medium/high | **Effort:** Medium | **Type:** Strategic
6. **Validate structured data externally.** Run the deployed pages through Schema.org Validator and Google Rich Results Test; review Organization, WebSite, WebPage, BreadcrumbList, and homepage business markup.
   **Impact:** Medium | **Effort:** Low | **Type:** Maintenance
7. **Recheck CWV and organic performance.** After API rate limits clear, capture mobile PageSpeed; use Search Console for indexing, sitemap processing, queries, and page-level impressions/clicks.
   **Impact:** Medium | **Effort:** Low | **Type:** Maintenance
8. **Decide whether to publish `llms.txt`.** The file is optional; add it only if a curated list of the company’s canonical pages helps the intended AI discovery workflow.
   **Impact:** Low/uncertain | **Effort:** Low | **Type:** Optional
