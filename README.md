# SEO: Search Engine Optimization

SEO (search engine optimization) is the practice of improving how documents are **discovered, understood, selected, and surfaced** in search systems, including traditional organic results and AI-mediated search experiences.

A useful way to reason about SEO is as a system connecting **search demand, document relevance, technical accessibility, authority, and search response**. Strong SEO is rarely one isolated optimization. It is the result of building useful documents, making their purpose clear, connecting them into a meaningful information architecture, earning external validation, and measuring how search systems respond.

> [!IMPORTANT]
> SEO is not a checklist of universal ranking factors. Search engines interpret queries, retrieve candidate documents, combine many signals, and re-rank results. The practical job of SEO is to improve the document and its surrounding context where evidence suggests it matters.

## Start Here

- **[How Google Search Works](./how-google-search-works/)** — understand crawling, indexing, retrieval, relevance, quality, interactions, scoring, and re-ranking.
- **[SEO Fundamentals](./seo-fundamentals/)** — build the core mental model for relevance, authority, links, technical enablement, and search response.
- **[SEO Strategy](./seo-strategy/)** — connect research, execution, measurement, prioritization, and iteration into an operating system.

## The SEO System

```mermaid
flowchart LR
    D[Search demand] --> K[Keyword research]
    K --> C[Useful content]
    C --> O[On-page relevance]
    T[Technical SEO] --> A[Accessible & interpretable documents]
    O --> R[Query-document relevance]
    A --> R
    L[Links & external signals] --> Q[Authority & quality context]
    R --> V[Search visibility]
    Q --> V
    V --> M[Analytics & measurement]
    M --> S[SEO strategy]
    S --> K
    S --> T
    S --> C
    S --> L
```

This is a practical model, not Google's ranking formula. It separates the major jobs of SEO while showing why they cannot be optimized independently.

## What the Evidence Shows About Ranking

Court-released Google material provides a useful high-level model of search ranking.

Google has described **Body, Anchors, and User Interactions** as three major ranking pillars. Later engineer interviews describe **Anchors, Body, and Clicks (ABC)** as fundamental inputs to topicality, alongside a separate quality layer, PageRank, query interpretation, interaction systems such as Navboost, learned signals, final scoring, and re-ranking systems.

```mermaid
flowchart LR
    Q[Query] --> U[Query understanding]
    U --> R[Candidate retrieval]
    R --> T[Topicality / relevance]
    T --> QL[Quality signals]
    QL --> I[Interaction signals]
    I --> S[Combined scoring]
    S --> RR[Re-ranking]
    RR --> SERP[Search results]
```

The exact formulas, weights, thresholds, and production status of individual signals are not public. See **[How Google Search Works](./how-google-search-works/)** for the underlying evidence and a deeper explanation of the ranking pipeline.

## SEO Knowledge Map

SEO spans foundational concepts, core optimization disciplines, measurement and strategy, and specialized search environments.

| Area | What it covers |
| --- | --- |
| **[How Google Search Works](./how-google-search-works/)** | Crawling, indexing, retrieval, query understanding, relevance, ranking, quality, interactions, and re-ranking |
| **[SEO Fundamentals](./seo-fundamentals/)** | The core concepts and mental models needed to reason about SEO |
| **[Keyword Research](./keyword-research/)** | Search demand, intent, query discovery, prioritization, mapping, and opportunity analysis |
| **[Technical SEO](./technical-seo/)** | Crawlability, indexability, rendering, canonicalization, architecture, structured data, and performance |
| **[On-Page SEO](./on-page-seo/)** | Page-level relevance, titles, headings, URLs, internal links, images, semantics, and presentation |
| **[SEO Content](./seo-content/)** | Content strategy, creation, optimization, topical coverage, maintenance, and lifecycle decisions |
| **[Link Building](./link-building/)** | Backlinks, anchor context, link quality, authority transfer, acquisition, outreach, and digital PR |
| **[SEO Strategy](./seo-strategy/)** | Audits, prioritization, planning, testing, forecasting, migrations, and resource allocation |
| **[SEO Analytics & Measurement](./seo-analytics/)** | Search performance, attribution, KPIs, reporting, rank tracking, visibility, and measurement systems |
| **[Local SEO](./local-seo/)** | Local intent, business profiles, Maps, reviews, citations, local links, and location-specific visibility |
| **[Ecommerce SEO](./ecommerce-seo/)** | Categories, products, feeds, merchant systems, marketplaces, ecommerce architecture, and product discovery |
| **[International SEO](./international-seo/)** | Multilingual and multiregional search, localization, geographic targeting, and international architecture |
| **[AI SEO](./ai-seo/)** | AI Overviews, AI Mode, GEO, AEO, LLM visibility, citations, entities, AI crawlers, and generative discovery |

## How the Disciplines Work Together

A useful SEO workflow is constraint-driven rather than checklist-driven:

1. **Understand the search system.** Know what must happen for a document to be crawled, indexed, retrieved, evaluated, and surfaced.
2. **Find the opportunity.** Use keyword and market research to identify demand, intent, competitors, and useful document opportunities.
3. **Choose the right document.** Decide whether an existing page, a new page, or no page at all should target the opportunity.
4. **Establish relevance.** Create useful content and make the document's subject, purpose, and relationships clear.
5. **Remove technical constraints.** Ensure search systems can reliably access, interpret, canonicalize, and serve the document.
6. **Build authority and context.** Use internal architecture, external links, mentions, and other relationships deliberately.
7. **Measure search response.** Observe queries, visibility, traffic, rankings, conversions, citations, and other evidence of traction.
8. **Improve the limiting factor.** Change the part of the system that is actually constraining performance.

Specializations such as **[Local SEO](./local-seo/)**, **[Ecommerce SEO](./ecommerce-seo/)**, **[International SEO](./international-seo/)**, and **[AI SEO](./ai-seo/)** apply these fundamentals in search environments with additional entities, interfaces, technical requirements, or discovery systems.

## Evidence Standard

> [!NOTE]
> Claims about how ranking systems work are separated from practitioner observations and project synthesis. The existence of an internal field or system does **not** by itself prove that it is currently active, important, weighted, or causal.

This guide prioritizes:

1. **Court-released Google evidence** for directly described systems and mechanisms.
2. **Google Content Warehouse material** for internal entities, fields, modules, and relationships.
3. **Practitioner evidence** for experiments, observations, tactics, and competing interpretations.
4. **Synthesis** where the evidence supports a useful model but does not disclose exact implementation details.

<details>
<summary><strong>Primary evidence used in the foundational pages</strong></summary>

- [DOJ Trial Exhibit UPX0004 — The 3 Pillars of Ranking](https://www.justice.gov/d9/2023-11/417508.pdf)
- [DOJ Trial Exhibit PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ Trial Exhibit PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Google Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)

</details>
