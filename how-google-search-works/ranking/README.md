# Google Ranking

Ranking is how Google scores and orders documents retrieved for an interpreted query. Court-released Google material describes a layered system with more than 100 raw signals, aggregated top-level signals, a combined **Final IR** score, and later re-ranking systems.

Ranking is query-document specific. The same indexed page can score very differently across queries because relevance and several other signals depend on the interpreted search.

## Ranking Pipeline

```mermaid
flowchart LR
    C[Retrieved candidates] --> R[Raw signals]
    R --> T[Top-level signals]
    T --> F[Final IR score]
    F --> O[Initial document order]
    O --> W[Twiddlers / re-ranking]
    W --> S[Ranked web results]
```

| Layer | Evidence-supported role |
| --- | --- |
| **Raw signals** | Individual measurements derived from documents, links, interactions, models, labels, and other data. |
| **Top-level signals** | Aggregates of lower-level signals used by the ranking system. |
| **Final IR** | Combined score across top-level signals shown in Google's internal debugger. |
| **Initial order** | Candidate documents are ordered from their combined scores. |
| **Re-ranking** | **[Twiddlers](./twiddlers/)** can apply boosts to already selected results. |

## High-Level Ranking Buckets

Google engineer Hyung-Jin Kim identified three high-level buckets that compose the final information-retrieval score:

| Bucket | What it represents |
| --- | --- |
| **[Topicality / ABC](./topicality/)** | Query-dependent relevance built around Anchors, Body, and Clicks. |
| **[Navboost](./navboost/)** | Query-document interaction information derived from user activity. |
| **[Quality](./quality/)** | Largely query-independent page/site quality, including Q* and inputs such as PageRank. |

These buckets summarize the scoring structure described by Kim. **[Topicality/T*](./topicality/)**, **[Quality/Q*](./quality/)**, **[Navboost](./navboost/)**, and **[Twiddlers](./twiddlers/)** belong beneath `ranking/`; PageRank belongs beneath the quality branch. Learned models can also generate signals that feed the broader ranking system.

## Raw Signals and Final IR

Pandu Nayak's 2025 DOJ interview describes Google as using **more than 100 raw signals**. Top-level signals aggregate those raw signals, and Google's debugger displayed a total score labeled **Final IR** for each blue-link document.

The interview notes describe top-level signals as a linear combination of the logs of individual raw signals. This establishes a combined scoring layer while leaving the full formula and many underlying signals undisclosed.

**[Retrieval](../retrieval/)** determines the candidate set. Ranking combines evidence to score and order those candidates for the query.

## Traditional and Learned Signals

Google combines engineered ranking signals with machine-learned systems. Nayak described Google's traditional approach as being in the style of Okapi BM25, followed by greater reliance on RankEmbed, RankBrain, and DeepRank to generate signals.

He also reported that combining traditional signals with signals predicted by learned models produced better outcomes. Kim separately described almost every signal aside from RankBrain and DeepRank as hand-crafted and therefore analyzable and adjustable by engineers. In this ontology, RankBrain and DeepRank belong beneath Ranking; **[RankEmbed](../retrieval/rankembed/)** is nested beneath Retrieval because disclosed evidence gives it both retrieval and ranking roles.

## Ranking Continues After the Score

Final IR can be followed by additional re-ranking before the visible result order. **[Twiddlers](./twiddlers/)** are smaller, specialized ranking components that operate on already selected results and can apply boosts that change document scores and positions. Google's internal documentation describes a framework built for many different Twiddlers rather than one monolithic re-ranking algorithm.

The disclosed architecture separates three downstream mechanisms:

1. **Initial ranking** scores and orders retrieved web documents.
2. **Re-ranking** modifies an already selected web-result set and remains inside `ranking/`.
3. **[Whole-page ranking](../whole-page-ranking/)** composes web results with other Search features and remains a separate Level 2 boundary.

## What Ranking Means for SEO

Google ranking combines multiple forms of evidence for a query-document pair:

- **relevance:** whether the document strongly matches the interpreted query
- **quality:** whether Google has evidence supporting page/site trust and quality
- **links and authority:** including PageRank and anchor relationships
- **user interactions:** query-document history represented in systems such as Navboost
- **learned signals:** model-derived representations such as RankEmbed

SEO work therefore maps to several ranking inputs at once. **[On-Page SEO](../../on-page-seo/)** and **[SEO Content](../../seo-content/)** shape relevance; **[Link Building](../../link-building/)** changes link relationships; and **[Technical SEO](../../technical-seo/)** keeps the document eligible for the upstream pipeline.

## Evidence

> [!NOTE]
> The DOJ evidence supports the architecture described here at a high level. It exposes named signals, buckets, and scoring relationships while leaving most production weights and exact formulas undisclosed.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact — whole-page ranking testimony](https://www.justice.gov/d9/2024-02/420260.pdf)

</details>
