# How Google Search Works

Google Search discovers and processes documents into searchable indexes, then interprets queries, retrieves candidate documents, scores and re-ranks them, and composes the search results.

Court-released Google material and Content Warehouse documentation expose parts of this architecture, including systems such as Q*, Navboost, RankEmbed, and Twiddlers.

## The Google Search Pipeline

```mermaid
flowchart LR
    C[Crawling: discover & fetch] --> I[Indexing: process & store]
    Q[Search query] --> U[Query understanding]
    I --> R[Candidate retrieval]
    U --> R
    R --> S[Web ranking & re-ranking]
    S --> W[Whole-page ranking]
    W --> SERP[Search results]
```

| Boundary | What Google does |
| --- | --- |
| **[Crawling](./crawling/)** | Discovers URLs, schedules known URLs, fetches documents and resources, and revisits them over time. |
| **[Indexing](./indexing/)** | Performs post-fetch document processing, resolves duplicate/canonical relationships, and builds searchable representations and stored document data. |
| **[Query understanding](./query-understanding/)** | Expands, rewrites, decomposes, or otherwise represents the query for downstream search systems. |
| **[Retrieval](./retrieval/)** | Selects candidate documents from the index for the interpreted query. |
| **[Ranking](./ranking/)** | Scores and orders retrieved web documents, then can re-rank that web-result set. |
| **Whole-page ranking** | Composes ranked web results with other Search features and orders the final result page. |

**Knowledge Graph is a cross-cutting system, not a serial pipeline stage.** Court-released material shows it supplying entity and relationship information to traditional search and appearing through Search features, so it remains a separate Level 2 topic rather than being forced beneath Query Understanding or Whole-Page Ranking.

> [!IMPORTANT]
> Discovery belongs to Crawling. Post-fetch document processing belongs to Indexing. Web-result re-ranking belongs to Ranking. Whole-page ranking begins when Google composes across result types and Search features.

## Named Systems Fit Beneath Those Boundaries

Named Google systems should live under the stage that primarily owns their mechanism instead of competing with stages as Level 2 peers.

| System or signal | Primary home | Architectural role |
| --- | --- | --- |
| **RankEmbed** | Retrieval | Learned query-document representation used for retrieval, with downstream ranking use referenced contextually. |
| **QBST** | Ranking | Traditional ranking/memorization system described as helping identify relevant documents. |
| **Topicality / T\*** | Ranking | Query-dependent relevance scoring. |
| **Quality / Q\*** | Ranking | Quality scoring layer; PageRank belongs beneath this quality branch. |
| **Navboost** | Ranking | Query-document interaction information used in web ranking. |
| **RankBrain / DeepRank** | Ranking | Learned ranking systems/signals; query-side behavior can be referenced from Query Understanding. |
| **Twiddlers** | Ranking | Re-ranking of an already selected web-result set. |
| **Glue and Tangram/Tetris** | Whole-page ranking | Composition and ranking across web results and other Search features. |

The **Knowledge Graph** remains Level 2 because it is an independently coherent Google entity/relationship system spanning multiple search contexts rather than an implementation detail of one stage.

## What This Means for SEO

| Google Search boundary | Primary practitioner concern |
| --- | --- |
| **Crawling** | Crawlability and discovery implementation belong to **[Technical SEO](../technical-seo/)**. |
| **Indexing** | Indexability, rendering, canonical controls, and document interpretation cross **[Technical SEO](../technical-seo/)** and page/content implementation. |
| **Query understanding** | Search demand, intent, and target selection belong to **[Keyword Research](../keyword-research/)**. |
| **Retrieval** | Query-document relevance is shaped through **[On-Page SEO](../on-page-seo/)** and **[SEO Content](../seo-content/)**. |
| **Ranking** | Relevance, quality, link relationships, and authority connect to On-Page SEO, SEO Content, and **[Link Building](../link-building/)**. |
| **Whole-page ranking** | SERP composition and feature visibility connect to specialized search roots and **[SEO Analytics & Measurement](../seo-analytics/)**. |
| **Knowledge Graph** | Entity clarity and factual consistency can be influenced by content and technical implementation, while this cluster explains Google's entity system itself. |

This cluster owns **Google's mechanisms**. The other SEO roots own practitioner research, implementation, acquisition, strategy, and measurement. Cross-links connect those views without duplicating their tactics here.

## Evidence

> [!NOTE]
> Claims about Google's internal search and ranking systems are based primarily on court-released Google evidence and Content Warehouse documentation. Disclosure establishes systems, fields, and relationships; it does not establish current production use, weight, threshold, or causal importance for every disclosed item.

<details>
<summary><strong>Primary evidence used on this page</strong></summary>

- [DOJ Trial Exhibit UPX0004 — Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl)
- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact — retrieval, QBST, and whole-page ranking testimony](https://www.justice.gov/d9/2024-02/420260.pdf)
- [Google Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Google Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)

</details>
