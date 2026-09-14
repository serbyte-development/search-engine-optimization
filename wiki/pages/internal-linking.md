---
summary: "Internal Linking evidence review covering crawlable implementation, anchor text, surrounding context, placement, navigation, PageRank boundaries, discovery, link depth, fragments, nofollow, formulas, experiments, and Level 3 decisions."
paths:
  - on-page-seo/internal-linking/
---

# Internal Linking

Reviewed 2026-09-14. The [public page](../../on-page-seo/internal-linking/README.md) owns the reader-facing implementation guidance. [On-Page SEO](./on-page-seo.md) owns the surrounding ontology.

## Scope and Boundaries

Internal Linking owns page-level implementation of relationships through crawlable links, anchor wording, surrounding context, placement, fragment links, and rendered link presentation.

The ownership boundary follows the decision layer. [Information Architecture](../../seo-fundamentals/information-architecture/) decides which resources should exist, how they relate, and which relationships deserve structural prominence. Internal Linking implements those relationships on source pages. [Technical SEO](../../technical-seo/) owns crawler access, rendering dependencies, URL response behavior, and indexing controls. [Link Building](../../link-building/) owns external link acquisition and off-site relationships. [How Google Search Works](../../how-google-search-works/) owns PageRank, anchor processing, retrieval, relevance scoring, and ranking mechanisms.

Substantive coverage includes crawlable HTML links, descriptive anchor text, surrounding context, navigation and contextual links, placement, internal relative-importance signals, discovery, orphan-page implications, link depth, fragment links, internal `nofollow`, repeated anchors, link-count rules, and first-link-priority claims.

## Preferred-Source Coverage

All nine preferred source families were deliberately searched in a fresh pass before drafting the public page.

| Family | Evidence reviewed, production relevance, and boundary |
| --- | --- |
| Court evidence | DOJ PXR0356 identifies Anchors as one of the three fundamental ABC signals, defines an anchor as a source page pointing to a target page, and states that PageRank remains an input to Quality. PXR0357 independently says PageRank continues to feed page-quality signals. UPX0004 describes Anchors as what the web says about a document. These sources establish links and anchors as real relevance/quality evidence while exposing no current publisher-facing internal-link weight, exact-match ratio, first-link rule, or placement formula.[^pxr0356][^pxr0357][^upx0004] |
| Internal artifacts | Content Warehouse `AnchorsAnchor` records anchor words, left/right context, source type, locality, fragment, source-document offset/order, weight, link history, and `pagerankWeight`. These fields establish detailed link representations, including same-domain links and surrounding context. Field existence alone does not establish current production weighting, a body-versus-navigation multiplier, or a publisher formula.[^anchors] |
| Google patents | Google-assigned `US8117209B1`, commonly associated with the reasonable-surfer model, describes weighting links using possible features such as anchor words, surrounding words, position, font treatment, link type, source/target topics, and same-domain status. It is historical mechanism evidence. Patent publication and ownership do not establish current deployment or exact modern weights.[^reasonable-surfer] |
| Search engineers | Search Central office-hours material says descriptive internal anchor text helps users and search engines understand the destination, repeated internal anchors are normal, restricting internal links to manage PageRank can harm discovery/site understanding, fragments usually act as user jumps within the same page, and important pages should be linked from indexable relevant pages. These statements reinforce the current public documentation without supplying fixed ratios or counts.[^office-nov22][^office-dec22][^office-aug23][^office-jul24] |
| Google-authored research | Google's 1998 search-engine paper documents foundational use of hyperlink structure, and a 2009 Google-authored SIGIR publication studies enriched document representations using aggregated anchor text. These papers establish historical and research-level importance of link graphs and anchor evidence. Current Web Search behavior requires current corroboration, supplied here by court evidence and Search documentation.[^anatomy][^anchor-research] |
| Search Quality Rater Guidelines | The September 11, 2025 guidelines classify navigation links as a common form of Supplementary Content that can contribute to a good user experience. They provide useful user-facing vocabulary for navigation, while supplying no internal-link ranking weights or publisher implementation formula. Rater judgments do not directly move individual results.[^raters] |
| Public Google implementations | Current link best practices provide the strongest publisher contract: crawlable `<a href>` links, descriptive concise anchor text, relevant surrounding context, and at least one internal link to every page the publisher cares about. Google states that links help discover pages and act as relevance signals, and publishes no magical ideal link count. Ecommerce guidance says link relationships and link depth can help Google infer site structure and relative importance. Link-qualification guidance defines `nofollow`, `ugc`, and `sponsored` behavior.[^links][^ecommerce][^qualify] |
| Independent studies | SearchPilot controlled experiments report positive, negative-risk, and inconclusive internal-link outcomes across templates. A 2020 category-link test reported a large positive organic effect, a 2021 footer-link test reported a positive result, a 2024 reduced-link-block test was positive at a lower confidence threshold, and a 2026 popular-destinations link block was inconclusive in two page contexts. These results establish site-specific causal effects from link changes without isolating one universal mechanism or formula.[^searchpilot-2020][^searchpilot-footer][^searchpilot-block][^searchpilot-2026] |
| Named practitioners | Ahrefs' March 2026 Internal Links guide by Chris Haines was reviewed for current field practice around contextual links, navigation, breadcrumbs, orphan pages, link depth, anchors, placement, and auditing. Several numerical recommendations are practitioner heuristics rather than Google rules. Austin Serb's current public Bespoke and Automedics case studies were also checked and contain no isolated internal-link experiment suitable for causal use. Targeted fresh Reddit searches for WebLinkr and `0_2_hero` were blocked during this pass, so no new attributable claims from those accounts were promoted into the evidence set.[^ahrefs][^austin-cases] |

