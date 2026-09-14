# Internal Linking

Internal Linking is the page-level implementation of relationships between resources on the same site. A useful internal link gives people a clear route to another resource and gives search systems a crawlable connection, descriptive anchor text, and surrounding context.

[Information Architecture](../../seo-fundamentals/information-architecture/) decides which resources should exist, how they relate, and which relationships deserve prominence. Internal Linking implements those decisions inside source pages. [Technical SEO](../../technical-seo/) owns rendering, crawler access, response behavior, and indexing controls. [Link Building](../../link-building/) owns external link acquisition.

Google says links help it discover pages and act as a signal when determining page relevance. Its current guidance recommends crawlable HTML links, descriptive anchor text, and useful contextual placement.[^links]

## Make Internal Links Crawlable

Google can reliably extract links written as `<a>` elements with an `href` that resolves to a web address.[^links]

```html
<p>
  Duplicate URLs can consolidate toward a preferred
  <a href="../../technical-seo/canonicalization/">canonical URL</a>.
</p>
```

JavaScript-generated links can work when the rendered HTML exposes a normal crawlable anchor. Google Search Central has also confirmed that links inside interactive menus can be followed when the rendered menu contains `<a href>` links.[^office-dec22]

Use the link itself to implement the relationship. Rendering failures, blocked resources, response errors, and crawl restrictions belong to [Technical SEO](../../technical-seo/).

## Describe the Destination in the Anchor Text

Anchor text should tell a reader what the destination contains. Google recommends descriptive, reasonably concise wording that relates to both the source context and the target page.[^links]

```html
<!-- Clear destination -->
<a href="../../keyword-research/search-intent/">search intent analysis</a>
```

Generic wording such as `click here` gives less destination information. Google Search Central recommends topic-related wording so users and search engines know what to expect from the link.[^office-dec22]

Use the natural name or description of the destination when it fits the sentence. Google also advises against keyword stuffing in anchor text.[^links]

Repeated internal anchors are common. Google has explicitly said that repeated labels in menus and recurring product links are normal.[^office-nov22] A stable navigation label can therefore remain stable. An exact-match percentage or forced anchor-variation target has no documented Google basis.

When an image is the link, Google can use the image's `alt` text as anchor text.[^links]

## Give the Link Useful Surrounding Context

Google says the words before and after a link matter. A link placed inside a relevant sentence gives the destination a clear relationship to the source passage.[^links]

```html
<p>
  Search demand describes how much and when people search.
  <a href="../../keyword-research/search-demand/">Search Demand</a>
  covers volume, seasonality, geography, and measurement limits.
</p>
```

Internal Google structures independently record anchor words and text on both sides of an anchor.[^anchors] Those structures support the importance of context. Current ranking weights remain undisclosed.

Avoid placing many unrelated links together when each relationship can be expressed where it becomes useful. Google specifically recommends considering the surrounding words and avoiding chains of adjacent links that lose clear context.[^links]

## Use Navigation and Contextual Links for Their Page Roles

Navigation links create persistent routes through a site. Contextual links connect a passage to another resource at the point where the relationship helps the reader. Breadcrumbs, related-content modules, and footers provide other recurring internal-link surfaces.

Google's ecommerce guidance says navigation and cross-page linkages help it understand site structure and infer relative page importance.[^ecommerce] Contextual links add local sentence-level meaning through their anchor and surrounding text.[^links]

Link placement can affect user visibility and the information available around a link. Google has historically researched link position and presentation as possible weighting features, and internal systems represent source-document order.[^reasonable-surfer][^anchors] Google publishes no fixed multiplier that makes every body link stronger than every navigation, breadcrumb, sidebar, or footer link.

Controlled experiments reinforce that boundary. SearchPilot reported a positive result from adding homepage-footer links on one site. A 2026 travel experiment found no noticeable impact from the same popular-destination link block placed in two different source-page contexts.[^searchpilot-footer][^searchpilot-2026]

Choose placement from the relationship and user task. Test large template-level changes when the site has enough traffic to measure them.

## Separate Discovery, Relevance, and Relative Importance

