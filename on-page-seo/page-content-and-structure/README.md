# Page Content & Structure

Page Content & Structure is the On-Page SEO work that expresses an already-decided resource through its visible text, headings, sections, terminology, and document organization.

The search opportunity should already exist through [Keyword Research](../../keyword-research/), and [Information Architecture](../../seo-fundamentals/information-architecture/) should already define the resource. This page focuses on how that resource is expressed inside the document. Editorial planning, creation, originality, and maintenance remain with [SEO Content](../../seo-content/).

Google uses document terms as direct relevance evidence and combines lexical matching with learned semantic systems. Its public guidance also recommends using the words people search with in prominent page locations, especially the page title and main heading.[^pxr0356][^pxr0357][^essentials]

## How Page Content Becomes Search Evidence

Court-released Google evidence identifies **Body**, described as terms in the document, as one of the fundamental inputs to Google's query-dependent Topicality system. The same record describes Google's evolution from BM25-style term matching toward ranking systems that combine many traditional and learned signals.[^pxr0356][^pxr0357]

```mermaid
flowchart LR
    R[Selected resource and search opportunity] --> D[Visible document]
    D --> T[Terms and phrases]
    D --> H[Headings and sections]
    D --> S[Semantic document structure]
    T --> G[Google document representation]
    H --> G
    S --> G
    G --> M[Lexical and learned semantic matching]
```

This creates two durable implementation responsibilities:

- use accurate terminology that makes the subject explicit
- organize related information into a document whose sections make sense together

Google's internal ranking mechanisms, term weights, embeddings, and passage systems belong to [How Google Search Works](../../how-google-search-works/). Page Content & Structure owns the publisher-controlled document those systems receive.

## Use Searcher Language Where It Describes the Resource

Google Search Essentials recommends using words people would use to find the content and placing those words in prominent and descriptive page locations.[^essentials]

For the visible document:

- make the main heading describe the resource directly
- use the established terminology for important concepts
- use query language when it accurately matches the meaning of the section
- include synonyms, variants, entities, and related concepts when the explanation requires them
- keep the terminology consistent with the page's actual purpose

Google's language-matching systems can connect pages with related queries when the page uses synonyms or different wording. Exact repetition of every search-term variation is unnecessary.[^starter]

Court evidence independently supports both forms of matching. Traditional term matching remains meaningful. Learned query-document systems such as RankEmbed add semantic representations beyond literal word overlap.[^pxr0357]

## Organize the Document into Meaningful Sections

Headings give readers a fast representation of the page's structure and label the sections below them. Google also processes headings and visually prominent text as document information. Its public guidance supplies no universal heading-count or heading-order ranking formula.[^starter][^title-links]

A useful hierarchy usually has:

```text
H1: The page's main subject
  H2: Major part of that subject
    H3: Supporting subsection
  H2: Another major part
```

Use that hierarchy because it communicates the document clearly. Google says semantic heading order is valuable for screen readers. Search can process headings that are out of order, and Google publishes no ideal number of headings for a page.[^starter]

Internal Google artifacts add a narrower evidence layer. Google represents document regions, sections, headings, entity mentions, and salient terms in internal systems. Some internal structures distinguish mentions occurring in titles, H1s, anchors, and other content regions. Those fields establish that structural location is represented inside Google. Universal H1 boosts and publisher-facing weights for heading levels remain undisclosed.[^internal-structure]

Historical Google patents also describe detecting headings, titles, lists, and other meaningful document structures when calculating semantic relationships between query terms. Patent publication documents a mechanism Google developed. Current Web Search use and weighting remain undisclosed.[^semantic-distance]

## Keep Related Information Together

Document structure can express relationships that raw word counts miss. A heading can establish the subject of the paragraphs, lists, tables, or examples beneath it. Related concepts should therefore live in sections where their relationship is apparent to a reader.

Google research and court evidence support modern semantic matching and passage-level document processing. Those mechanisms justify clear topical organization. Google provides no supported chunk length, paragraph length, or passage-size target for publishers.[^semantic-retrieval][^pxr0357]

Google's current guidance similarly advises against manufacturing tiny content chunks for AI or Search systems. Organize information around what makes the document useful and understandable.[^ai-guide]

## Separate the Main Content from Repeated Page Furniture

Navigation, legal text, global promotional blocks, headers, footers, and other repeated elements can occupy large amounts of HTML while contributing little page-specific information.

Google has developed systems that distinguish boilerplate from substantive page content. Internal document structures include boilerplate annotations, and a Google patent describes detecting common elements across related pages and classifying those elements as boilerplate. These sources establish the technical concept. A universal boilerplate penalty and current ranking weight remain undisclosed.[^boilerplate][^internal-structure]

The implementation goal is straightforward: page-specific information should be easy for people to identify and should carry the page's subject directly. Google's current Search guidance also recommends making main content easy to distinguish from other page elements.[^ai-guide]

## Let Content Length Follow the Resource

Google states that content length by itself has no ranking value and publishes no preferred minimum or maximum word count.[^starter]

