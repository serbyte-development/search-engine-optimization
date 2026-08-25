# Google Indexing

Indexing is the post-fetch document processing Google uses to build and retain searchable representations. The indexing pipeline analyzes document information, resolves duplicate and canonical relationships, stores document data, and prepares information used later at query time.

A successful **[crawl](../crawling/)** supplies input to indexing. Google can still decline to index a crawled document, choose another canonical representative, or retain a document that rarely becomes relevant enough to retrieve.

## Indexing Pipeline

```mermaid
flowchart LR
    C[Crawled document] --> P[Post-fetch processing]
    P --> D[Duplicate / canonical analysis]
    D --> R[Document representation]
    R --> I[Search index]
    R --> S[Stored document signals]
    I --> Q[Query-time retrieval]
    S --> Q
```

| Stage | What happens |
| --- | --- |
| **Document processing** | Google analyzes fetched content, renders when needed, and extracts information used to construct searchable document representations. |
| **Duplicate analysis** | Similar documents can be grouped so Google can identify a representative document for serving. |
| **Canonical selection** | Google selects the document it considers representative of a duplicate cluster. |
| **Representation** | Searchable terms and document-level information are converted into forms Google's retrieval systems can use. |
| **Storage** | Searchable content enters Google's index while other signals may live in separate stores or document data structures. |
| **Serving eligibility** | Indexed documents can become candidates when a later query retrieves them. |

## Google's Search Index

Google engineer Hyung-Jin Kim described the core organic search index as an **inverted index** built from crawled document content such as titles and bodies. He also described separate specialized indexes for other corpora and separate stores for signals that are looked up or computed at query time.

The searchable index is one part of Google's serving data. Google can combine indexed content with separate document data and query-dependent information when a search occurs.

The Content Warehouse documentation reinforces this broader document-processing layer. `CompositeDoc` collects document information including duplicate relationships, localized variations, anchors, robots information, quality signals, and indexing metadata around the searchable representation.

## Canonicalization and Duplicate Clusters

Google can encounter multiple URLs representing the same or substantially similar content. Its indexing systems group duplicates and select a representative document.

Google's public documentation describes this as **clustering** followed by **canonical selection**. Content Warehouse structures expose forwarding and extra duplicates, alternate names, and localized variations around document clusters.

> [!IMPORTANT]
> Canonicalization is a Google indexing decision. Publisher signals such as redirects, `rel="canonical"`, sitemaps, and internal links inform that decision while Google retains final canonical selection.

Publisher-side canonical signals, indexability controls, and duplicate-control implementation belong to **[Technical SEO](../../technical-seo/)**.

## Indexing Is Selective

A successful crawl does not guarantee durable inclusion in Google's index. Plaintiff expert Douglas Oard testified that Google uses user-side behavior to train systems that help decide whether to keep future pages in the index.

Google's public documentation describes indexing as selective. Crawling supplies documents, indexing determines what representation Google retains, and retrieval later determines whether that representation becomes a candidate for a query.

No universal indexing score or acceptance threshold is disclosed.

## Indexing and Query-Time Signals

Kim's 2025 interview distinguishes relatively static document information from query-dependent signals. Query-based signals are often computed or looked up when the query arrives, separate from the textual index.

That separation explains why an indexed page has no fixed ranking position. Ranking is produced from a relationship between the interpreted query, retrieved documents, stored document information, and query-time signals.

At query time, indexed document data converges with the interpreted query in **[Google Retrieval](../retrieval/)**. See **[How Google Search Works](../)** for the complete pipeline.

## What Indexing Means for SEO

A document enters Google's searchable corpus only when post-fetch processing produces a representation Google retains and duplicate/canonical relationships resolve coherently.

Index status is a prerequisite for web ranking. Whether an indexed document becomes a candidate for a query is a **[Retrieval](../retrieval/)** decision, and its competitive order is decided by **[Ranking](../ranking/)**.

## Evidence

> [!NOTE]
> Court evidence is used for Google's internal index structure and query-time signal separation, plus plaintiff expert testimony about user-side data in indexing decisions. Content Warehouse structures establish document and duplicate relationships. Google's public documentation is used for directly documented indexing behavior.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ Closing Deck — Scale and Quality](https://www.justice.gov/d9/2024-05/421633.pdf)
- [Google Search Central — In-depth guide to how Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Google Search Central — Canonicalization](https://developers.google.com/search/docs/crawling-indexing/canonicalization)
- [Content Warehouse — CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html)

</details>