An internal link can contribute to several Search processes at once:

| Effect | Publisher implication |
| --- | --- |
| **Discovery** | Important pages need crawlable paths from known pages. |
| **Relationship context** | Anchor wording and nearby text should explain the destination. |
| **Relative importance** | The internal link graph can help Google infer which pages receive stronger site-level emphasis. |

Google's current link guidance says every page a publisher cares about should have a link from at least one other page on the site.[^links] Its ecommerce guidance says the number of links to a page and the number of links needed to reach it can help Google infer relative importance.[^ecommerce]

Google's ranking mechanisms add another layer. Court-released 2025 evidence says PageRank remains an input to Google's Quality signals, and internal technical documentation includes a `pagerankWeight` field on anchor records.[^pxr0356][^pxr0357][^anchors]

This supports **link equity** as useful shorthand for graph-based importance. Google exposes no publisher formula for the exact PageRank transferred by a specific internal link.

## Link Important Resources from Relevant Pages

An important page with no incoming internal links is an orphan in the site's internal graph. Google may discover that URL through another source, such as an external link or sitemap. The site's own pages provide no crawlable relationship to it.

Google recommends linking pages you care about from other pages on the site.[^links] Search Central guidance also recommends linking important pages from indexable, relevant pages so they remain easy to discover.[^office-jul24]

Link depth can provide an additional importance clue. Google's ecommerce documentation says it can use the number of links required to reach a page when inferring relative importance.[^ecommerce] Keep important resources reasonably reachable through real links. Google publishes no universal three-click maximum.

Information Architecture owns the decision that a resource belongs in a prominent part of the graph. Internal Linking implements the links that make that relationship visible.

## Use Fragment Links for Useful In-Page Jumps

A fragment link points to a section within a resource:

```html
<a href="#audit-internal-links">audit internal links</a>
```

Google Search Central says Search generally considers the whole page and usually ignores URL fragments as separate Search URLs. Fragments can still help users jump directly to relevant content.[^office-aug23]

Use fragments for navigation within long resources. A separate URL should correspond to a genuinely separate resource decision owned by Information Architecture.

## Use `nofollow` for Link Qualification

Ordinary trusted links need no `rel` qualification. Google documents `nofollow`, `ugc`, and `sponsored` for relationships that need qualification.[^qualify]

`nofollow` qualifies the link relationship. Google Search Central recommends `noindex` for indexing decisions and technical crawl controls for crawler-access decisions.[^office-nov22]

Google also advises against limiting ordinary internal links simply to manipulate PageRank because those links help with discovery and site understanding.[^office-dec22]

Use the relationship qualifier that accurately describes the link. Keep crawl and index controls with [Technical SEO](../../technical-seo/).

## Avoid Fixed Internal-Linking Formulas

Google's documentation supports useful relationships and descriptive implementation. Several common numerical rules lack current Google support.

| Formula | Practical rule |
| --- | --- |
| **Use exactly X internal links per page.** | Google says there is no magical ideal number. Add links that help express real relationships.[^links] |
| **Keep every important page within three clicks of the homepage.** | Keep important pages reasonably reachable. Google publishes no universal three-click requirement.[^ecommerce] |
| **Maintain an exact-match anchor percentage.** | Describe the destination accurately. Repeated internal anchors can be normal.[^links][^office-nov22] |
| **Always vary repeated anchors.** | Stable labels are useful when the destination concept is stable. Google says repeated menu and product anchors are normal.[^office-nov22] |
| **Body links always pass more value than navigation or footer links.** | Placement influences context and visibility. Google publishes no universal placement multiplier.[^reasonable-surfer][^searchpilot-footer] |
| **Only the first link to a destination counts.** | Current Google guidance provides no first-link-priority rule. Internal anchor records preserve order and context. Current weighting remains undisclosed.[^anchors] |
| **Remove links to concentrate PageRank mechanically.** | Evaluate discovery, relationship context, relative importance, and usability together. Google discourages explicit internal-link restriction for PageRank manipulation.[^office-dec22] |

## Audit the Relationship Implementation

Review internal links from the source page outward:

