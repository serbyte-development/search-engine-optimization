---
summary: "Indexability evidence review covering publisher eligibility, noindex controls, indexing diagnostics, access boundaries, and rejected Level 3 splits."
paths:
  - technical-seo/indexability/
---

# Indexability

Reviewed 2026-09-06. The [public page](../../technical-seo/indexability/README.md) owns the reader-facing explanation and claim-linked sources. [Technical SEO](./technical-seo.md) owns the surrounding ontology.

## Scope and Boundaries

Indexability covers publisher-side technical eligibility and indexing directives for resources that search crawlers can fetch. It answers whether the implementation permits a resource to participate in Search, not whether Google will ultimately select the resource for its searchable index.

The page therefore owns `noindex`, robots meta and `X-Robots-Tag` implementation, supported/indexable content requirements, access protection, accidental exclusion checks, and publisher-side indexing diagnostics.

Neighboring ownership remains explicit:

- Crawlability owns discovery, fetch permission, and `robots.txt` mechanics.
- Redirects and Status Codes owns detailed HTTP lifecycle behavior.
- JavaScript SEO owns rendering implementation.
- Canonicalization owns publisher signals for selecting a representative among duplicate or highly similar URLs.
- How Google Search Works / Indexing owns Google's document processing, duplicate clustering, canonical selection, and selective inclusion in the searchable index.

No Level 3 child is justified in this pass. `noindex`, robots directives, indexing diagnostics, removal workflows, and the Indexing API are important subordinate mechanisms or workflows rather than independent domains.

## Preferred-Source Coverage

All nine preferred evidence families were deliberately searched. Current publisher recommendations rely primarily on current Google implementation documentation; deeper sources establish system boundaries or provide corroboration without overriding current behavior.

