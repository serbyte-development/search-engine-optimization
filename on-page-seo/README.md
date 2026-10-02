# On-Page SEO

On-Page SEO is the page-level implementation that expresses a resource's subject, helps search engines connect it to relevant searches, and shapes how the page can appear in organic results.

The work begins after [Keyword Research](../keyword-research/) has selected a search opportunity and [Information Architecture](../seo-fundamentals/information-architecture/) has established the resource that should satisfy it. On-Page SEO implements that decision through visible content, headings, titles, snippets, links, and images.

Google's current Search Essentials recommends using the words people search with in prominent page locations such as the title and main heading, and in descriptive locations such as alt text and link text.[^essentials] Google's ranking systems combine lexical and semantic evidence. Useful page optimization accurately expresses the subject and need. Google's published guidance provides no universal keyword-frequency formula.[^pxr0357][^spam]

## The Four On-Page Systems

| Area | Scope |
| --- | --- |
| **[Page Content & Structure](./page-content-and-structure/)** | The visible body text, headings, sections, terminology, prominence, and document organization that express the page's subject and purpose. |
| **[Titles & Snippets](./titles-and-snippets/)** | Publisher inputs that shape Google's title link and organic snippet, including the `<title>` element, visible page titles, page text, and meta descriptions. |
| **[Internal Linking](./internal-linking/)** | Page-level implementation of contextual links, anchor text, surrounding text, placement, and crawlable destinations. |
| **[Image SEO](./image-seo/)** | How images are selected, described, placed, and connected to surrounding page content for web and image search. |

These systems interact. A heading can reinforce the page topic and also become an input to Google's title-link system. An image gains context from nearby text. An internal link connects the current page to another resource while its anchor and surrounding words describe that destination.

## Page Content & Structure: Express the Resource Clearly

The page should make its purpose and subject apparent from the main content itself. Use the language people use for the topic where that language accurately describes the resource. Google explicitly recommends searcher language in prominent locations such as the title and main heading.[^essentials] Descriptive sections and supporting body text should express the rest of the resource clearly.

Headings organize the document into understandable sections. They help readers scan the page and give search systems visible structure to interpret. Google also uses headings and other visually prominent text as possible inputs when generating title links.[^title-links]

The body should cover the information needed to satisfy the page's intended purpose. Google's Search Quality Rater Guidelines treat the title as part of the main content and evaluate Main Content through factors such as effort, originality, skill, accuracy, and how well it achieves the page's purpose. The guidelines provide evaluation concepts; ranking weights remain undisclosed.[^raters]

### Use terms to communicate meaning

Google Search has long combined term-based relevance with learned semantic systems. Court-released Google evidence describes a ranking stack that historically used BM25-style term matching and now combines many signals and learned representations.[^pxr0357] This supports a practical approach:

- use the primary terminology a knowledgeable reader would expect
- include specific related concepts when they improve the explanation
- keep wording aligned with the actual page purpose
- make important information easy to find in the visible document
- write sections around useful subproblems and use target phrases where they describe the content naturally

Google publishes no universal keyword-density target. Its spam policies identify unnatural repetition used to manipulate ranking as keyword stuffing.[^spam]

### Keep page structure meaningful

HTML structure should reflect the visible document. A clear main title, descriptive headings, paragraphs, lists, tables, and other appropriate elements make the page easier to understand and maintain. Google's developer guidance recommends semantic HTML and visible text that remains accessible in the DOM.[^developer-guide]

Internal Google structures also represent headings, document sections, boilerplate, entities, and salient terms. Those artifacts establish that document structure exists inside Google's processing systems. Universal heading formulas and directly optimizable page-element weights remain undisclosed.[^internal]

Content planning, editorial depth, originality, updates, and maintenance belong to [SEO Content](../seo-content/). On-Page SEO owns how the finished resource expresses that content on the page.

## Titles & Snippets: Shape the Search Result Inputs

Google can generate the visible **title link** from several sources. The HTML `<title>` element is a primary publisher input, alongside the main visual title, headings such as `<h1>`, `og:title`, prominent page text, anchor text on the page, and text in links pointing to the page.[^title-links]

A strong title element should describe the page specifically and concisely. Keep it aligned with the visible main title and page content. Repeated boilerplate, outdated titles, or titles that describe a different page can give Google stronger reasons to choose another title-link source.[^title-links]

```html
<title>Technical SEO Audit: Crawl, Index, Render, and Performance Checks</title>
```

Google's displayed title can differ from the publisher's `<title>` because the title-link system selects the representation it considers useful for the result.[^title-links]

### Organic snippets come primarily from page content

Google primarily creates organic snippets from page content and can choose different passages for different queries. It sometimes uses the meta description when that description provides a useful summary for the search.[^snippets]