1. **Confirm the intended relationship.** The destination should genuinely help the reader continue the task.
2. **Inspect the rendered link.** Verify a usable `<a href>` reaches the intended URL.
3. **Read the anchor in context.** The anchor and surrounding sentence should make the destination understandable.
4. **Check placement.** Put the link where the relationship becomes useful, including navigation when the relationship is persistent across the site.
5. **Find important pages with weak incoming paths.** Add links from relevant, indexable pages when the resource deserves that relationship.
6. **Review recurring templates.** Menus, breadcrumbs, related modules, and footers can affect many URLs at once.
7. **Check link qualifications.** Use `nofollow`, `ugc`, or `sponsored` only when the relationship requires it.
8. **Measure material changes.** For large sites, test template-level link additions, removals, or placement changes where controlled measurement is practical.

Broken destinations, redirects, rendering problems, and crawler restrictions require [Technical SEO](../../technical-seo/) diagnosis. Resource overlap, hierarchy, orphaned resource decisions, and split/merge choices belong to [Information Architecture](../../seo-fundamentals/information-architecture/).

## Evidence and Interpretation

Google's current publisher guidance establishes the implementation contract: crawlable links, descriptive anchors, useful surrounding context, connected important pages, and no fixed ideal link count.[^links][^ecommerce]

<details>
<summary>What the deeper evidence establishes</summary>

Court-released Google evidence identifies Anchors as fundamental relevance evidence and says PageRank remains part of Google's quality systems. Content Warehouse exposes anchor text, nearby context, same-domain locality, fragment data, source order, weights, and a PageRank-related field. These sources establish deep link processing. Current publisher-facing weights and formulas remain undisclosed.[^pxr0356][^pxr0357][^anchors]

Google's reasonable-surfer patent models link position, anchor words, surrounding words, presentation, and same-domain status as possible link-weighting features. It establishes a historical technical approach and provides no proof of current deployment.[^reasonable-surfer]

The Search Quality Rater Guidelines treat navigation links as Supplementary Content that can support a good user experience. Rater criteria supply evaluation vocabulary and no direct ranking weights.[^raters]

Controlled SearchPilot experiments show large positive, modest positive, and inconclusive outcomes from internal-link changes across different sites and templates. Their variability supports hypothesis-driven testing and rejects universal placement, count, and link-block formulas.[^searchpilot-2020][^searchpilot-block][^searchpilot-2026]

</details>

[^links]: [Google: Link best practices for Google](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).
[^ecommerce]: [Google: Help Google understand your ecommerce site structure](https://developers.google.com/search/docs/specialty/ecommerce/help-google-understand-your-ecommerce-site-structure).
[^qualify]: [Google: Qualify your outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
[^office-nov22]: [Google Search Central SEO Office Hours, November 2022](https://developers.google.com/search/help/office-hours/2022/november).
[^office-dec22]: [Google Search Central SEO Office Hours, December 2022](https://developers.google.com/search/help/office-hours/2022/december).
[^office-aug23]: [Google Search Central SEO Office Hours, August 2023](https://developers.google.com/search/help/office-hours/2023/august).
[^office-jul24]: [Google Search Central SEO Office Hours, July 2024](https://developers.google.com/search/help/office-hours/2024/july).
[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^reasonable-surfer]: [Google patent US8117209B1: Ranking documents based on user behavior and/or feature data](https://patents.google.com/patent/US8117209B1/en).
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), sections 0.1 and 2.4.2.
[^searchpilot-2020]: [SearchPilot: The real SEO impact of internal linking changes](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-increasing-internal-linking).
[^searchpilot-footer]: [SearchPilot: Should you add more internal links to your footer for SEO?](https://www.searchpilot.com/resources/case-studies/adding-internal-links-to-home-page-footer).
[^searchpilot-block]: [SearchPilot: Does reducing the height of an internal linking block improve organic traffic?](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-reducing-link-block).
[^searchpilot-2026]: [SearchPilot: Can displaying links to popular destinations improve SEO?](https://www.searchpilot.com/resources/case-studies/can-popular-destinations-links-improve-seo).
