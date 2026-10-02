# On-Page SEO

**On-page work improves how a resource expresses its relevance and how searchers encounter it.** Google's disclosed Topicality system includes Body and Anchors alongside interaction evidence; learned systems also connect queries with meaning beyond exact words.[^pxr0356][^pxr0357]

That gives page optimization a concrete job: make the intended subject, answer, and relationships clear in the delivered document. Then check whether the search result accurately presents that resource.

If the page serves the wrong task, a better title cannot repair it. If the right answer is buried or its terminology misses the query, changing a third-party content score is an indirect way to find the problem.

## Diagnose the Page Before Editing Elements

| Problem | Useful intervention |
| --- | --- |
| The resource answers the wrong search task | Revisit [intent](../keyword-research/search-intent/) and the resource's scope |
| Important terms, concepts, or answers are missing | Improve [Page Content & Structure](./page-content-and-structure/) |
| The displayed result misrepresents a useful page | Align [Titles & Snippets](./titles-and-snippets/) with the actual content |
| Related resources are hard to discover or poorly described | Improve [Internal Linking](./internal-linking/) |
| Images add information that lacks usable context | Improve [Image SEO](./image-seo/) |

Read the actual page and the queries it serves. Prioritize the mismatch that could change relevance, discovery, or response.

## Put the Answer and Its Meaning in the Document

Use the terminology a knowledgeable searcher expects where it accurately describes the subject. Explain the concepts, constraints, and evidence needed to complete the task.

Court-released evidence describes both term-based and learned relevance systems.[^pxr0357] Internal artifacts represent headings, sections, salient terms, and entities.[^internal] Together, these support clear document meaning and structure; they do not supply a density percentage or heading quota.

A compatibility page should identify the actual models, versions, limitations, and required steps. Repeating “compatible software” across headings supplies less useful evidence than naming the systems and conditions.

Organize sections around real subproblems. Put important answers where readers can find them and preserve visible text in the rendered document. [SEO Content](../seo-content/) covers research, originality, depth, and maintenance.

## Align the Search Preview With the Page

Google can build a title link from the HTML title, visible main title, headings, prominent text, and links describing the page.[^title-links] Keep those inputs coherent.

A specific title should tell the searcher what the page actually resolves. A comparison of three battery models should identify that comparison; a broad promise about “everything you need” creates a mismatch if the page only provides specifications.

Snippets primarily come from page content, with meta descriptions used when they offer a useful summary for the query.[^snippets] Write accurate preview candidates and make the relevant answer available in the body.

Inspect the displayed result for important queries. Evaluate click response within comparable query/page/position populations; a falling sitewide CTR may reflect new query exposure rather than a worse title.

## Use Internal Links to Express Real Relationships

A contextual link supplies a route to another resource and language describing why it matters. Court evidence places anchors in Topicality, and internal anchor structures preserve surrounding words, source properties, and placement information.[^pxr0356][^anchors]

Link where the destination advances the current task. “Check battery compatibility” is useful when it leads to the actual compatibility resource. A generic “learn more” loses that description.

Use crawlable anchor elements with real destinations:

```html
<a href="/battery-compatibility/">battery compatibility by model</a>
```

Keep important resources connected through useful navigation and contextual references. [Information Architecture](../seo-fundamentals/information-architecture/) determines which resources belong together; the page should express those relationships clearly.

## Give Images the Context They Need

A diagram, photograph, or chart should contribute information. Put it beside the explanation it supports, use a caption where helpful, and write alt text for its information or function.

For a chart, explain the important finding in surrounding text too. For a linked image, describe the destination or function. Decorative or fully redundant images can use empty alt text.[^w3c-alt]

Internal image structures represent visual regions, OCR, and query associations.[^image-data] Image understanding therefore extends beyond a filename or repeated keyword. [Image SEO](./image-seo/) covers the details; delivery and loading belong with [Web Performance](../technical-seo/web-performance/).

## Verify the Delivered Page and the Search Response

Check the rendered content, title, headings, links, images, and metadata after release. Then examine the affected query/page population through [Search Performance Measurement](../seo-analytics/search-performance-measurement/).

For repeatable template changes, use a credible [experiment](../seo-analytics/seo-experiments-and-causal-evaluation/) when possible. A useful before/after observation can guide investigation without proving that the latest edit caused the movement.

## Myths

### Raising a content-optimization score will raise rankings

**A vendor score is a diagnostic, not Google's objective.** John Mueller directly distinguishes third-party SEO scores from Search systems. A small Ahrefs comparison found weak ranking correlations across five tools and 20 keywords.[^seo-scores][^score-study] Inspect the suggested information gap before accepting the recommendation.

