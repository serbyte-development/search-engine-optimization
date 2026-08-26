# SEO Fundamentals

SEO is the practice of increasing valuable visibility in organic search by improving how well searchable resources participate in search systems, match search demand, and compete for presentation to users.

This guide models SEO as a system connecting **search demand, searchable resources, relevance, quality and authority, relationships, competition, search presentation, and measured outcomes**.

## The SEO System

```mermaid
flowchart LR
    D[Search demand] --> M[Query-resource matching]
    P[Searchable resources] --> E[Participation & eligibility]
    E --> M
    M --> C[Competitive selection]
    C --> S[Search presentation]
    S --> O[Observed outcomes]

    R[Relevance] --> C
    Q[Quality, authority & context] --> C
    L[Links & relationships] --> M
    L --> C
```

This model separates problems that are often collapsed together. A resource can fail because it is not eligible to participate, because it is poorly matched to the search, because stronger alternatives exist, or because the final search environment gives visibility to a different result type.

Google's implementation of these stages is covered in **[How Google Search Works](../how-google-search-works/)**. The fundamentals here are the concepts used to reason across SEO disciplines.

## Core Units

| Unit | Meaning |
| --- | --- |
| **Search demand** | The set of needs, questions, tasks, and entities people express through searches. |
| **Query** | The specific input interpreted by a search system. |
| **Resource** | A page, product, business, entity, image, video, feed item, or other searchable object. |
| **Site or entity context** | Information associated with the broader source, organization, business, person, product, or topic around a resource. |
| **Relationship** | A connection among resources or entities, including links, anchors, hierarchy, references, and other associations. |
| **Search surface** | The environment in which a result can appear, such as web results, local results, product results, or AI-mediated search. |
| **Outcome** | Observable visibility, interaction, traffic, conversion, or other business result. |

These units matter at different scopes. A query can match one resource while quality and authority evidence can exist at page and site level. A product or local business can compete in a different search surface from a traditional web document.

## Participation Comes Before Competition

A resource cannot win a ranking contest it never enters.

For traditional web search, Google must first process a resource into a searchable representation and retrieve it as a candidate for a query before ranking can determine its relative position. Court-released Google evidence describes retrieval as preliminary candidate selection from the index before ranking.

This creates a fundamental distinction:

- **participation problems** prevent or limit a resource from entering the relevant search process;
- **competitive problems** occur after the resource is eligible and must outperform alternatives.

Publisher-side crawlability, indexability, rendering, canonicalization, and related participation controls are covered in **[Technical SEO](../technical-seo/)**.

## Relevance Is a Relationship

Relevance describes the relationship between an interpreted search and a candidate resource.

The same resource can be highly relevant to one query and weakly relevant to another. Literal keyword overlap is only part of that relationship. Court evidence shows Google expanding and decomposing queries, interpreting ambiguous names and spellings, and using learned query-document representations.

This is why SEO must reason about **queries, topics, intent, entities, and resource purpose** rather than treating keyword repetition as the objective.

Demand discovery and targeting are covered in **[Keyword Research](../keyword-research/)**. Resource-level implementation is covered in **[On-Page SEO](../on-page-seo/)** and **[SEO Content](../seo-content/)**.

## Quality and Authority Are Different From Relevance

A relevant resource can still lose to stronger candidates.

Google's disclosed ranking architecture separates query-dependent topical relevance from broader quality signals, and PageRank remains one input within its quality systems. Internal Google structures also contain site-level quality and authority fields. The evidence does not support reducing this broader system to one universal "domain authority" number.

For this guide, **authority** means link-derived and source-level evidence of strength or endorsement. It is distinct from Google's broader quality systems. Moz DA, Ahrefs DR, Semrush Authority Score, and similar scores are external models, not Google's ranking scores.

External link acquisition is covered in **[Link Building](../link-building/)**. Google's quality, PageRank, and site-level ranking mechanisms are covered in **[How Google Search Works](../how-google-search-works/ranking/)**.

## Links and Relationships Carry Meaning

Links carry several kinds of information.

Google's internal anchor structures retain anchor text, surrounding context, source information, locality, and PageRank-related weighting. Court evidence identifies Body, Anchors, and User Interactions as three major ranking pillars and later describes Anchors, Body, and Clicks as fundamental topicality inputs.

That makes relationships between resources foundational to SEO. Links provide anchor and context information about what a resource is about, while PageRank uses the link graph as quality evidence.

**Information architecture** is the conceptual organization of resources and their relationships: resource purpose, hierarchy, parent-child structure, overlap, consolidation, and distinct resource identity. Technical, content, ecommerce, and international SEO apply those concepts in different implementations.

## Search Competition Is Relative

SEO performance is always relative to the alternatives available for a search.

Google ranks candidates relative to an interpreted query and disclosed systems vary information by context such as locale, device, and result type. A resource therefore does not have one fixed ranking strength independent of the search environment.

A single sitewide authority metric cannot explain search performance. Search visibility emerges from the interaction among the query, the candidate resource, quality and authority evidence, relationships, competing candidates, and the result environment.

## Search Surfaces Change the Competitive System

The searchable object, eligibility conditions, ranking system, and presentation environment can change across search surfaces. Traditional web documents, local entities, products, images, videos, and AI-mediated results do not all compete through one identical system.

Specialized applications are covered in **[Local SEO](../local-seo/)**, **[Ecommerce SEO](../ecommerce-seo/)**, **[International SEO](../international-seo/)**, and **[AI SEO](../ai-seo/)**.

## Measurement and Causality

As an analytical principle, rankings, impressions, clicks, traffic, and conversions are observations. They show what happened without automatically identifying why it happened.

Google's own interaction systems illustrate the problem: user behavior contains useful information, but click data is affected by position bias. A ranking change followed by a traffic change is evidence of an outcome, not proof that the last SEO change caused it.

Observation and evaluation are covered in **[SEO Analytics & Measurement](../seo-analytics/)**. Prioritization, testing, sequencing, and decision-making are covered in **[SEO Strategy](../seo-strategy/)**.

## Three Cross-Disciplinary Concepts

This guide uses three cross-disciplinary concepts to organize deeper Fundamentals coverage:

| Concept | Fundamental question |
| --- | --- |
| **[Relevance](./relevance/)** | How strongly does a searchable resource match an interpreted search need? |
| **[Authority](./authority/)** | What link-derived or source-level evidence supports the strength of a resource or source? |
| **[Information architecture](./information-architecture/)** | How should resources and entities be organized and related so their purpose, hierarchy, and connections are clear? |

These are project-level abstractions derived from the broader evidence base. The discipline pages apply them to research, implementation, content, links, specialized search environments, measurement, and strategy.

## Evidence

This page summarizes durable conclusions from court-released Google evidence and internal technical artifacts. Detailed Google systems and named ranking mechanisms are documented in **[How Google Search Works](../how-google-search-works/)**.

<details>
<summary><strong>Primary evidence</strong></summary>

- [DOJ UPX0004 — Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl)
- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact — retrieval and ranking testimony](https://www.justice.gov/d9/2024-02/420260.pdf)
- [Google Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Google Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)

</details>