```html
<meta name="description" content="A practical technical SEO audit covering crawlability, indexability, rendering, canonicalization, structured data, and web performance.">
```

Write meta descriptions as accurate summaries for users evaluating the result. The snippet system remains query-dependent and can select visible page text.[^snippets]

Publishers can also control snippet availability with directives such as `nosnippet`, `max-snippet`, and `data-nosnippet` when the page has a specific presentation requirement.[^snippets]

## Internal Linking: Connect Pages with Context

Internal links help search engines discover pages and understand relationships among resources. Google recommends crawlable `<a>` elements with `href` destinations and descriptive anchor text that gives readers and Google context about the linked page.[^links]

```html
<a href="/technical-seo/canonicalization/">canonicalization guidance</a>
```

The words around a link also contribute context. Google's public link guidance explicitly recommends placing links where they make sense and paying attention to surrounding text.[^links]

Internal Content Warehouse structures independently reinforce the depth of this system. `AnchorsAnchor` records anchor words, surrounding context, source quality, locality, placement/order information, history, and weighting fields. Court evidence also places anchors among Google's fundamental query-document evidence.[^anchors][^pxr0356]

Apply internal links where another resource genuinely advances the reader's task. Use anchor text that describes the destination. Repeated exact-match anchor patterns across every page create less useful prose and can obscure the actual relationship.

[Information Architecture](../seo-fundamentals/information-architecture/) decides which resources should exist, how they relate, and which relationships deserve prominence. On-Page SEO implements those relationships inside the source document through link placement, anchor wording, and surrounding context.

## Image SEO: Make Visual Content Understandable

Images can contribute to the page itself and appear through Google Images and image-rich Search experiences. Google's image guidance recommends high-quality images near relevant text and descriptive alt text that explains the image in context.[^images]

```html
<img
  src="/images/canonical-cluster-example.png"
  alt="Three duplicate URLs consolidating toward one canonical product page"
>
```

Useful image context can come from several page-level sources:

- descriptive alt text
- nearby body text
- captions where they help the reader
- a descriptive filename when practical
- placement beside the content the image supports
- surrounding links and page topic

When an image itself is a link, Google can use the image's alt text similarly to anchor text for the destination.[^links][^images]

Image compression, loading behavior, rendering dependencies, crawl access, and performance belong primarily to [Technical SEO](../technical-seo/). Image SEO here focuses on the page-level meaning and presentation of the visual resource.

## Keep Neighboring SEO Work in Its Primary Domain

Several common On-Page checklists combine unrelated systems. Clear ownership makes diagnosis and documentation more useful.

| Topic | Primary home |
| --- | --- |
| Search demand, intent, and target selection | [Keyword Research](../keyword-research/) |
| Resource identity, hierarchy, split/merge decisions, and conceptual relationships | [Information Architecture](../seo-fundamentals/information-architecture/) |
| Content planning, creation, topical coverage, editorial quality, and maintenance | [SEO Content](../seo-content/) |
| Crawlability, indexing directives, canonicals, redirects, rendering, structured data, and performance | [Technical SEO](../technical-seo/) |
| Google's term weighting, semantic retrieval, passage systems, topicality, and ranking mechanisms | [How Google Search Works](../how-google-search-works/) |
| External link acquisition and off-site anchor relationships | [Link Building](../link-building/) |

URL design follows the resource and technical decisions behind the URL. Semantic SEO spans relevance, content, entities, architecture, structured data, and Google language systems, so those concepts stay with their owning domains.

## Audit a Page from Purpose to Presentation

For an existing page, work from the resource decision outward:

1. **Confirm the page purpose and selected search opportunity.** Check [Keyword Research](../keyword-research/) and the resource decision before changing page elements.
2. **Read the page as a document.** Verify that the main heading, body, terminology, and section structure clearly express the subject and satisfy the intended need.
3. **Inspect title-link inputs.** Compare the `<title>`, visible page title, headings, and prominent text for consistency.
4. **Inspect snippet inputs.** Check whether useful page passages and the meta description summarize the resource accurately.
5. **Review internal links.** Confirm that important contextual relationships use crawlable links with descriptive anchors and useful surrounding text.
6. **Review images.** Check relevance, placement, alt text, captions where useful, and the relationship to nearby content.
7. **Verify the rendered page and Search appearance.** Technical rendering belongs to Technical SEO; the final rendered output should preserve the intended On-Page signals.

Prioritize changes by the importance of the resource and the size of the mismatch. A misleading page title, missing main content, or broken internal-link pattern usually warrants attention before cosmetic wording changes.

## Myths

### Raising a content-optimization score will raise rankings