### Match or exceed competitors' word counts to rank better

Word count does not establish useful depth. Martin Splitt directly rejected word count as a ranking factor in his discussion with Lily Ray.[^word-count] Let the task, evidence, and necessary detail determine length. [Content length](./page-content-and-structure/#let-content-length-follow-the-resource) follows the resource's scope.

### Keyword density should be kept around 1% to 2%

The disclosed relevance systems combine terms, semantic relationships, anchors, and other evidence.[^pxr0356][^pxr0357] They expose no universal density target. Use terminology to communicate meaning; repetition without added information does not improve the answer.

### E-E-A-T is a ranking factor

E-E-A-T names evaluation concepts, not a single publisher score. Rater guidance and disclosed composite quality systems describe different parts of evaluation and ranking.[^raters][^pxr0357] Improve the actual evidence, accuracy, expertise, and source credibility. Adding a biography or review label alone does not establish a ranking gain.

### Google is content agnostic

**Google evaluates content-derived evidence.** Engineer interviews describe content and structure in ranking-signal development, while internal quality artifacts represent article effort and specialized quality classifications.[^pxr0356][^pxr0357][^content-quality] This supports content evaluation without implying a universal prose-quality score. See [Quality and Q*](../how-google-search-works/ranking/quality/).

### The exact target keyword must appear in every important page location

Term matching and learned semantic systems coexist.[^pxr0357] Use the phrase where it accurately describes the resource. A mandatory repetition checklist across title, H1, URL, introduction, and every section has no support in that evidence.

### Google should use the exact title tag I wrote

The displayed title is generated from several inputs.[^title-links] When it differs, inspect inaccurate or stale titles, competing prominent text, boilerplate, language, and incoming descriptions before treating every rewrite as a defect.

### Meta descriptions improve organic rankings

Meta descriptions provide optional snippet candidates.[^snippets] Evaluate them through the displayed preview and response; a ranking change requires a separate explanation.

### Nofollow or remove internal links to concentrate PageRank and improve rankings

Removing useful links can weaken discovery, navigation, and descriptive context. Search-engineer commentary advises against restricting ordinary internal links simply to manipulate PageRank.[^internal-link-office-hours] Preserve links that help users reach relevant resources.

### Use exact-match anchor text systematically for internal links

Describe the destination in wording that fits the source sentence. Stable menu labels and repeated product links can be normal; neither forced exact-match quotas nor arbitrary variation is necessary.[^internal-anchor-office-hours][^anchors]

### Put the target keyword or location into every image alt text

Alt text should convey the image's information or function.[^w3c-alt] Include a keyword or location when it accurately identifies that information. Repeating it across unrelated images makes the alternatives less useful.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^internal]: [Google Content Warehouse API reference](https://google-api-content-warehouse.hexdocs.pm/0.4.0/api-reference.html), including title, snippet, entity annotation, page-structure, section, and boilerplate models.
[^title-links]: [Google: Influence your title links in search results](https://developers.google.com/search/docs/appearance/title-link).
[^snippets]: [Google: Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet).
[^anchors]: [Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^w3c-alt]: [W3C WAI: Alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/).
[^image-data]: [Google Content Warehouse: ImageData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ImageData.html).
[^seo-scores]: John Mueller, [Does Google Search use SEO scores?](https://www.youtube.com/watch?v=AiAxHYcEDiM), August 15, 2023. Direct Search representative explanation of third-party scores.
[^score-study]: Si Quan Ong, Ahrefs, [Do Higher Content Scores Mean Higher Google Rankings?](https://ahrefs.com/blog/seo-content-score-study/), updated May 21, 2025. Five tools, 20-keyword observational comparison, with unscored results excluded; no causal estimate.
[^word-count]: Martin Splitt and Lily Ray, [Is more content better? SEO Mythbusting](https://www.youtube.com/watch?v=gKoriHae71w&t=487s), September 9, 2020, around 8:07. Direct word-count discussion; useful depth remains a separate editorial judgment.
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), sections 2.4, 2.4.1, and 3.2.
[^content-quality]: [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html) and [CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
[^internal-link-office-hours]: [Google Search Central SEO Office Hours, December 2022](https://developers.google.com/search/help/office-hours/2022/december), including internal-link discovery and PageRank guidance.
[^internal-anchor-office-hours]: [Google Search Central SEO Office Hours, November 2022](https://developers.google.com/search/help/office-hours/2022/november), including repeated internal-anchor guidance.
