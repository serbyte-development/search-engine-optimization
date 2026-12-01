# SEO Content

SEO Content is the work of planning, creating, reviewing, and maintaining content that satisfies a search need.

The work begins after [Keyword Research](../keyword-research/) identifies a search opportunity and [Information Architecture](../seo-fundamentals/information-architecture/) establishes what resource should satisfy it. [On-Page SEO](../on-page-seo/) implements the finished content through headings, titles, snippets, links, images, and document structure.

## The SEO Content Lifecycle

```mermaid
flowchart LR
    K[Selected search opportunity] --> R[Defined resource]
    R --> P[Content planning]
    P --> C[Content creation & quality]
    C --> O[On-Page implementation]
    O --> M[Measure search response]
    M --> L[Content maintenance & lifecycle]
    L --> P
```

| Area | Scope |
| --- | --- |
| **[Content Planning](./content-planning/)** | Defines the resource's editorial purpose, audience task, scope, coverage, evidence needs, format, assets, and brief. |
| **[Content Creation & Quality](./content-creation-and-quality/)** | Researches, sources, drafts, edits, validates, and improves the substantive content for originality, accuracy, useful detail, and production quality. |
| **[Content Maintenance & Lifecycle](./content-maintenance-and-lifecycle/)** | Audits existing content and decides when to keep, update, rewrite, consolidate, repurpose, or retire it as information, demand, and site needs change. |

Maintenance can reveal the need for a revised brief, additional research, a rewrite, or retirement.

## Content Supplies Relevance Evidence

Google engineer Hyung-Jin Kim described **Body** terms as one of the three fundamental ABC inputs to Topicality, alongside Anchors and Clicks. Topicality is query-dependent evidence about how relevant a document is to a query.[^pxr0356]

Pandu Nayak described Google's traditional ranking approach as BM25-style information retrieval and RankEmbed as placing queries and documents into a shared embedding space using semantic properties.[^pxr0357] Google-authored information-retrieval research independently shows that lexical and semantic retrieval can surface complementary sets of relevant documents.[^hybrid]

Use accurate terminology and let the reader's task, subject matter, and resource scope determine the depth of coverage. See [How Google Search Works](../how-google-search-works/) for more on retrieval and ranking.

## Content Quality Is Multi-Dimensional

Google's disclosed Quality/Q* system treats document quality as a composite. Kim described Quality as a major ranking bucket that is generally less query-dependent than Topicality, with PageRank as one input.[^pxr0356] Nayak likewise described Q* as Google's measure of document quality and PageRank as one factor feeding page-quality signals.[^pxr0357]

Internal technical artifacts show that Google also represents content-derived quality concepts. `QualityNsrPQData.contentEffort` is documented as an LLM-based effort estimate for article pages. `PerDocData.OriginalContentScore` records an original-content score for a limited class of pages.[^quality-nsr][^perdoc] These fields establish represented concepts inside Google systems. Their current weight, deployment, and publisher-facing optimization targets remain undisclosed.

The Search Quality Rater Guidelines evaluate how well Main Content achieves its purpose, considering effort, originality, talent or skill, and accuracy where relevant.[^raters] These are human evaluation criteria; their relationship to individual ranking weights remains undisclosed.

For editorial work, quality depends on the resource and task. Useful checks include:

- whether the content completes the reader's task
- factual accuracy and appropriate sourcing
- original information, analysis, examples, data, or presentation where the subject benefits from them
- enough detail to explain the important mechanisms, decisions, or constraints
- clear evidence boundaries between established facts, inference, and practitioner experience
- appropriate expertise, review, and production effort for the consequences of getting the answer wrong

The source, format, and production method can vary. Human writing, AI-assisted drafting, structured data, templates, subject-matter experts, and editorial teams all require page-specific judgment about accuracy and usefulness.

## Content Planning: Define the Editorial Job

Use the selected keyword or query cluster as evidence of demand and reader language. A useful content plan defines:

1. **Reader task.** The problem and intended outcome.
2. **Coverage.** The questions, mechanisms, entities, comparisons, and examples needed, plus adjacent topics to cover elsewhere.
3. **Evidence.** Primary sources, expert input, original data, demonstrations, or other proof.
4. **Format.** A guide, comparison, reference, tool, dataset, video, product page, or other suitable resource.
5. **Acceptance criteria.** The factual, editorial, visual, and review requirements for publication.

The content brief records these decisions and gives the creator room to adapt the explanation as research progresses.

### Plan topical coverage around the resource

Keyword clustering can reveal related searches and overlooked aspects of a topic. Use subject knowledge and query evidence to decide which aspects help the reader complete the task. A separate resource may be useful when a related search serves an independent need.

## Content Creation & Quality: Build and Validate the Resource

Creation turns the brief into a publishable resource. The workflow varies with the subject:

1. **Research** the subject beyond the current search results.
2. **Source** important claims appropriately.
3. **Gather** first-party knowledge, examples, data, or demonstrations where they add value.
4. **Draft** around the resource's purpose and evidence.
5. **Review** factual accuracy, completeness, originality, and clarity.
6. **Create or source** useful supporting media.
7. **Prepare** the finished content and assets for page-level and technical implementation.