A page should contain enough information to fulfill the resource's intended scope. A short answer can be complete for a narrow need. A complex subject can require substantial depth. Extra words provide no documented ranking benefit by themselves.

Large observational studies can show correlations between longer pages, traffic, and links, but those relationships are confounded by topic breadth, link acquisition, query coverage, and other variables. Ahrefs' large content-length analysis found the relationship was nonlinear and explicitly cautioned against treating length as the cause.[^content-length]

## Treat Optimization Scores as Diagnostics

Content optimization tools often calculate scores from term usage, competing pages, entities, subtopics, headings, or proprietary NLP models. Those scores can help expose a missing concept or an unusual document pattern. They are tool-specific measurements.

Ahrefs compared content scores from five optimization tools against Google rankings and found weak correlations across the tested sample. The study was small and correlational. Causal value for any score remains unestablished.[^content-scores]

Use a tool recommendation by tracing it back to a concrete document question:

| Tool suggestion | Better question |
| --- | --- |
| Increase keyword density | Is the subject and terminology clear to a reader? |
| Add an entity | Does that entity materially belong in this explanation? |
| Add 600 words | Is useful information missing from the resource? |
| Add more headings | Does the current document need another meaningful section? |
| Improve a TF-IDF or NLP score | Which actual concept, phrase, or relationship is under-expressed? |

Google exposes no public TF-IDF target, entity quota, semantic-content score, or keyword-density percentage that publishers can reproduce.[^starter][^spam]

## Understand Content-Derived Quality

Google's current ranking documentation describes systems designed to surface original, helpful, reliable, and high-quality content. The former Helpful Content system became part of Google's core ranking systems in March 2024, and Panda became part of the core ranking systems after being designed to promote high-quality and original content.[^ranking-systems][^core-2024]

Court evidence separately establishes Quality / Q* as live ranking machinery. Q* is composite and includes page-level and site-level evidence, including PageRank and authority-related inputs.[^pxr0356][^pxr0357]

Internal documentation shows that Google can derive quality-related information from the content itself. `QualityNsrPQData.contentEffort` is documented as an LLM-based effort estimate for article pages. `PerDocData` also contains an `OriginalContentScore` for pages with little content, while other quality structures contain specialized UGC and review-quality fields.[^content-quality]

These disclosures establish content-derived quality modeling. Evidence for one universal model that reads every page like an editor or produces a reproducible prose-quality score is absent. The deeper Google-side system is covered in [Google Quality and Q*](../../how-google-search-works/ranking/quality/).

For On-Page implementation, focus on the observable document: accurate information, clear organization, meaningful detail, useful evidence, and page-specific substance. [SEO Content](../../seo-content/) owns the editorial process that creates and maintains those qualities.

## Keep Text Accessible to Google's Document Processing

Important visible text should exist in the DOM. Google's developer guidance says text generated only through CSS `content` is currently ignored for indexing and recommends semantic HTML where practical.[^developer]

Google's current guidance says Search can understand imperfect HTML. Semantic markup remains useful for accessibility and document clarity.[^ai-guide][^starter]

[JavaScript SEO](../../technical-seo/javascript-seo/) owns rendering dependencies when the intended content or structure depends on client-side execution.

## Avoid Formula-Driven Page Construction

Several familiar On-Page formulas exceed the available evidence:

| Formula | Evidence-backed boundary |
| --- | --- |
| **Keep keyword density at a fixed percentage** | Google publishes no density target; manipulative repetition can become keyword stuffing.[^spam] |
| **Put the exact keyword in every heading** | Searcher language is useful where it accurately describes the section; Google can match semantic variations.[^essentials][^starter] |
| **Use the target keyword in the first 100 words** | No current Google threshold or controlled evidence establishes a first-100-words rule. |
| **Use exactly one H1 for SEO** | A clear main heading is useful; Google publishes no one-H1 ranking requirement.[^starter] |
| **Reach a minimum word count** | Google explicitly rejects a preferred word-count target.[^starter] |
| **Reach a specific content or NLP score** | Third-party scores are proprietary proxies and show weak ranking correlations in available studies.[^content-scores] |

The practical standard is whether the document expresses the intended resource clearly enough for readers and search systems to interpret it.

## Diagnose Page Content from the Actual Mismatch

Start with the page behavior that is wrong, then inspect the document layer that could explain it.

| Observation | First checks |
| --- | --- |
| Page is relevant but ranks mainly for adjacent terminology | Main heading, body terminology, section labels, omitted concepts, and target-resource fit |
| Important topic is buried inside generic copy | Section order, heading clarity, page-specific substance, repeated boilerplate |
| Tool says keyword usage is low | Read the page for subject clarity; inspect the suggested terms individually |
| Page was expanded but performance declined | Added tangents, weakened focus, changed intent fit, altered headings, and competing ranking changes |
| Several pages share almost identical body copy | Resource identity, page-specific information, template boilerplate, and whether the pages should remain distinct |
| Google sees less content than users | Rendered DOM, JavaScript dependencies, hidden states, and crawler access |