## Crawlable Links Are the Publisher Contract

Google's current link guidance says links help it find new pages and act as a relevance signal. A reliably crawlable link is generally an `<a>` element with an `href` that resolves to a web address.[^links]

Search engineer guidance adds implementation context. Google can follow links inside interactive menus when the rendered HTML exposes crawlable anchors. A JavaScript-only interaction without a usable link can make discovery dependent on rendering behavior.[^office-dec22]

This page owns the page-level link implementation. Technical SEO owns failures in rendering, crawler access, response status, canonicalization, and indexability.

## Anchor Text Describes the Destination

Google tells publishers to use descriptive, reasonably concise anchor text that is relevant to the source page and destination. Generic anchors such as `click here` supply less information, while keyword stuffing makes anchors less useful.[^links][^office-dec22]

Court evidence independently establishes Anchors as fundamental query-document evidence, and Content Warehouse stores the anchor words plus source/target context.[^pxr0356][^anchors]

Repeated internal anchors require a narrower interpretation. John Mueller said repeated anchors are normal for menus and products that appear across many pages.[^office-nov22] This supports consistent labels where the destination concept is stable. It provides no basis for an exact-match percentage or a requirement to manufacture anchor variation.

When an image is the link, Google's link guidance says the image `alt` text can function as anchor text.[^links] Image SEO will own the broader image-description workflow when that page is researched.

## Surrounding Text Adds Relationship Context

Google explicitly says the words before and after a link matter and recommends placing links in contextual sentences where readers and search systems can understand the relationship.[^links]

Content Warehouse independently stores full left/right context and hashed terms near an anchor.[^anchors] This is strong corroboration that the anchor can be represented together with nearby text. Current weighting and the size of any context window remain undisclosed.

## Navigation and Contextual Links Serve Different Page Roles

Navigation links provide stable routes through the site. Contextual links connect a source passage to a relevant destination at the point where the relationship is useful. Breadcrumbs, related-content modules, and footers create additional recurring link surfaces.

Google's ecommerce guidance explicitly uses navigation and cross-page linkages to understand site structure and relative importance.[^ecommerce] The rater guidelines separately describe navigation links as Supplementary Content that can improve user experience.[^raters]

Current evidence supports treating all of these as real internal links. A fixed ranking multiplier for main-content, navigation, sidebar, breadcrumb, or footer placement is absent from Google's publisher documentation. The reasonable-surfer patent demonstrates that Google researched position and presentation as possible link-weighting features, while current production use remains unresolved.[^reasonable-surfer]

## Internal Links Have Several Search Effects

Internal linking can influence several layers at once:

