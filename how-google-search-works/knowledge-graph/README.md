# Google Knowledge Graph

Google's Knowledge Graph represents real-world entities, facts, attributes, and relationships used by Search. Google describes it as a graph of things and their relationships.

Knowledge Graph information can feed traditional search and visible Search features such as knowledge panels. Court evidence supports the traditional-search handoff; Google's public product explanations document entity disambiguation, factual summaries, related entities, and knowledge panels.

## Entity and Relationship Model

```mermaid
flowchart LR
    W[Web, databases & other sources] --> K[Knowledge Graph]
    Q[Query] --> S[Search processing]
    K --> S
    K --> F[Knowledge panels & summaries]
    S --> R[Traditional search results]
```

| Concept | Meaning |
| --- | --- |
| **Entity** | A person, place, thing, or other distinct subject represented in the graph. |
| **Attribute / fact** | Information associated with an entity. |
| **Relationship** | A connection between entities, such as one person being related to another. |
| **Disambiguation** | Distinguishing which entity or meaning a query refers to when language is ambiguous. |

Google's original Knowledge Graph explanation describes a model of real-world entities and their relationships. Later Google product material describes the graph as mapping attributes and relationships from web information, structured databases, licensed data, and other sources.

## Knowledge Graph in Traditional Search

In a 2025 interview, Google engineer Hyung-Jin Kim described a relational query involving a famous person's relation. He said the Knowledge Graph can supply relationship and person information to traditional search to improve the results.

This establishes a direct handoff of entity and relationship information to traditional search. It does not establish a universal ranking signal or disclose retrieval or ranking routing, weights, or implementation.

## Knowledge Graph and Query Understanding

Google's Knowledge Graph launch explanation describes ambiguous queries where Search distinguishes entities sharing a name and uses graph information to better understand the query and summarize relevant facts.

The disclosed evidence does not reveal the exact routing, timing, or weighting of Knowledge Graph information relative to **[Query Understanding](../query-understanding/)**, retrieval, or ranking.

## Knowledge Graph and Search Features

Google publicly describes knowledge panels as a visible use of Knowledge Graph information. Its product explanations also describe summaries, key facts, related entities, and exploratory connections derived from the graph.

**[Whole-page ranking](../whole-page-ranking/)** later composes web results with other Search features; the Knowledge Graph supplies entity and relationship information used across Search.

## Knowledge Graph vs. the Search Index

Google engineer Hyung-Jin Kim described the core organic search index as crawled titles and bodies stored in an inverted index, with some signals stored separately or looked up at query time. Google's public Knowledge Graph explanations describe a different representation centered on entities, facts, attributes, and relationships.

| System | Evidence-supported representation |
| --- | --- |
| **Organic search index** | Crawled document content in an inverted index, with other data/signals handled separately or stored for convenience. |
| **Knowledge Graph** | Entities, facts, attributes, and relationships assembled from multiple information sources. |

## What Knowledge Graph Means for SEO

Google publicly says Knowledge Graph information is assembled from web information, structured databases, licensed data, and other sources. These sources do not establish that any specific publisher tactic causes Knowledge Graph inclusion, a knowledge panel, or higher rankings.

Publisher-side structured-data implementation is covered in **[Technical SEO](../../technical-seo/)**. Content and entity expression are covered in the relevant content or specialization pages.

## Evidence

> [!NOTE]
> PXR0356 supports internal use of Knowledge Graph information in traditional search. Google's public product explanations support observable entity, fact, relationship, disambiguation, summary, and knowledge-panel behavior; they do not establish undisclosed ranking mechanisms.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [Google — Introducing the Knowledge Graph: things, not strings](https://blog.google/products-and-platforms/products/search/introducing-knowledge-graph-things-not/)
- [Google — A reintroduction to our Knowledge Graph and knowledge panels](https://blog.google/products-and-platforms/products/search/about-knowledge-graph-and-knowledge-panels/)
- [Google — How we keep Search relevant and useful](https://blog.google/products-and-platforms/products/search/how-we-keep-google-search-relevant-and-useful/)

</details>
