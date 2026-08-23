# How Google Search Works

Google Search discovers and processes documents into searchable indexes, then interprets queries, retrieves candidate documents, scores and re-ranks them, and composes the search results.

This page describes Google Search at the level supported by court-released Google material and Content Warehouse documentation. Systems such as Q*, Navboost, RankEmbed, and Twiddlers are Google-specific; exact formulas, weights, and thresholds remain undisclosed.

## The Google Search Pipeline

```mermaid
flowchart LR
    D[Discovery] --> C[Crawling]
    C --> P[Processing]
    P --> I[Index]
    Q[Search query] --> U[Query understanding]
    I --> R[Candidate retrieval]
    U --> R
    R --> S[Scoring & ranking]
    S --> RR[Re-ranking]
    RR --> SERP[Search results]
```

| Stage | What Google does |
| --- | --- |
| **Discovery** | Google learns that a URL or document exists, often through links, known URLs, feeds, or other discovery systems. |
| **Crawling** | Googlebot requests the document and resources needed to process it. |
| **Processing** | Google processes content, links, metadata, rendered output, and other document information. |
| **Indexing** | Searchable document representations and signals are stored so documents can participate in retrieval. |
| **Query understanding** | Google interprets, expands, rewrites, decomposes, or otherwise represents the query for search. |
| **Retrieval** | Candidate documents are selected from the index for the interpreted query. |
| **Scoring & ranking** | Many signals are combined to score and order candidate documents. |
| **Re-ranking** | Additional Google systems can adjust an already selected or scored result set. |
| **Presentation** | Ranked documents and search features are composed into the final Google Search results. |

> [!IMPORTANT]
> A document must be discoverable, processable, indexed, and retrievable to compete. Signals can influence retrieval, scoring, and later re-ranking stages.

## How Google Ranks Documents

Court-released Google material describes **Body, Anchors, and User Interactions** as the three pillars of ranking. More recent engineer interviews describe a system with more than 100 raw signals, query expansion and decomposition, quality signals, PageRank, interaction systems, machine-learned signals, combined scoring, and re-ranking.

| Component | Evidence-supported role |
| --- | --- |
| **Body** | What the document itself communicates about its subject. |
| **Anchors** | What links and their surrounding context communicate about the document. |
| **User interactions** | Searcher interactions that can provide query-document information. |
| **PageRank** | A link-based signal that continues to contribute to Google's quality signals. |
| **Q\*** | A largely query-independent quality signal related to page and site quality, built from multiple underlying signals. |
| **Navboost** | A query-document interaction signal/system using click information segmented by factors such as location and device. |
| **RankEmbed** | A dual-encoder query-document embedding model described as being used for retrieval and ranking. |
| **Twiddlers** | Systems that re-rank an already selected result set. |

> [!WARNING]
> The evidence confirms described systems, signals, and internal fields. Exact weights, thresholds, production status, and query-specific causal importance remain undisclosed.

## Ranking Is a Pipeline of Algorithms

```mermaid
flowchart LR
    Q[Query] --> U[Understanding]
    U --> R[Candidate retrieval]
    R --> T[Topicality / relevance]
    T --> QL[Quality signals]
    QL --> I[Interaction & learned signals]
    I --> S[Combined score]
    S --> RR[Re-ranking]
```

Google's own debugging material shows query expansion and decomposition before scoring. Candidate documents then carry many signals, including measures related to topicality and quality. Those signals can be combined into scores, after which systems such as Twiddlers can change the ordering again.

This is why reducing SEO to a list of "ranking factors" is misleading. Search visibility depends on multiple stages and systems, and the limiting stage can differ by document and query.

## What This Means for SEO

| Google Search process | SEO concern |
| --- | --- |
| **Discovery** | Create findable URLs and meaningful link paths. |
| **Crawling** | Make important documents and required resources accessible. |
| **Processing & indexing** | Make the intended document, content, relationships, and canonical version interpretable. |
| **Query understanding** | Understand the language, entities, meanings, and intents behind search demand. |
| **Retrieval** | Build documents that can be selected as relevant candidates for the right queries. |
| **Ranking** | Strengthen relevance, quality, authority, usefulness, and other evidence the ranking systems can use. |
| **Re-ranking** | Additional systems can change the order after initial scoring. |
| **Presentation** | Account for the actual SERP, search features, and interfaces through which visibility is delivered. |

The practical consequence is that SEO disciplines are connected. **[Technical SEO](../technical-seo/)** affects access and interpretation; **[Keyword Research](../keyword-research/)** helps model query demand and intent; **[On-Page SEO](../on-page-seo/)** and **[SEO Content](../seo-content/)** shape document relevance; **[Link Building](../link-building/)** changes external relationships and authority context; and **[SEO Analytics & Measurement](../seo-analytics/)** observes how search systems respond.

## Evidence

> [!NOTE]
> Claims about Google's internal search and ranking systems are based primarily on court-released Google evidence and Content Warehouse documentation. The evidence establishes systems and relationships, but not every current production weight, threshold, or causal effect.

<details>
<summary><strong>Primary evidence used on this page</strong></summary>

- [DOJ Trial Exhibit UPX0004 — Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl)
- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Google Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)

</details>