1. **Discovery.** Google follows links from known pages to find other URLs. Current guidance says every page a publisher cares about should have a link from at least one other page on the site.[^links]
2. **Relevance and relationship context.** Anchor words and surrounding text describe the destination and relationship.[^links][^pxr0356]
3. **Relative importance and graph signals.** Google's ecommerce guidance says the number of internal links to a page and the number of links needed to reach it can help Google infer relative importance.[^ecommerce]

The third layer overlaps Google's ranking systems. Court evidence says PageRank remains an input to Google's Quality signals, while Content Warehouse includes a `pagerankWeight` field on anchors.[^pxr0356][^pxr0357][^anchors] These sources establish a live PageRank boundary and internal link representation. They do not expose a formula for the amount of PageRank transferred by a specific internal link.

The phrase **link equity** is useful practitioner shorthand for graph-based importance transfer. Treat it as a conceptual model rather than a measurable Google score available to publishers.

## Orphan Pages and Link Depth Are Relationship Diagnostics

An orphan page has no incoming internal link in the publisher's crawlable page graph. Google can still discover a URL through a sitemap, an external link, or another source, yet the site itself supplies little internal relationship evidence for that URL.

Google's link guidance says pages the publisher cares about should have at least one internal link.[^links] Its July 2024 office hours further recommends linking important pages from indexable, relevant pages.[^office-jul24]

Google's ecommerce guidance says link distance can contribute to its estimate of relative importance.[^ecommerce] This supports keeping important resources reasonably reachable through the site's actual link graph. A universal three-click maximum is absent from current Google guidance.

Information Architecture owns whether a page belongs in the site graph and how prominent its relationship should be. Internal Linking owns the rendered source-page links that express that decision.

## Fragment Links Improve In-Page Navigation

A fragment such as `#examples` points to a location within a resource. Google office-hours guidance says Search usually looks at the whole page and generally ignores URL fragments as separate Search URLs, while fragments can help users jump directly to relevant content.[^office-aug23]

Content Warehouse also records a fragment field on anchors.[^anchors] That field establishes representation of fragments and does not imply an independent ranking target for every fragment.

Use fragment links when a long page benefits from direct section navigation. Resource splitting and whether a separate page should exist remain Information Architecture decisions.

## Internal `nofollow` Is a Link Qualification Choice

Google documents `nofollow`, `ugc`, and `sponsored` as link relationship qualifications. Ordinary trusted links need no `rel` qualification.[^qualify]

Search engineer guidance says `nofollow` on an internal link does not deindex the destination and recommends technical crawl/index controls for those goals.[^office-nov22] Google has also advised against restricting ordinary internal links simply to manipulate PageRank because internal links support discovery and site understanding.[^office-dec22]

Use `nofollow` when the relationship itself calls for that qualification. Indexing and crawler-access decisions belong to Technical SEO.

## Fixed Internal-Link Formulas Exceed the Evidence

Several familiar rules do not survive the current evidence review:

| Formula | Evidence-backed boundary |
| --- | --- |
| **Every page should contain a fixed number of internal links.** | Google explicitly says there is no magical ideal number of links on a page.[^links] |
| **Every important page must be within three clicks of the homepage.** | Google can use link depth as one relative-importance clue in ecommerce guidance. It publishes no universal three-click requirement.[^ecommerce] |
| **Exact-match internal anchors need a target percentage or forced variation.** | Descriptive anchors are useful; repeated internal anchors are normal in menus and recurring product links.[^links][^office-nov22] |
| **Main-content links always carry more ranking value than navigation or footer links.** | Historical patent evidence models position as a possible feature. Current Google documentation supplies no universal placement multiplier, and controlled footer/context tests vary by site.[^reasonable-surfer][^searchpilot-footer][^searchpilot-2026] |
| **Only the first link to a destination counts.** | No current Google source reviewed in this pass establishes a first-link-priority rule. Internal artifacts record individual anchor order and context while leaving selection and weighting undisclosed.[^anchors] |
| **Removing links mechanically concentrates PageRank and improves rankings.** | Link changes can redistribute graph relationships, discovery paths, context, and user navigation at once. Google warns against over-focusing on PageRank, and controlled link-removal tests remain site-specific.[^office-dec22][^searchpilot-block] |

## Controlled Tests Show Context-Dependent Effects

SearchPilot's internal-link experiments provide useful causal field evidence and an important limit on universal rules.

