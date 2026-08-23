# How Search Engines Work

Google Search is a query-to-document ranking system. It interprets a query, retrieves candidate documents, scores them with many signals, then re-ranks and presents the result set.

This page describes the system at the level supported by court-released Google material and the 2024 Content Warehouse documentation. Exact formulas, thresholds, and weights remain unknown.

## Ranking Pipeline

| Layer | What the evidence shows |
| --- | --- |
| **Query understanding** | Google's internal debugger exposes query expansion and decomposition before ranking. |
| **Retrieval / index** | Google maintains an inverted index of crawled document content plus separate stores for signals used at query time. |
| **Topicality (T\*)** | Anchors, Body, and Clicks (ABC) are fundamental inputs to query-document relevance. |
| **Quality (Q\*)** | A largely query-independent quality layer contributes authority/trust signals. PageRank is one input. |
| **User interaction** | Navboost stores query-document interaction frequencies segmented by factors such as device and location. |
| **Scoring** | Top-level signals aggregate raw signals into a final information-retrieval score. |
| **Re-ranking** | "Twiddlers" and other systems can re-rank an already selected result set. |

## 1. Query Understanding

Ranking starts with the query, not the page.

In a 2025 DOJ interview, Google engineer Pandu Nayak demonstrated an internal debugger that performs **query expansion and decomposition** before showing document scores. The example rewrote `umass` to `University of Massachusetts` and interpreted names and spelling variants.

A document therefore competes against Google's interpretation of a query, not only its literal string.

## 2. Retrieval and the Search Index

Google engineer Hyung-Jin Kim described the core search index as an inverted index built from crawled document content such as titles and bodies. Query-dependent signals are generally computed or looked up at query time rather than stored as part of that textual index.

The Content Warehouse documentation exposes the much larger document-processing layer around this index: canonicalization, duplicate handling, anchors, per-document data, quality signals, crawl history, and other metadata.

**Indexing is necessary for ranking, but being indexed is not itself evidence of competitive ranking strength.**

## 3. Topicality: Anchors, Body, Clicks

Google's court-released presentation describes three pillars of ranking:

- **Body** — what the document says about itself.
- **Anchors** — what the web says about the document.
- **User interactions** — what users say about the document.

Kim later described **Anchors, Body, and Clicks (ABC)** as the three fundamental signals and key components of **T\* (topicality)**, Google's query-dependent estimate of document relevance.

This is a better model of relevance than keyword density. A page can be associated with a topic through its own content, the links and context pointing to it, and historical query-document interactions.

## 4. Quality: Q\* and PageRank

Relevance is not the entire ranking problem.

Kim described **Q\*** as page quality or trustworthiness and said it is largely static relative to the query. He also described **PageRank** as a signal related to distance from a known-good source and as an input to quality.

Nayak separately confirmed that PageRank remains one factor inside Google's page-quality signals.

The Content Warehouse reinforces the existence of a distinct quality layer. `CompressedQualitySignals` contains fields including:

- `siteAuthority`, documented as applied in Q\*;
- `authorityPromotion`;
- `unauthoritativeScore`;
- `lowQuality`;
- `topicEmbeddingsVersionedData`;
- multiple Q\*-related experimental fields.

These fields establish that the concepts exist in Google's systems. They do **not** expose their current weights or prove that every documented field is active in production ranking.

## 5. Links and Anchors

Links are not represented as simple binary votes.

The leaked `AnchorsAnchor` structure stores anchor text, nearby-context hashes, source quality, locality, timestamps, link metadata, and `pagerankWeight`. Its documentation explicitly says `sourceType` records source-page quality and can act as an anchor-importance indicator.

A useful model is therefore:

**link = relationship + anchor semantics + source context + authority transfer**

The exact transfer functions and gates are not public.

## 6. User Interaction and Navboost

User behavior is part of ranking, but crude "CTR is a ranking factor" language is too imprecise.

Nayak described **Navboost** as a query-document lookup table containing frequencies of user activity by document, with data segmented by location and device and using a recent historical window. Kim connected historical clicks and return-to-SERP behavior to ABC/topicality.

Google also explicitly accounts for position bias, so raw click-through rate is not an adequate model of the system.

## 7. Final Scoring and Re-ranking

Google does not rank with one formula exposed to SEOs.

Nayak described more than 100 raw signals. Top-level signals aggregate lower-level signals and are combined into a **Final IR** score. Traditional signals coexist with machine-learned systems such as RankBrain, DeepRank, and RankEmbed. Re-ranking systems can then modify the selected results.

A defensible abstraction is:

`rank(query, document) = f(relevance, quality, interactions, learned signals, re-ranking)`

This is a conceptual model, not Google's formula.

## Sources

- [DOJ UPX0004 — The 3 Pillars of Ranking](https://www.justice.gov/d9/2023-11/417508.pdf)
- [DOJ PXR0356 — Interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [Content Warehouse — API reference](https://google-api-content-warehouse.hexdocs.pm/0.4.0/api-reference.html)
