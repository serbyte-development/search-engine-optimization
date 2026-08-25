# Google Query Understanding

Query understanding is how Google converts a user's search into a representation its retrieval and ranking systems can use. Disclosed evidence shows query expansion, rewriting, decomposition, and name or spelling interpretation beyond the literal query string.

A page competes against Google's interpretation of the query. Exact word overlap is only one source of relevance.

## Query Processing

```mermaid
flowchart LR
    Q[Raw query] --> E[Expansion & rewriting]
    E --> D[Decomposition]
    D --> M[Interpreted query]
    M --> R[Retrieval]
```

In a 2025 DOJ interview, Google engineer Pandu Nayak demonstrated an internal debugger showing **query expansion and decomposition** alongside blue-link scoring output. His example showed `umass` rewritten as `University of Massachusetts` and interpreted names and spelling variants.

| Process | Purpose |
| --- | --- |
| **Expansion / rewriting** | Add or substitute related representations that better express the query. |
| **Decomposition** | Break a query into components Google can evaluate separately or together. |
| **Spelling / name interpretation** | Resolve variants illustrated in Google's internal query debugger. |

The disclosed debugger demonstrates these capabilities; exact routing by query remains undisclosed.

## Learned Systems and the Boundary

Court material describes learned systems including RankBrain, DeepRank, and RankEmbed without placing their complete mechanisms inside Query Understanding. For this ontology, **RankBrain and DeepRank are nested under Ranking**, where the disclosed evidence discusses learned ranking signals and systems. **RankEmbed is nested under Retrieval** because trial evidence explicitly gives RankEmbedBERT a candidate-retrieval role, while other disclosed evidence also gives RankEmbed a ranking role.

Query Understanding owns only their query-side context: transformations or representations of the search supplied to downstream matching and scoring.

## Handoff to Retrieval

Google's debugger shows query expansion and decomposition in the same interface used to inspect scored blue-link results. These transformed representations feed downstream search processing, although the evidence does not reveal the exact ordering of every interpretation step relative to candidate generation or scoring.

## What Query Understanding Means for SEO

Google can expand or reformulate the literal query as part of search processing. That makes literal keyword overlap an incomplete model of query-document matching.

**[Keyword Research](../../keyword-research/)** covers target selection. **[On-Page SEO](../../on-page-seo/)** and **[SEO Content](../../seo-content/)** shape the document that Google's downstream systems evaluate.

## Evidence

> [!NOTE]
> Court evidence directly supports query expansion and decomposition. Learned-system references are included here to define stage boundaries rather than to assign their full mechanisms to Query Understanding.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)

</details>
