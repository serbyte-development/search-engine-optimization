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
| **[Whole-page ranking](./whole-page-ranking/)** | Ranks and organizes web results and other Search features across the SERP. |

**[Knowledge Graph](./knowledge-graph/) is a cross-stage entity and relationship system.** PXR0356 shows it supplying relationship information to traditional search beyond visible knowledge panels; the disclosed evidence does not reveal its full internal routing.

> [!IMPORTANT]
> Discovery occurs during Crawling. Indexing begins with post-fetch document processing. Ranking includes web-result re-ranking. Whole-page ranking covers Tangram's page-level ranking and organization across web results and other Search features.

## Named Systems by Primary Stage

Named Google systems map to the stage that primarily performs their documented mechanism.

| System or signal | Primary stage | Architectural role |
| --- | --- | --- |
| **RankEmbed** | Retrieval | Learned query-document representation used for retrieval and downstream ranking. |
| **QBST** | Ranking | Traditional ranking/memorization system described as helping identify relevant documents. |
| **Topicality / T\*** | Ranking | Query-dependent relevance scoring. |
| **Quality / Q\*** | Ranking | Quality scoring layer that includes PageRank as an input. |
| **Navboost** | Ranking | Query-document interaction information used in web ranking. |
| **RankBrain / DeepRank** | Ranking | Learned ranking systems and signals with query-side behavior relevant to Query Understanding. |
| **[Twiddlers](./ranking/twiddlers/)** | Ranking | Specialized components that re-rank already selected results by applying boosts and other ranking recommendations. |
| **Glue and Tangram/Tetris** | Whole-page ranking | Composition and ranking across web results and other Search features. |

## What This Means for SEO

| Google Search boundary | Primary practitioner concern |
| --- | --- |
| **Crawling** | **[Technical SEO](../technical-seo/)** covers crawlability and discovery implementation. |
| **Indexing** | **[Technical SEO](../technical-seo/)** and page/content implementation cover indexability, rendering, canonical controls, and document interpretation. |
| **Query understanding** | **[Keyword Research](../keyword-research/)** covers search demand, intent, and target selection. |
| **Retrieval** | **[On-Page SEO](../on-page-seo/)** and **[SEO Content](../seo-content/)** shape query-document relevance. |
| **Ranking** | On-Page SEO, SEO Content, and **[Link Building](../link-building/)** affect relevance, quality, link relationships, and authority. |
| **Whole-page ranking** | Specialized search topics cover feature-specific systems; **[AI SEO](../ai-seo/)** covers AI-mediated search experiences; **[SEO Analytics & Measurement](../seo-analytics/)** covers SERP and feature measurement. |
| **Knowledge Graph** | **[Technical SEO](../technical-seo/)**, On-Page SEO, and SEO Content cover structured data and entity expression. |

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