- A 2020 ecommerce-category experiment added links between category levels and reported a 25% organic-traffic uplift across the affected groups.[^searchpilot-2020]
- A 2021 footer experiment added many homepage-footer links and reported a positive effect on destination pages, with different confidence and effect sizes by device.[^searchpilot-footer]
- A 2024 experiment reduced the visible size of a large link block and reported a positive estimate that missed the standard 95% confidence threshold.[^searchpilot-block]
- A 2026 travel experiment added the same popular-destination link block in two source-page contexts and found no noticeable organic effect in either test.[^searchpilot-2026]

These tests establish that changing internal links can change organic outcomes. They do not isolate a universal causal mechanism because each intervention can alter discovery, relevance, graph importance, user navigation, and page layout together.

## Level 3 Decision

Decision: publish `on-page-seo/internal-linking/` as one substantive Level 2 landing page with no Level 3 children.

Anchor Text & Context and Link Placement & Distribution are the strongest possible deeper concepts. Both remain tightly coupled to the same link object, source passage, destination resource, navigation surface, and graph effects. Crawlable Link Implementation overlaps Technical SEO when the question becomes rendering or crawler access. Internal PageRank belongs primarily to How Google Search Works as a ranking mechanism. Orphan pages and click depth cross into Information Architecture because they depend on the underlying resource graph.

The completed parent research found directional US demand around 1,000 monthly searches for `internal linking seo` and 260 for `anchor text seo`. That demand supports substantive treatment inside this page without overriding the ownership and workflow boundaries above.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^upx0004]: [DOJ UPX0004: Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl).
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^reasonable-surfer]: [Google patent US8117209B1: Ranking documents based on user behavior and/or feature data](https://patents.google.com/patent/US8117209B1/en).
[^office-nov22]: [Google Search Central SEO Office Hours, November 2022](https://developers.google.com/search/help/office-hours/2022/november), including repeated internal anchors and internal `nofollow` guidance.
[^office-dec22]: [Google Search Central SEO Office Hours, December 2022](https://developers.google.com/search/help/office-hours/2022/december), including anchor text, crawlable menu links, PageRank focus, and internal-link discovery guidance.
[^office-aug23]: [Google Search Central SEO Office Hours, August 2023](https://developers.google.com/search/help/office-hours/2023/august), including fragment-link guidance.
[^office-jul24]: [Google Search Central SEO Office Hours, July 2024](https://developers.google.com/search/help/office-hours/2024/july), including guidance to link important pages from indexable and relevant pages.
[^anatomy]: [Google Research: The Anatomy of a Large-Scale Hypertextual Web Search Engine](https://research.google/pubs/the-anatomy-of-a-large-scale-hypertextual-web-search-engine/).
[^anchor-research]: [Google Research: Building enriched document representations using aggregated anchor text](https://research.google/pubs/building-enriched-document-representations-using-aggregated-anchor-text/).
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), sections 0.1 and 2.4.2.
[^links]: [Google: Link best practices for Google](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).
[^ecommerce]: [Google: Help Google understand your ecommerce site structure](https://developers.google.com/search/docs/specialty/ecommerce/help-google-understand-your-ecommerce-site-structure).
[^qualify]: [Google: Qualify your outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
[^searchpilot-2020]: [SearchPilot: The real SEO impact of internal linking changes](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-increasing-internal-linking).
[^searchpilot-footer]: [SearchPilot: Should you add more internal links to your footer for SEO?](https://www.searchpilot.com/resources/case-studies/adding-internal-links-to-home-page-footer).
[^searchpilot-block]: [SearchPilot: Does reducing the height of an internal linking block improve organic traffic?](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-reducing-link-block).
[^searchpilot-2026]: [SearchPilot: Can displaying links to popular destinations improve SEO?](https://www.searchpilot.com/resources/case-studies/can-popular-destinations-links-improve-seo).
[^ahrefs]: [Ahrefs: Internal Links for SEO, an Actionable Guide](https://ahrefs.com/blog/internal-links-for-seo/), updated March 10, 2026.
[^austin-cases]: Austin Serb portfolio pages reviewed for Internal Linking-specific evidence: [Bespoke](https://www.austinserb.com/projects/bespoke) and [Automedics](https://www.austinserb.com/projects/automedics).
