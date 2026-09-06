---
summary: "Crawlability evidence review, publisher-control boundaries, diagnostic limits, and rejected shortcuts."
paths:
  - technical-seo/crawlability/
---

# Crawlability

Reviewed 2026-09-06. The [public page](../../technical-seo/crawlability/README.md) owns the reader-facing explanation and claim-linked sources. [Technical SEO](./technical-seo.md) owns the surrounding ontology.

## Scope and Boundaries

Crawlability covers publisher-side discovery paths, fetch permissions, reliable access, URL-space management, crawl efficiency, and diagnosis. Google's internal scheduling remains under How Google Search Works. Index exclusion, canonical selection, detailed HTTP behavior, and rendering implementation remain distinct neighboring topics.

The page connects decisions about useful resources to crawl controls. A filtered collection may deserve search visibility; sorting or session variants may only expand the request inventory. Broad parameter blocks require that distinction first.

Robots.txt, sitemaps, crawl budget, facets, and log analysis remain subordinate in this pass. The completed page covers their interactions without creating Level 3 directories. Reconsider deeper pages only when a distinct reader need and substantial additional coverage justify them.

## Preferred-Source Coverage

All nine families were deliberately searched. Sources were assessed for their actual contribution; inclusion in the research record does not imply current production use.

| Family | Evidence reviewed and interpretation boundary |
| --- | --- |
| Court evidence | [DOJ closing presentation](https://www.justice.gov/d9/2024-05/421633.pdf#page=55), slide B-55, reproduces Giannandrea testimony at 2207:7-9 about user data informing a search engine's crawl priorities. The slide was visually checked. It is a party's presentation of testimony and does not disclose Google's current scheduler or a way to force recrawling. |
| Internal artifacts | [Content Warehouse WWWDocInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.WWWDocInfo.html) separately documents `isRoboted`, `seenNoindex`, and `crawlTime`. This supports distinct access, directive, and fetch states. `docVersionId` has ambiguous semantics in the source and was excluded from timestamp claims. No scheduling weight was inferred. |
| Google patents | [US7769742B1](https://patents.google.com/patent/US7769742B1/en), Google's sitemap-scheduler patent, describes publisher-supplied discovery and scheduling inputs. Historical proposals include fields current Google documentation ignores. The patent supports mechanism research, while current implementation guidance governs public recommendations. |
| Search engineers | Gary Illyes' [2017 crawl-budget explanation](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot) and [2024 faceted-navigation article](https://developers.google.com/search/blog/2024/12/crawling-december-faceted-nav) support capacity/demand distinctions and excessive URL generation as a crawl-efficiency problem. Obsolete crawl-rate tool references were excluded. |
| Google-authored research | Read the abstracts for [Predictive Crawling for Commercial Web Content](https://research.google/pubs/predictive-crawling-for-commercial-web-content/) and [Adversarial Bandits Policy for Crawling Commercial Web Content](https://research.google/pubs/adversarial-bandits-policy-for-crawling-commercial-web-content/). They study freshness under resource constraints in commercial/shopping contexts. They do not establish that organic Googlebot uses the same models. No numerical results or organic deployment claims were adopted. |
| Rater guidelines | Read section 9.2 of the [2025 guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), including a screenshot of printed page 85. Broken content and useful error pages have evaluation context. This supplies no robots protocol, crawl-budget formula, or indexing guarantee. |
| Public implementations | Reviewed Google's [robots parser](https://github.com/google/robotstxt) and current documentation for links, sitemaps, robots, noindex, HTTP responses, JavaScript, facets, crawl budget, crawler verification, Crawl Stats, and URL Inspection. The public page links each applicable source. The parser tests matching behavior; it does not reproduce the entire crawler. |
| Independent research | Reviewed the [2025 HTTP Archive SEO chapter](https://almanac.httparchive.org/en/2025/seo), published in January 2026. Its crawlability and markup observations inform implementation diagnostics. Adoption statistics were not treated as causal evidence for ranking, and its interpretations were checked against Google's implementation documents. No prevalence statistics were used publicly. |
| Named practitioners | Patrick Stox's [crawl-budget guide](https://ahrefs.com/blog/crawl-budget/) supports symptom-led investigation using Crawl Stats and logs. Targeted searches for Austin Serb, WebLinkr, and 0_2_hero produced no suitable attributable evidence for this pass. Those searches are not recorded as reviewed practitioner findings. |

## Findings That Constrain Future Writing

**Historical mechanisms need current implementation checks.** The sitemap patent cannot justify recommending `priority` or `changefreq`: current [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) ignores both. Preserve accurate significant-update timestamps without inventing scheduling guarantees.

**Crawler access and index exclusion remain separate.** A robots block can prevent processing of an indexing directive. The public example restricts crawling of an intentionally excluded URL prefix; it is neither a universal template nor access protection for private content.

**Capacity and demand require separate diagnosis.** [Current crawl-budget documentation](https://developers.google.com/crawling/docs/crawl-budget), updated July 22, 2026, distinguishes shared capacity from crawler-specific demand. Avoid promises that improving the server or blocking unwanted URLs automatically increases fetching of target pages.

**Each diagnostic observes a different layer.** A simulated site crawl, requests recorded in logs, aggregate Crawl Stats, indexed URL information, and live inspection answer different questions. Check log coverage and crawler identity. A successful live test cannot establish discovery through links, processing of the new version, or final canonical selection.

**Control selection follows resource purpose.** Preserve useful filtered pages before restricting URL patterns. Canonical annotations may reduce duplicate crawling over time; they are not fetch prohibitions. Keep detailed duplicate identity and HTTP response decisions with their existing owners.

The diagnostic sequence, illustrative URL table, and deployment checks are project synthesis. None of the evidence establishes a universal crawl-budget target, guaranteed recrawl interval, or ranking gain from higher request counts.