**A third-party content score is not Google's score.** John Mueller directly distinguishes third-party SEO scoring from Google's Search systems.[^seo-scores] Ahrefs' comparison of five tools across 20 keywords found weak ranking correlations, with missing results excluded; that small observational study does not establish causal ranking value.[^score-study]

Use Surfer, Clearscope, TF-IDF, or other content-tool recommendations to identify questions worth inspecting. Use the resource's actual information gaps and clarity problems to decide what to improve. [Page Content & Structure](./page-content-and-structure/#treat-optimization-scores-as-diagnostics) provides the diagnostic workflow.

### Match or exceed competitors' word counts to rank better

**Competitor word count is not a content brief or a ranking target.** Martin Splitt's discussion with Lily Ray directly rejects word count as a ranking factor.[^word-count] More words can add useful explanation or merely add repetition; length alone does not distinguish the two.

Let the resource's task, necessary evidence, and useful detail determine its length. Inspect competitor coverage for unanswered questions, then [write to the resource's scope](./page-content-and-structure/#let-content-length-follow-the-resource).

### Keyword density should be kept around 1% to 2%

Google publishes no ideal keyword-density percentage. Search Essentials recommends using the language people search with in prominent and descriptive page locations, while Google's spam policies identify unnatural repetition used to manipulate ranking as keyword stuffing.[^essentials][^spam]

Use terms where they accurately describe the resource, its sections, and the reader's task. A percentage target adds no documented Google requirement.

### E-E-A-T is a ranking factor

Google's SEO Starter Guide directly says E-E-A-T is not a ranking factor. Google's helpful-content guidance describes E-E-A-T as an evaluation framework and says automated ranking systems use a mix of factors that can identify aspects of experience, expertise, authoritativeness, and trustworthiness. Search quality raters evaluate those concepts, while rater data is not used directly in ranking algorithms.[^starter-guide][^helpful-content]

Author bios, credentials, expert-review labels, and first-person language create no documented E-E-A-T score or direct ranking boost. Use them when they accurately help people understand who created the content, why the source is credible, and how the information was produced.

### Google is content agnostic

Google is not content agnostic. Court-released engineer evidence says ranking-signal development uses webpage content and structure alongside other evidence, and describes Quality / Q\* as a live document-quality ranking component. Google's current ranking documentation also describes systems for original content, reliable information, helpful content, and high-quality reviews.[^pxr0356][^pxr0357][^ranking-systems]

Internal documentation goes further: `contentEffort` is an LLM-based effort estimate for article pages, while compressed quality data contains user-generated-content effort scoring and specialized high- and low-quality review classifiers.[^content-quality] This establishes content-derived quality evaluation. It does not establish one universal model that reads every page like an editor or assigns a simple prose-quality score. **[Google Quality and Q\*](../how-google-search-works/ranking/quality/)** covers the broader composite quality system, including PageRank, authority, and other page- and site-level evidence.

### The exact target keyword must appear in every important page location

Google recommends using the words people search with in prominent locations such as the page title and main heading, and in descriptive locations such as link text and alt text.[^essentials] Its language-matching systems can also connect a page with related searches when the page uses synonyms or different wording.[^starter-guide]

Use the exact phrase where it accurately describes the resource. A fixed checklist requiring the same phrase in the title, H1, URL, first paragraph, H2s, and repeated body text has no documented Google requirement. Clear terminology and meaningful page structure provide the useful implementation standard.

### Google should use the exact title tag I wrote

Google generates title links automatically from multiple sources, including the HTML `<title>`, main visual title, headings, `og:title`, prominent text, page text, anchors, incoming link text, and `WebSite` structured data.[^title-links]

Keep these publisher-controlled inputs accurate and coherent. When Google displays another title, inspect stale or inaccurate titles, boilerplate, competing prominent text, language mismatches, link text, and recrawl timing.[^title-links]

### Meta descriptions improve organic rankings

Google documents meta descriptions as optional inputs to organic snippets. Page content is the primary snippet source, and Google can generate different snippets for different searches.[^snippets]

Use meta descriptions as accurate result-preview candidates for important pages. Evaluate description changes through snippet appearance, clicks, and traffic. Treat ranking movement as a separate diagnosis.

### Nofollow or remove internal links to concentrate PageRank and improve rankings

Ordinary internal links support discovery, describe resource relationships through anchor text and surrounding context, and can contribute to relative-importance signals. Google documents `nofollow` as a relationship qualification and advises against limiting ordinary internal links simply to manipulate PageRank.[^qualify-links][^internal-link-office-hours]

Google exposes no publisher formula for the exact PageRank transferred through a specific internal link. Keep useful relationships crawlable and navigable. Removing or qualifying useful links can weaken discovery paths, descriptive context, and site navigation.

### Use exact-match anchor text systematically for internal links

Google recommends descriptive, reasonably concise anchor text that tells people and Search what the destination contains. The words around the link also add context.[^links]

Use destination wording that fits the source sentence and resource relationship. Repeated stable anchors can be normal in menus and recurring product links. Google documents no exact-match percentage, quota, or forced anchor-variation rule.[^internal-anchor-office-hours]

### Put the target keyword or location into every image alt text

Alt text should describe the image's information or function in its page context. Decorative or fully redundant images can use `alt=""`.[^w3c-alt] Google also processes visual content and surrounding document context, and internal image data exposes visual regions, OCR, and query associations.[^images][^image-data]

Repeating target terms across every image can create inaccurate alternatives and weaker accessibility. Use keywords or locations when they accurately identify what the image communicates. Google warns against keyword stuffing in alt text.[^images]

## Evidence and Interpretation

Google's current Search documentation establishes the direct publisher guidance used on this page: prominent searcher language, title-link inputs, snippet generation, link context, image context, semantic HTML, helpful content, and spam boundaries.[^essentials][^title-links][^snippets][^links][^images]

<details>
<summary>What the deeper evidence establishes</summary>

Court-released Google evidence describes the organic index in terms of crawled titles and bodies, anchors as foundational document evidence, historical BM25-style ranking, and a modern ranking stack with many raw and learned signals. This establishes the importance of document text and anchor relationships. Current element weights remain undisclosed.[^pxr0356][^pxr0357]

Content Warehouse exposes detailed structures for anchors, title candidates, snippets, headings, page sections, entities, boilerplate, and salient terms. These artifacts support treating titles, snippets, document structure, and internal links as real processing surfaces. Field existence alone provides insufficient evidence of current ranking weight or causal importance.[^anchors][^internal]

Google patents describe historical mechanisms that treat document zones and semantic term proximity differently, including titles, headings, and body text. Patent evidence documents technical approaches considered by Google and leaves current production use unresolved.[^patent]

The 2025 HTTP Archive SEO chapter independently measures titles, meta descriptions, headings, images, and links across large web datasets. Its prevalence measurements describe implementation patterns; ranking causality remains unestablished.[^http-archive]

</details>

[^essentials]: [Google Search Essentials](https://developers.google.com/search/docs/essentials).
[^title-links]: [Google: Influence your title links in search results](https://developers.google.com/search/docs/appearance/title-link).
[^snippets]: [Google: Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet).
[^links]: [Google: Link best practices for Google](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).
[^qualify-links]: [Google: Qualify your outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
[^internal-link-office-hours]: [Google Search Central SEO Office Hours, December 2022](https://developers.google.com/search/help/office-hours/2022/december), including internal-link discovery and PageRank guidance.
[^internal-anchor-office-hours]: [Google Search Central SEO Office Hours, November 2022](https://developers.google.com/search/help/office-hours/2022/november), including repeated internal-anchor guidance.
[^images]: [Google Images SEO best practices](https://developers.google.com/search/docs/appearance/google-images).
[^image-data]: [Google Content Warehouse: ImageData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ImageData.html).
[^w3c-alt]: [W3C WAI: Alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/).
[^spam]: [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies).
[^starter-guide]: [Google: SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).
[^helpful-content]: [Google: Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content).
[^ranking-systems]: [Google: A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide).
[^content-quality]: [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html) and [CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
[^developer-guide]: [Google: SEO guide for web developers](https://developers.google.com/search/docs/fundamentals/get-started-developers).
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), sections 2.4, 2.4.1, and 3.2.
[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^anchors]: [Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^internal]: [Google Content Warehouse API reference](https://google-api-content-warehouse.hexdocs.pm/0.4.0/api-reference.html), including title, snippet, entity annotation, page-structure, section, and boilerplate models.
[^patent]: [Google patent US7716216B1: Document ranking based on semantic distance between terms in a document](https://patents.google.com/patent/US7716216B1/en).
[^http-archive]: [HTTP Archive: 2025 Web Almanac SEO chapter](https://almanac.httparchive.org/en/2025/seo).
[^seo-scores]: John Mueller, [Does Google Search use SEO scores?](https://www.youtube.com/watch?v=AiAxHYcEDiM), August 15, 2023. Direct Search representative explanation of third-party scores.
[^score-study]: Si Quan Ong, Ahrefs, [Do Higher Content Scores Mean Higher Google Rankings?](https://ahrefs.com/blog/seo-content-score-study/), updated May 21, 2025. Five tools, 20-keyword observational comparison, with unscored results excluded; no causal estimate.
[^word-count]: Martin Splitt and Lily Ray, [Is more content better? SEO Mythbusting](https://www.youtube.com/watch?v=gKoriHae71w&t=487s), September 9, 2020, around 8:07. Direct word-count discussion; useful depth remains a separate editorial judgment.
