# SEO: Search Engine Optimization

SEO (search engine optimization) is the practice of increasing organic search visibility by improving how search engines understand, evaluate, and rank pages.

This guide treats SEO as a system of **relevance, authority, and user response**, not a checklist of isolated ranking factors.

## How Google Ranking Works

Court-released Google material gives us a useful high-level model.

A Google presentation admitted as a DOJ trial exhibit describes three pillars of ranking:

| Signal family | What it represents |
| --- | --- |
| **Body** | What the document says about itself |
| **Anchors** | What links and anchor text say about the document |
| **User interactions** | How searchers respond to results |

Later DOJ-released interviews describe **Anchors, Body, and Clicks (ABC)** as fundamental inputs to topicality. Other evidence describes PageRank contributing to quality signals, Navboost using query-document interactions, and many additional signals and re-ranking systems operating together.

```mermaid
flowchart LR
    Q[Query] --> U[Query understanding]
    U --> R[Candidate documents]
    R --> T[Topicality / relevance]
    T --> QL[Quality]
    QL --> UI[Interaction signals]
    UI --> S[Combined scoring]
    S --> RR[Re-ranking]
    RR --> SERP[Search results]
```

> [!IMPORTANT]
> The Content Warehouse leak exposes internal fields, systems, and data structures. A field's existence does **not** prove that it is an active ranking signal, reveal its weight, or establish causality.

See [How Search Works](./how-search-works/) for the evidence and mechanisms behind this model.

## SEO Knowledge Graph

This repository organizes SEO as connected topic hubs. The current structure is provisional and changes as research exposes better boundaries between concepts.

| Topic | Scope |
| --- | --- |
| [**How Search Works**](./how-search-works/) | Crawling, indexing, retrieval, relevance, ranking, quality, interactions, and re-ranking |
| [**SEO Fundamentals**](./seo-fundamentals/) | Core concepts needed to reason about SEO |
| [**Keyword Research**](./keyword-research/) | Intent, demand, difficulty, clustering, mapping, competitors, and cannibalization |
| [**Technical SEO**](./technical-seo/) | Crawlability, indexability, rendering, architecture, structured data, and performance |
| [**On-Page SEO**](./on-page-seo/) | Titles, headings, URLs, internal links, images, semantics, and page relevance |
| [**Link Building**](./link-building/) | Backlinks, anchors, link quality, outreach, digital PR, and link acquisition |
| [**SEO Content**](./seo-content/) | Content strategy, topical coverage, optimization, audits, refreshes, and pruning |
| [**Local SEO**](./local-seo/) | Business profiles, Maps, citations, reviews, local links, and location pages |
| [**SEO Strategy**](./seo-strategy/) | Audits, prioritization, forecasting, testing, migrations, and specialized strategies |
| [**SEO Tools**](./seo-tools/) | Search Console, analytics, crawlers, APIs, automation, rank tracking, and research tools |
| [**Ecommerce SEO**](./ecommerce-seo/) | Categories, products, feeds, schema, marketplaces, and ecommerce architecture |
| [**AI SEO**](./ai-seo/) | AI Overviews, AI Mode, GEO/AEO, LLM visibility, entities, citations, and AI crawlers |

## Mental Model

A page does not rank in isolation.

Its content affects what queries it can be relevant for. Internal and external links create relationships and distribute authority. Site structure supplies context. Search behavior can feed interaction systems. Ranking and re-ranking systems combine many signals into the final result.

```mermaid
flowchart TD
    C[Useful documents] --> S[Site structure]
    S --> I[Internal relationships]
    E[External links] --> A[Authority signals]
    I --> P[Page context]
    A --> P
    P --> V[Search visibility]
    U[User response] --> V
```

The practical implication is that strong SEO usually looks less like optimizing isolated pages and more like building a **connected graph of useful documents around a subject**.

This repository uses the same model: folders act as topic hubs, nested documents cover narrower entities, GitHub supplies structural navigation, and README links add contextual relationships when useful.

## Research Standard

| Priority | Evidence |
| --- | --- |
| 1 | **Google DOJ trial material**: internal exhibits, engineer interviews, testimony, and court-released documents |
| 2 | **Google Content Warehouse**: internal systems, fields, and data structures exposed in the 2024 leak |
| 3 | **Practitioner evidence**: relevant analysis and experiments from `0_2_Hero` and `Weblinkr` on Reddit |
| 4 | **Synthesis**: practical conclusions drawn from the evidence, with uncertainty kept explicit |

Google's public SEO documentation is not used as the primary authority for claims about how Google ranks pages.

<details>
<summary><strong>Primary sources</strong></summary>

- [DOJ Trial Exhibit UPX0004 - The 3 Pillars of Ranking](https://www.justice.gov/d9/2023-11/417508.pdf)
- [DOJ Trial Exhibit PXR0356 - Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ Trial Exhibit PXR0357 - Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse - CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [Google Content Warehouse - Anchors](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.Anchors.html)
- [r/SEO discussion with 0_2_Hero and WebLinkr on PageRank, topical authority, and internal linking](https://www.reddit.com/r/SEO/comments/1s2s2ce/homepage_vs_service_page_keyword_targeting_best/)
- [r/SEO discussion with 0_2_Hero and WebLinkr on AI search](https://www.reddit.com/r/SEO/comments/1nz2wp3/i_keep_hearing_that_geo_seo_but_i_dont_buy_it/)

</details>
