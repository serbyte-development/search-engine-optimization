# Google Retrieval

Retrieval is the stage where Google selects candidate documents from its search index for an interpreted query. Ranking can only compare documents that retrieval brings into the candidate set.

Court evidence describes an inverted organic-search index and learned query-document embedding models used in retrieval and ranking.

## Retrieval Pipeline

```mermaid
flowchart LR
    Q[Interpreted query] --> I[Search index]
    Q --> M[Query-document models]
    I --> C[Candidate documents]
    M --> C
    C --> S[Scoring & ranking]
```

| Component | Role |
| --- | --- |
| **Query representation** | Input produced by **[Query Understanding](../query-understanding/)** for candidate selection. |
| **Search index** | Provides searchable crawled document content from Google's organic web index. |
| **Matching systems** | Estimate which documents may be relevant enough to consider. |
| **Candidate set** | Narrows the searchable corpus to documents that can enter later scoring. |
| **Ranking** | Scores and orders the retrieved candidates. |

## Retrieval Narrows the Search Space

Google's search index contains an enormous corpus. Retrieval reduces that corpus to candidate documents that later scoring systems can evaluate.

Court-released evidence describes indexed document data as separate from query-time processing and shows that learned systems can operate across retrieval and ranking. Pandu Nayak described **[RankEmbed](./rankembed/)** as a dual-encoder model that embeds queries and documents into a shared space and can be used for both tasks.

## Retrieval Mechanisms

Court evidence supports an inverted organic-search index and **[RankEmbed](./rankembed/)**, a learned model that places queries and documents in a shared embedding space for retrieval and ranking. Pandu Nayak described RankEmbed as extremely fast and high quality on common queries while noting weaker performance on tail queries. For this repository, RankEmbed is nested beneath `retrieval/` because trial evidence describes RankEmbedBERT retrieving additional documents for later scoring; ranking references its scoring role contextually.

## Retrieval and Ranking

Retrieval determines which documents can enter later scoring. **[Google Ranking](../ranking/)** determines how retrieved candidates are scored and ordered.

RankEmbed explicitly spans retrieval and ranking, while the exact boundary of other internal computations remains undisclosed. **Topicality/T\*** is a ranking-stage relevance layer; retrieval here refers to candidate selection.

## What Retrieval Means for SEO

Search visibility requires an indexed document to be selected as a plausible candidate for the interpreted query.

**[Keyword Research](../../keyword-research/)** covers demand and target selection; **[On-Page SEO](../../on-page-seo/)** and **[SEO Content](../../seo-content/)** shape document relevance. Retrieval describes Google's candidate-selection mechanism.

## Evidence

> [!NOTE]
> Court evidence establishes the inverted organic-search index, query-time processing, and a RankEmbedBERT retrieval role. Google's complete candidate-generation architecture, thresholds, and routing remain undisclosed.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact — retrieval testimony](https://www.justice.gov/d9/2024-02/420260.pdf)

</details>
