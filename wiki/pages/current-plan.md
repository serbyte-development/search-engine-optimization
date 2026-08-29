# Current Plan

Verified 2026-08-29.

## Locked initial root ontology

The public repository has 13 first-level authority hubs:

1. `how-google-search-works/`
2. `seo-fundamentals/`
3. `keyword-research/`
4. `technical-seo/`
5. `on-page-seo/`
6. `seo-content/`
7. `link-building/`
8. `local-seo/`
9. `seo-strategy/`
10. `seo-analytics/`
11. `ecommerce-seo/`
12. `international-seo/`
13. `ai-seo/`

These are the locked **initial** top-level authority clusters. They should not churn during normal child-topic research. Change a root only when substantial evidence shows the top-level ontology is wrong.

`seo-tools/` is intentionally not a root. Tools are a cross-cutting resource/entity class and should be assigned to the discipline they support or surfaced later through a cross-cutting index.

## Level 2 state

All seven substantive Level 2 pages now exist under `how-google-search-works/`: `crawling/`, `indexing/`, `query-understanding/`, `retrieval/`, `ranking/`, `whole-page-ranking/`, and `knowledge-graph/`. No placeholder child scaffold exists; the previous scaffold remains removed so research is not anchored by inherited folders.

The current Level 2 ontology for `how-google-search-works/` has seven topics:

`crawling`, `indexing`, `query-understanding`, `retrieval`, `ranking`, `whole-page-ranking`, `knowledge-graph`

The first six are pipeline or serving boundaries. `knowledge-graph` is intentionally different: an independently coherent cross-stage Google system used across query interpretation and Search features.

All seven are written. Future folders should be created only as substantive landing-page `README.md` content is written. See [Topical Graph](./topical-graph.md).

`seo-fundamentals/` has now been rebuilt as the shared conceptual layer beneath the discipline roots. Its current Level 2 ontology has three topics:

`relevance`, `authority`, `information-architecture`

All three Fundamentals Level 2 pages are now substantive: `relevance/`, `authority/`, and `information-architecture/`. `authority/` distinguishes link-derived/source-level authority from Google's broader quality systems. `information-architecture/` owns the conceptual organization and identity of resources, while discipline-specific technical, ecommerce, international, and content implementations stay in their respective roots. No Fundamentals child pages are currently justified.

The first evidence-supported `how-google-search-works/` Level 3 batch is also substantive:

- `ranking/topicality/`
- `ranking/navboost/`
- `ranking/quality/`
- `retrieval/rankembed/`
- `whole-page-ranking/glue/`

These pages deepen already-established mechanism boundaries rather than adding new Level 2 categories. `ranking/quality/pagerank/` and `ranking/twiddlers/` are now substantive. The earlier Twiddlers rejection was reversed after additional evidence surfaced: PXR0357 independently establishes its re-ranking role, while Google's 2018 internal Twiddler guide documents boost mechanics, predoc/lazy execution, a framework supporting hundreds of Twiddlers, and more than 65 active in WebMixer at that time. Current Twiddler counts remain undisclosed.

## Next steps

1. Research the remaining root graphs from a blank slate and create child folders only after their entities and boundaries are supported well enough to avoid premature scaffolding.
2. Research each substantive page using the [Editorial Source Methodology](./editorial-source-methodology.md) and write it using [Content Authoring](./content-authoring.md).
3. Add contextual cross-links only where related concepts genuinely help the reader.
4. Define the indexing/ranking baseline before publishing.
5. Publish once the first meaningful content cluster is coherent enough to observe.

## How Google Search Works Level 2 boundaries

- **Crawling** owns URL discovery, crawl scheduling, fetching, and recrawling. Its boundary ends at the handoff of fetched responses/resources; Technical SEO owns publisher-side crawlability controls and optimization.
- **Indexing** owns post-fetch document processing, rendering/extraction as needed for representation, duplicate/canonical selection, searchable representation, and index storage. Technical SEO owns publisher-side indexability, rendering, and canonical implementation.
- **Query Understanding** owns query-side interpretation, expansion, rewriting, and decomposition. Keyword Research owns demand, intent research, prioritization, and targeting decisions.
- **Retrieval** owns candidate selection from the index and retrieval models. For this repository, RankEmbed is nested here because trial evidence explicitly describes RankEmbedBERT retrieving additional documents for later scoring; ranking can reference its scoring role.
- **Ranking** owns relevance/quality scoring, interaction systems, score aggregation, initial web-result ordering, and web-result re-ranking. QBST, Topicality/T*, Quality/Q*, Navboost, RankBrain, DeepRank, and Twiddlers belong beneath this boundary; PageRank belongs beneath ranking quality.
- **Whole-Page Ranking** owns page-level ranking and organization across web results and other Search features. Tangram/Tetris belongs here; Glue is one interaction-derived input. Remedies evidence specifically ties Tangram/Glue to AI Overview triggering, but does not provide a complete execution sequence or universal feature architecture. Feature-specific systems stay with their relevant branches; Analytics owns observation and measurement.
- **Knowledge Graph** is modeled outside the serial pipeline in this repository. PXR0356 shows Knowledge Graph information supplied to traditional search beyond visible panel use; public Google explanations support entity/relationship and knowledge-panel behavior. Query-side interpretation stays in Query Understanding; searchable web-document representation stays in Indexing; final result composition stays in Whole-Page Ranking.

Named mechanisms get one primary ontology home once evidence supports the assignment. Secondary stages can explain cross-stage behavior contextually. QBST belongs beneath Ranking because the cited trial record describes it as a traditional ranking/memorization system. SpamBrain remains a lower-level candidate pending a dedicated spam-system boundary review.

## Root boundary notes

- **How Google Search Works** explains Google's crawl/index pipeline, query processing, retrieval, web ranking, whole-page result systems, and cross-stage entity systems.
- **SEO Fundamentals** establishes the core conceptual model used across disciplines.
- **SEO Strategy** covers planning, prioritization, testing, roadmaps, and strategic decisions.
- **SEO Analytics & Measurement** covers observing, attributing, evaluating, and reporting organic-search performance.
- **AI SEO** is the broad authority root; GEO and AEO are child concepts, not competing root names.
- **Link Building** remains the root term; broader off-page signals can connect contextually where they belong.
- **Local, Ecommerce, and International SEO** are specialization roots because each supports a large coherent graph with distinct mechanisms, search environments, and implementation problems.

## Related

- [Topical Graph](./topical-graph.md)
- [Project Overview](./project-overview.md)
- [Research Findings](./research-findings.md)
- [Editorial Source Methodology](./editorial-source-methodology.md)
- [Content Authoring](./content-authoring.md)