| Family | Evidence reviewed and interpretation boundary |
| --- | --- |
| Court evidence | [DOJ PXR0356](https://www.justice.gov/atr/media/1398871/dl), printed page 3, describes the organic Search index as crawled titles and bodies and separates stored index content from query-time information. The page was visually checked. It supports the distinction between index construction and later Search decisions, not publisher-side directive semantics. |
| Internal artifacts | Content Warehouse [`WWWDocInfo`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.WWWDocInfo.html) separately records `isRoboted`, `seenNoindex`, `crawlTime`, and additional serving directives. [`CompositeDoc`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) separately records duplicate/forwarding relationships and robots information. These structures support separate crawl, directive, and duplicate states without proving current weights or decision rules. |
| Google patents | Google-assigned [US7984054B2](https://patents.google.com/patent/US7984054B2/en) describes duplicate-document processing and representative selection in a crawler/index system. It supports keeping duplicate representative selection outside publisher-side Indexability. It does not establish current production behavior or `noindex` semantics. Targeted searches did not surface a stronger Google-assigned patent for current publisher `noindex` guidance. |
| Search engineers | Gary Illyes' [2019 explanation of unsupported robots.txt rules](https://developers.google.com/search/blog/2019/07/a-note-on-unsupported-rules-in-robotstxt) distinguishes `noindex`, password protection, removals, and crawl blocking. The [November 2022 SEO office hours](https://developers.google.com/search/blog/2022/11/november-office-hours) adds that large numbers of intentionally `noindex` URLs do not by themselves create unintended indexing behavior. Current technical documentation governs the public implementation details. |
| Google-authored research | Google's [Percolator paper](https://research.google/pubs/large-scale-incremental-processing-using-distributed-transactions-and-notifications/) documents a production Google web-index processing system and the delay inherent in transforming crawled documents into searchable index state. Near-duplicate and indexing research was also reviewed. These sources establish internal indexing as a separate system, not publisher eligibility controls. |
| Search Quality Rater Guidelines | The current guidelines were deliberately rechecked for indexability-specific mechanisms. They evaluate result/page quality and user needs, and supply no `noindex`, robots-meta, authentication, or publisher indexing contract. No public recommendation was taken from this family. |
| Public Google implementations | Current technical requirements, `noindex`, robots meta/X-Robots-Tag, indexable file types, mobile-first indexing, URL Inspection, Page Indexing, removals, robots.txt, and Indexing API documentation establish the public behavior used on the landing page. This is the strongest direct source family for publisher-side controls. |
| Independent studies | The [2025 HTTP Archive SEO chapter](https://almanac.httparchive.org/en/2025/seo), published January 2026 and updated June 2026, independently separates crawlability from indexability and measures robots meta/X-Robots-Tag implementation. Adoption rates were not treated as causal evidence for indexing or ranking. |
| Named practitioners | Patrick Stox's [`Indexed, though blocked by robots.txt`](https://ahrefs.com/blog/indexed-though-blocked-by-robots-txt/) troubleshooting flow independently reinforces separating crawl blocks, `noindex`, and canonicalization. Targeted searches for Austin Serb, WebLinkr, 0_2_hero, and Joey Hopkins did not surface stronger attributable Indexability evidence for this pass. Practitioner evidence was not used as Google ground truth. |

## Findings That Constrain Future Writing

**Eligibility is a gate, not a promise.** Google's current technical requirements require crawler access, a successful `200` response, and indexable content for ordinary Search eligibility. Meeting those conditions does not guarantee indexing. The landing page should stop publisher-side diagnosis once those controls are correct and hand selective inclusion to [Google Indexing](../../how-google-search-works/indexing/).

**Crawl permission and index permission are separate states.** A `robots.txt` block can stop Google from fetching the resource and therefore from reading a `noindex` directive. `WWWDocInfo` independently represents robots blocking and observed `noindex` as separate fields. The public page must not recommend combining a crawl block with `noindex` when the goal is reliable exclusion from Search.

**`noindex` has two general delivery mechanisms.** HTML can use a robots meta tag; HTTP responses can use `X-Robots-Tag`, including for non-HTML resources such as PDFs. The methods have the same `noindex` effect when Google can fetch and process the resource. A positive/default indexing state only removes a publisher restriction; it does not force inclusion.

**Private content requires real access control.** `noindex` controls Search participation and does not prevent a visitor from loading the URL. Authentication or equivalent server-side protection owns confidentiality. Search Console also reports access-forbidden responses separately from indexing directives.

**Current and stored states must be diagnosed separately.** URL Inspection distinguishes Google's indexed information from a live test of the current page. A successful live test cannot prove that Google has processed the new version, selected it as canonical, or indexed it. The Page Indexing report provides site-level reason categories; an individual URL inspection provides per-URL state.

**"Crawled - currently not indexed" is not proof of a broken publisher directive.** Google's Page Indexing documentation states that such a page has been crawled but may or may not be indexed later and does not need another crawl submission. Once access, response, content, directive, rendering, and duplicate signals have been checked, further selective-indexing analysis belongs to Google's indexing systems and the page/content disciplines.

**Removal mechanisms solve different problems.** `noindex` is a persistent public-page exclusion control. Password protection restricts access. A genuine removal can use the appropriate `4xx` response. Search Console's Removals tool is a temporary visibility mechanism. The Indexing API is restricted to pages with `JobPosting` or `BroadcastEvent` embedded in `VideoObject`; it is not a general URL-submission API.

**Mobile delivery can create accidental exclusions.** Google uses the mobile version for indexing. Current guidance says mobile and desktop versions should carry equivalent robots meta directives; a mobile-only `noindex` can remove an otherwise intended page from indexing.

## Demand and Depth Decision

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `page indexing`, 590 for `noindex`, 480 for `indexability`, 320 for `indexing seo`, 320 for `noindex tag`, 320 for `x robots tag`, 260 for `google indexing api`, and 210 for `robots meta tag`. `indexifembedded` was approximately 10.

Demand supports prominent treatment of `noindex`, X-Robots-Tag, diagnostics, and the Indexing API limitation on the parent page. It does not justify Level 3 children because these concepts are controls or diagnostic methods inside one coherent eligibility problem. `page indexing` is also broader than publisher-side Indexability and includes Google-owned processing and canonicalization states.

Decision: publish `technical-seo/indexability/` as one substantive Level 2 landing page with no Level 3 children.