Resource overlap and whether several URLs should exist are [Information Architecture](../../seo-fundamentals/information-architecture/) decisions. Rendering and crawler access belong to [Technical SEO](../../technical-seo/).

## Test Material Changes When the Site Supports It

Controlled SEO tests show that document changes can matter, but the direction and size of the effect depend on the pages and the change.

SearchPilot has reported positive tests from adding a missing H1, restructuring HTML with the same underlying information, exposing content more prominently, and enriching thin page templates. Other H1 and introductory-copy tests were inconclusive.[^h1-test][^structure-test][^enrichment-test][^intro-test]

These experiments support testing meaningful document changes at template scale. Universal H1, section-order, and content-length rules remain unsupported.

When testing is practical:

1. define the document problem before changing the page
2. change one coherent content or structure hypothesis
3. test comparable pages or templates where possible
4. measure organic traffic and query/ranking changes separately from conversion outcomes
5. retain changes that improve the resource even when a ranking effect cannot be isolated

## Evidence and Interpretation

Google's current publisher guidance establishes the practical rules on terminology, headings, content length, semantic HTML, visible DOM text, helpful content, and spam boundaries. Court-released evidence independently establishes document terms as fundamental query-relevance evidence and confirms the combination of traditional and learned query-document systems.[^essentials][^starter][^developer][^pxr0356][^pxr0357]

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse documents page regions, headings and sections, entity annotations, salient terms, boilerplate annotations, originality data, and LLM-based content-effort estimation. These structures establish that Google represents content and document structure at substantial depth. Current ranking weight, universal deployment, and publisher-facing optimization formulas remain unestablished from field existence alone.[^internal-structure][^content-quality]

Google-assigned patents describe structure-aware semantic distance, heading/title relationships, document-zone weighting, and boilerplate detection. These patents establish historical mechanisms Google developed. Current deployment and exact weights require separate evidence.[^semantic-distance][^boilerplate]

The Search Quality Rater Guidelines evaluate Main Content through purpose, effort, originality, skill, accuracy, and satisfaction. These concepts describe what Google asks human evaluators to assess. Ranking-signal use requires separate evidence.[^raters]

Independent controlled tests show context-dependent gains and inconclusive outcomes from heading, structure, prominence, and content changes. Observational studies on word count and content scores show associations with substantial confounding. Together they support hypothesis-driven optimization grounded in each site's evidence.[^h1-test][^structure-test][^content-length][^content-scores]

</details>

[^essentials]: [Google Search Essentials](https://developers.google.com/search/docs/essentials).
[^starter]: [Google: SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).
[^developer]: [Google: SEO guide for web developers](https://developers.google.com/search/docs/fundamentals/get-started-developers).
[^ai-guide]: [Google: Optimizing for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).
[^title-links]: [Google: Influence your title links in search results](https://developers.google.com/search/docs/appearance/title-link).
[^spam]: [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies).
[^ranking-systems]: [Google: A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide).
[^core-2024]: [Google: March 2024 core update and new spam policies](https://developers.google.com/search/blog/2024/03/core-update-spam-policies).
[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^internal-structure]: [Google Content Warehouse API reference](https://google-api-content-warehouse.hexdocs.pm/0.4.0/api-reference.html), including document-region, page-anchor, entity-annotation, salient-term, heading, section, and boilerplate structures.
[^content-quality]: [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html), [PerDocData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.PerDocData.html), and [CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
[^semantic-distance]: [Google patent US7716216B1: Document ranking based on semantic distance between terms in a document](https://patents.google.com/patent/US7716216B1/en).
[^boilerplate]: [Google patent US8898296B2: Detection of boilerplate content](https://patents.google.com/patent/US8898296B2/en).
[^semantic-retrieval]: [Google Research: Leveraging Semantic and Lexical Matching to Improve the Recall of Retrieval Systems](https://research.google/pubs/leveraging-semantic-and-lexical-matching-to-improve-the-recall-of-retrieval-systems-a-hybrid-approach/).
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), including Main Content and Page Quality guidance.
[^content-length]: [Ahrefs: How Long Should Blog Posts Be?](https://ahrefs.com/blog/blog-post-length/).
[^content-scores]: [Ahrefs: Do Higher Content Scores Mean Higher Google Rankings?](https://ahrefs.com/blog/seo-content-score-study/).
[^h1-test]: [SearchPilot: Does Changing an H2 to an H1 Improve Organic Traffic?](https://www.searchpilot.com/resources/case-studies/does-changing-an-h2-to-an-h1-improve-organic-traffic).
[^structure-test]: [SearchPilot: Restructuring HTML SEO split test](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-restructure-html).
[^enrichment-test]: [SearchPilot: The SEO impact of enriching page content](https://www.searchpilot.com/resources/case-studies/the-seo-impact-of-enriching-page-content).
[^intro-test]: [SearchPilot: Changing introductory text and H1](https://www.searchpilot.com/resources/case-studies/changing-introductory-text-and-h1).