SEO copywriting communicates the subject clearly using accurate terminology and reader language. Commercial pages can also persuade readers to act while answering their informational needs.

### Diagnose before adding or removing content

Controlled SEO experiments reinforce the need for page-specific diagnosis. SearchPilot reported a statistically significant organic-traffic gain after enriching a retailer's thin nutritional-information pages with useful supporting content.[^enrichment-test] A separate controlled test found a statistically significant mobile organic-traffic increase after removing boilerplate SEO-oriented text from ecommerce category pages.[^remove-seo-text]

The effects are specific to the tested sites and templates. Diagnose missing substance and unnecessary copy before choosing an edit.

## Content Maintenance & Lifecycle: Audit and Act

Published content can become inaccurate, incomplete, redundant, or poorly aligned with current demand.

Google internal structures include a `lastSignificantUpdate` timestamp, semantic-date information, and freshness-related data used by search-time systems.[^perdoc] Google patents also document query-dependent freshness models using document age, content changes, links, traffic, and user behavior.[^freshness-patent] Patent evidence establishes documented mechanisms. Exact current production use and weighting require separate evidence.

Freshness therefore depends on the information need. A historical definition may remain useful for years. A price comparison, current regulation, product recommendation, event result, or software guide can become materially wrong much faster.

### Audit before changing content

A content audit brings together evidence of search and business performance, factual accuracy, coverage, accumulated backlinks, overlap with other resources, maintenance cost, and future usefulness.

Use that evidence to decide whether the resource still meets its intended task. Keep it unchanged, correct, update, rewrite, consolidate, repurpose, or retire it according to the diagnosis. Measure the result against the search and business evidence collected before the change.

When an audit reveals overlapping resources, resolve the [information architecture](../seo-fundamentals/information-architecture/) decision before merging their content. Use [Technical SEO](../technical-seo/) to implement the resulting redirects, canonicals, status codes, and indexing changes.

## Content Across an SEO Program

Use [SEO Strategy](../seo-strategy/) to prioritize investment, forecast demand, allocate production resources, and plan tests across a content portfolio. Programmatic content and AI-assisted production still require editorial review and introduce further requirements for templates, site architecture, rendering, and quality controls at scale.

See [Link Building](../link-building/) for external link acquisition, outreach, and digital PR. [AI SEO](../ai-seo/) covers AI Overviews, AI Mode, LLM citations, AI crawlers, and generative-search visibility.

## Myths

### Updating the publication date makes old content fresh for Google

Google represents significant updates and query-dependent freshness. Internal document data includes `lastSignificantUpdate` and semantic dates, while Google's freshness patent models document changes alongside other freshness evidence.[^perdoc][^freshness-patent]

Update a resource when its facts, task, coverage, or underlying subject have materially changed. A publication-date change alone provides weak evidence of a substantive revision.

### Google automatically penalizes AI-generated content

Google Search Liaison Danny Sullivan described the relevant concerns as usefulness and scaled content abuse, including content produced at scale by AI or humans for ranking purposes.[^search-liaison-ai] Internal Google artifacts also represent an LLM-based content-effort estimate for article pages.[^quality-nsr]

Apply the same editorial review to AI-assisted production: verify accuracy, sourcing, originality, useful contribution, and fitness for the resource's purpose.

### Topical coverage means publishing every keyword and subtopic

Google's disclosed systems support both lexical and semantic query-document relevance.[^pxr0356][^pxr0357][^hybrid] Use related searches and subject knowledge to identify useful coverage. Keep each resource focused on the task it exists to satisfy.

## Evidence and Interpretation

Court-released engineer interviews provide the strongest direct evidence for Google's topicality, semantic representations, and quality systems. Content Warehouse fields establish represented concepts; current deployment and weighting remain unresolved. Research and patents describe mechanisms within experimental or historical limits. Rater guidelines supply human evaluation criteria, and SearchPilot experiments provide causal evidence within the tested sites and templates.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^hybrid]: [Google Research: Leveraging Semantic and Lexical Matching to Improve the Recall of Retrieval Systems: A Hybrid Approach](https://research.google/pubs/leveraging-semantic-and-lexical-matching-to-improve-the-recall-of-retrieval-systems-a-hybrid-approach/).
[^quality-nsr]: [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html).
[^perdoc]: [Google Content Warehouse: PerDocData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.PerDocData.html).
[^raters]: [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf).
[^freshness-patent]: [Google patent US8549014B2: Document scoring based on document content update](https://patents.google.com/patent/US8549014B2/en).
[^enrichment-test]: [SearchPilot: The SEO Impact of Enriching Page Content](https://www.searchpilot.com/resources/case-studies/the-seo-impact-of-enriching-page-content).
[^remove-seo-text]: [SearchPilot: How does removing SEO text impact SEO performance?](https://www.searchpilot.com/resources/case-studies/removing-seo-text-2024).
[^search-liaison-ai]: [Search Engine Roundtable: Interview with Google Search Liaison Danny Sullivan on the August 2024 core update](https://www.seroundtable.com/interview-google-august-core-update-38024.html).
