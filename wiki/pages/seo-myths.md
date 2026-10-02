---
summary: "Resolved myth dispositions from the October 2 review and the intentional Local EXIF deferral."
paths:
  - technical-seo/
  - on-page-seo/
  - seo-content/
  - link-building/
  - local-seo/
  - seo-strategy/
  - seo-analytics/
  - ecommerce-seo/
  - international-seo/
  - ai-seo/
---

# Myth Backlog

Reviewed 2026-10-02. **The active candidate queue is resolved.** Implemented corrections below are in local reader-facing READMEs; external publication remains subject to the [publication dependency](./search-visibility-experiment.md#publication-dependency).

[Myth Scout](./myth-scout.md) owns discovery instructions. Community links establish that a belief is held; each public correction carries its technical evidence.

## Retained candidates: final dispositions

The ten retained Technical and On-Page candidates produced three standalone additions, three folds into existing myths, and four closures for existing coverage.

| Belief | Final disposition | Retained community evidence |
| --- | --- | --- |
| Blocking a URL in robots.txt keeps it out of Google. | Added to [Technical SEO Myths](../../technical-seo/README.md#blocking-a-url-in-robotstxt-keeps-it-out-of-google). | [Robots versus noindex](https://www.reddit.com/r/SEO/comments/tkspdq/), [internal-search controls](https://www.reddit.com/r/SEO/comments/xon51k/). |
| Redirect every missing URL to the homepage to avoid SEO harm. | Closed; [Redirects and Status Codes](../../technical-seo/redirects-and-status-codes/) already supplies the correction. | [Homepage redirects](https://www.reddit.com/r/SEO/comments/1q0c5ng/large_number_of_404s_in_gsc_redirect_to_homepage/), [soft-404 confusion](https://www.reddit.com/r/SEO/comments/1uwxk8s/can_someone_help_me_understand_404_and_soft_404/). |
| A canonical tag forces Google's URL selection. | Closed; [Canonicalization](../../technical-seo/canonicalization/) already covers publisher preference and Google's selection. | [Google-selected canonical discussion](https://www.reddit.com/r/SEO/comments/1iw3zzs/). |
| Request Indexing forces indexing. | Folded into the [sitemap/indexing myth](../../technical-seo/README.md#submitting-a-sitemap-gets-pages-indexed). | [Resubmission advice](https://www.reddit.com/r/SEO/comments/1fiadd0/), [force-indexing discussion](https://www.reddit.com/r/SEO/comments/1r9w27j/google_discourages_force_indexing_your_pages_to/). |
| React pages require SSR because Google cannot index client-rendered content. | Closed; [JavaScript SEO](../../technical-seo/javascript-seo/) already explains rendering and output validation. | [React visibility discussion](https://www.reddit.com/r/SEO/comments/1txdhtz/my_react_site_had_almost_zero_google_impressions/). |
| Valid structured data guarantees a rich result. | Folded into the [structured-data myth](../../technical-seo/README.md#structured-data-improves-organic-rankings). | [Feature requirements](https://www.reddit.com/r/TechSEO/comments/1t4zfli/schema_is_a_requirement_for_most_serp_features/), [missing rich results](https://www.reddit.com/r/TechSEO/comments/pfoo4v/schemas_is_not_showing_in_serp/). |
| SEO requires a high or perfect PageSpeed Insights score. | Folded into the [Core Web Vitals myth](../../technical-seo/README.md#improving-core-web-vitals-is-a-reliable-ranking-growth-strategy), explicitly distinguishing the Lighthouse lab score from field metrics. | [Score expectations](https://www.reddit.com/r/SEO/comments/1qby5ki/), [field/lab confusion](https://www.reddit.com/r/TechSEO/comments/1hnmaro/). |
| A high Surfer, Clearscope, TF-IDF, or NLP score predicts better rankings. | Added to [On-Page SEO Myths](../../on-page-seo/README.md#raising-a-content-optimization-score-will-raise-rankings). | [Trust in content scores](https://www.reddit.com/r/SEO/comments/1qktzyv/do_you_trust_surfer_seo_semrush_content_score/), [score discussion](https://www.reddit.com/r/SEO/comments/vlsryr/), [scores versus readability](https://www.reddit.com/r/SEO/comments/1hubmmm/high_seo_score_vs_readable_content/). |
| Match or exceed competitors' word counts to rank better. | Added to [On-Page SEO Myths](../../on-page-seo/README.md#match-or-exceed-competitors-word-counts-to-rank-better). | [Word-count discussion](https://www.reddit.com/r/SEO/comments/15edvnt/), [shorter-page observations](https://www.reddit.com/r/SEO_Xpert/comments/1t1z054/anyone_else_noticing_pages_with_fewer_words/). |
| Repeated boilerplate causes a duplicate-content penalty. | Closed; [Page Content & Structure](../../on-page-seo/page-content-and-structure/) already explains repetition and useful main content. A separate myth adds no necessary workflow. | No further standalone publication work retained. |

## October 2 cluster review

| Cluster | Accepted disposition |
| --- | --- |
| Link Building | Two [Link Earning](../../link-building/link-earning-and-linkable-assets/) myths cover discovery and social shares. One [Digital PR](../../link-building/digital-pr/) myth covers syndicated pickup counts. [Backlink Analysis](../../link-building/backlink-analysis-and-monitoring/) corrections remain in the relevant workflows. |
| Local SEO | [Business Profiles & Local Entities](../../local-seo/business-profiles-and-local-entities/) adds the extra-city-profile myth and folds the business-name qualification into existing guidance. |
| SEO Strategy | [Planning & Prioritization](../../seo-strategy/seo-planning-and-prioritization/) clarifies audit scores; the [Strategy root](../../seo-strategy/) clarifies causal interpretation. |
| SEO Analytics | [Search Performance Measurement](../../seo-analytics/search-performance-measurement/) clarifies withheld anonymized query text versus retained metrics. |
| Ecommerce SEO | [Catalog Architecture](../../ecommerce-seo/catalog-architecture-and-product-discovery/) clarifies variant URLs; [Merchant Product Data](../../ecommerce-seo/merchant-product-data-and-feeds/) clarifies feed and markup relationships. |
| International SEO | [International Architecture & Hreflang](../../international-seo/international-architecture-and-hreflang/) clarifies optional x-default and canonical/alternate relationships. |
| AI SEO | [AI Search Measurement](../../ai-seo/ai-search-measurement/) rejects CTR calculations mixing unmatched populations. Other reviewed candidates are covered by the substantive guides. |

These decisions close the reviewed candidates. Reopen only when new evidence or a distinct reader need changes the decision.

## Intentional Local SEO deferral

**Geotagging or EXIF metadata improves image/local rankings.** [Local SEO](../../local-seo/) research and authoring are complete, but this narrow claim remains intentionally unadjudicated. Preserve the distinction between ranking claims and the rights/provenance uses covered by [Image SEO](../../on-page-seo/image-seo/).

Community leads: [business-photo geotagging](https://www.reddit.com/r/SEO/comments/1jjlbi8/how_geotagging_photos_affects_google_business/), [EXIF and local rankings](https://www.reddit.com/r/SEO/comments/1nvk2op/does_image_exif_data_affect_local_rankings/), [local geotagging advice](https://www.reddit.com/r/localseo/comments/1s7w36h/how_important_are_geotagging_images_to_improve/).

## Prior dispositions

| Candidate group | Disposition and reason |
| --- | --- |
| 60-character titles; rewritten descriptions make descriptions pointless | Closed; child coverage and the existing description myth supply the correction. |
| Fixed internal-link count, placement multiplier, or universal three-click rule | Closed; [Internal Linking](../../on-page-seo/internal-linking/) already covers these narrower formulas. |
| Images require alt text for understanding; every image requires non-empty alt | Verified and folded into the public alt-text myth. |
| Keyword-rich image filenames are a major ranking lever | Closed; [Image SEO](../../on-page-seo/image-seo/) already addresses priority. |
| One H1; LSI keywords | Rejected as standalone myths because incremental practical value was low or overlapped content-score guidance. |
| First-link priority; orphan pages are invisible | Rejected as standalone myths because recurrence was weak or fragmented and existing coverage overlapped. |
| Reused-image penalties; fixed image dimensions for general rankings | Rejected as standalone myths because recurrence was too weak. |

The first-100-words rule is covered by the public exact-match placement myth. Entity-quota and semantic-keyword formulas overlap the implemented [content-score myth](../../on-page-seo/README.md#raising-a-content-optimization-score-will-raise-rankings).

## Recording future results

Retain only useful pending work or decisions. Include owner, status, community links, public research link, and the reason publication is pending or rejected. A substantive public correction needs no duplicate explanation here.
