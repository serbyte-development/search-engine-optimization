# Keyword Research

Keyword research is the process of turning observable search behavior into evidence for choosing search opportunities.

It answers five practical questions:

1. **What do people search for?**
2. **How much demand exists, where, and when?**
3. **What need or task does the search represent?**
4. **Which queries appear to describe the same or closely related opportunity?**
5. **Which opportunities are worth pursuing?**

The output is a **search opportunity** supported by evidence about demand, intent, query relationships, competition, and business fit. The later decision to create, reuse, split, merge, or consolidate a page belongs to **[Information Architecture](../seo-fundamentals/information-architecture/)**.

## Keywords and Queries

A **query** is the search input a user submits. A **keyword** is a practitioner-side research label used to represent a search opportunity.

That distinction matters because one keyword can summarize many query variants. Google Keyword Planner aggregates close variants into historical search metrics, while Google's Search systems can expand, rewrite, and decompose the submitted query before retrieval and ranking. Keyword research therefore studies patterns of demand and need across queries as well as individual strings.

## The Keyword Research Workflow

```mermaid
flowchart LR
    D[Keyword discovery] --> V[Search demand]
    V --> I[Search intent]
    I --> C[Keyword clustering]
    C --> S[Keyword selection]
    S --> O[Selected search opportunity]
    O --> A[Resource decision]
```

Each stage reduces a different kind of uncertainty.

| Stage | Core question |
| --- | --- |
| **Keyword discovery** | What searches, language, modifiers, questions, and related needs exist? |
| **Search demand** | How frequently, where, and when does the demand occur? |
| **Search intent** | What is the searcher likely trying to find, learn, reach, compare, or accomplish? |
| **Keyword clustering** | Which queries are evidence of the same or closely related search need? |
| **Keyword selection** | Which search opportunities have enough relevance, demand, feasibility, and business value to pursue? |

Keyword research ends at the selected opportunity. Resource architecture, content execution, page-level optimization, program prioritization, and performance measurement belong to their respective SEO disciplines.

## Search Data Sources Measure Different Things

Keyword research is strongest when multiple evidence sources are combined because each source measures a different part of search behavior.

| Source | What it measures or reveals | Important limitation |
| --- | --- | --- |
| **Google Keyword Planner** | Historical average searches for a keyword and close variants under selected location, time, and network settings | Built for advertising. Its Competition metric measures advertiser competition; organic ranking feasibility requires separate analysis. |
| **Google Trends** | Relative search interest over time and geography from a sampled, normalized dataset | Values are relative and scaled from 0 to 100. Absolute query counts require another source. |
| **Google Search Console** | Queries that produced impressions or clicks for a property | Reflects existing visibility. Anonymized queries and some lower-priority rows are omitted. |
| **Autocomplete and related searches** | Query formulations, refinements, and adjacent searches | Useful for discovery; suggestion order has no published equivalence to a search-volume ranking. |
| **Search results** | Which result types and competitors Google currently surfaces for a query | A snapshot of Search response. Total demand requires separate measurement. |
| **Customer, sales, support, and community language** | Problems, vocabulary, objections, and needs expressed by the audience | Strong relevance evidence. Market volume requires separate measurement. |
| **Third-party SEO tools** | Modeled volume, difficulty, traffic potential, clustering, and competitive datasets | Metrics depend on proprietary datasets and methodologies. |

Google Keyword Planner, Google Trends, and Search Console therefore answer different questions. A monthly volume estimate cannot substitute for temporal demand. Search Console reveals the portion of demand that intersects observed site visibility. Trends does not provide the absolute number of searches represented by a value of 70.

## [Keyword Discovery](./keyword-discovery/)

Keyword discovery expands the set of search opportunities under consideration.

Useful inputs include seed terms, Search Console queries, Autocomplete, Google Trends related searches, competitor rankings, questions, modifiers, branded searches, customer language, community discussions, sales calls, and support data.

Discovery should maximize useful coverage while preserving source context. A query found in a competitor tool, customer interview, Search Console export, or Autocomplete suggestion carries different evidence about demand and relevance.

Google's public explanation of Autocomplete says predictions begin from real searches and are also shaped by factors including language, location, freshness, and policy systems. Google patents independently document query-suggestion mechanisms using query-log frequency, co-occurrence, search history, selected results, location, and local query popularity. Patent evidence establishes documented mechanisms; current production equivalence requires separate evidence.

## [Search Demand](./search-demand/)

Search demand is broader than a single monthly-volume number.

Court-released testimony from Google witnesses describes **tail queries** as individually rare searches that collectively form a significant part of the query stream. Head and tail are relative positions in a query-frequency distribution.

Useful demand analysis includes:

- absolute or estimated query frequency
- long-tail distribution
- seasonality
- emerging or declining demand
- geographic variation
- language variation
- device context
- event-driven freshness
- demand spread across close variants and related formulations

Google Trends is useful for relative temporal and geographic shape. Keyword Planner provides historical search estimates. Search Console provides first-party evidence about the portion of demand that already intersects the site's Search presence.

Content Warehouse independently documents internal query-level count and interaction structures. `ResearchScienceSearchNavboostQueryInfo` includes query counts, estimated impressions, long-click counts, and query-document interaction data. Those fields establish that query frequency and behavior exist as distinct internal information. Publisher access to these counts is unavailable, and equivalence with Keyword Planner metrics is unsupported.

## [Search Intent](./search-intent/) Is Contextual

Search intent is the inferred need or task behind a query.

Intent labels such as informational, navigational, transactional, commercial, and local are useful analytical categories. The evidence used here establishes no corresponding universal Google ranking buckets.

The same literal query can represent different needs. Court-released testimony from Google engineer Pandu Nayak used `Bank of America` as an example: mobile context can imply stronger local or ATM intent, while desktop context can imply stronger online-banking or research intent.

Google research and patents document intent models that use combinations of:

- query reformulations
- sessions
- clicked results
- language
- location
- time
- previous search behavior

Search intent should therefore be inferred from several kinds of evidence, including query language, context, result composition, and observed behavior.

SERP composition is useful evidence because it shows how Google is currently resolving the query. A result set dominated by products, local businesses, videos, comparison pages, or reference material can reveal important characteristics of the interpreted need. It remains observational evidence, and SERPs can change by location, device, time, and Search-system updates.

## [Keyword Clustering](./keyword-clustering/): Queries Are Related Through More Than Words

Literal keyword overlap is an incomplete model of query relationships.

Google's disclosed Search systems expand, rewrite, and decompose queries before downstream retrieval and ranking. Google research on query refinements also shows that related searches can be grouped using both session relationships and clicked-document overlap.

This matters for keyword research because two queries can:

- use different words while expressing the same need
- share vocabulary while expressing different needs
- represent a refinement from broad to specific intent
- produce substantially overlapping result sets
- belong to different opportunities despite surface similarity

Keyword clustering is the analytical process of grouping searches into useful opportunity sets. Good clustering can use lexical similarity, semantic similarity, intent, SERP overlap, reformulation patterns, and manual judgment.

A cluster is a research object representing searches that may belong together. **[Information Architecture](../seo-fundamentals/information-architecture/)** decides whether those needs deserve one resource, multiple resources, an existing resource, or no new resource.

Common clustering methods include semantic similarity, SERP overlap, query refinements, embeddings, rules, and manual review. Google research on query-refinement clustering and independent information-retrieval research both support the use of behavioral relationships such as reformulations and shared clicked documents alongside language similarity.

The evidence supports no universal SERP-overlap threshold for deciding that two keywords belong on one page. The appropriate clustering method depends on the query set, available evidence, and the cost of grouping unlike needs together.

## [Keyword Selection](./keyword-selection/)

Selection chooses which search opportunities are strong enough to hand off for implementation.

Useful dimensions include:

| Dimension | Question |
| --- | --- |
| **Relevance** | Does this search opportunity matter to the audience, business, product, service, or information objective? |
| **Demand** | Is there enough current or emerging search demand to justify attention? |
| **Intent fit** | Can the site plausibly satisfy the need represented by the search? |
| **SERP opportunity** | What result types, features, and competitors currently occupy the search environment? |
| **Ranking feasibility** | How strong are the competing resources and sources relative to the site? |
| **Traffic or click opportunity** | How much organic visibility could the search environment realistically produce? |
| **Business value** | What is the likely value if the site earns visibility for this opportunity? |
| **Confidence** | How reliable are the underlying measurements and inferences? |

Third-party keyword-difficulty scores can help with triage. They are proprietary models, and Ahrefs, Semrush, and other platforms use different inputs and formulas. The evidence used here establishes no Google-defined publisher-facing keyword opportunity or organic difficulty score.

## Common Keyword Research Errors

- Treating one tool's search volume as an exact count of literal searches.
- Treating Google Ads Competition or CPC as organic ranking difficulty.
- Assuming Search Console shows the complete market because it contains first-party query data.
- Assigning intent from a modifier without checking context or the search results.
- Creating one page for every keyword variation.
- Assuming every keyword cluster should map to one URL.
- Treating third-party difficulty metrics as Google scores.
- Choosing targets from demand alone without business relevance or feasibility.
- Using competitor rankings as proof that the same opportunity belongs in another site's strategy.

## Boundaries With Other SEO Disciplines

| Area | Primary responsibility |
| --- | --- |
| **Keyword Research** | Discover, characterize, group, evaluate, and select search opportunities. |
| **[SEO Relevance](../seo-fundamentals/relevance/)** | Explain how well a resource corresponds to an interpreted search need. |
| **[Information Architecture](../seo-fundamentals/information-architecture/)** | Decide what resources should exist, how they relate, and when overlapping resources should be split or consolidated. |
| **[On-Page SEO](../on-page-seo/)** | Express the selected target through page-level titles, headings, body content, links, semantics, and presentation. |
| **[SEO Content](../seo-content/)** | Plan, create, maintain, and improve the content used to satisfy selected opportunities. |
| **[SEO Strategy](../seo-strategy/)** | Choose a practical ranking strategy, prioritize opportunities, and strengthen the website's competitive position. |
| **[SEO Analytics & Measurement](../seo-analytics/)** | Measure rankings, impressions, clicks, traffic, conversions, attribution, and longitudinal performance. |
| **[Google Query Understanding](../how-google-search-works/query-understanding/)** | Google's internal query expansion, rewriting, decomposition, and query representations. |

## Evidence

> [!NOTE]
> Keyword research combines direct measurements, modeled estimates, behavioral evidence, and practitioner judgment. Google evidence supports the importance of query frequency, context, reformulation, interactions, and intent. The evidence used here establishes no Google-defined publisher-side formula for selecting SEO keyword opportunities.

<details>
<summary><strong>Primary and supporting sources</strong></summary>

### Court and internal Google evidence

- [DOJ PXR0357: 2025 interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ UPXD104: Pandu Nayak deposition testimony](https://www.justice.gov/d9/2023-10/417254.pdf)
- [DOJ Plaintiffs' Proposed Findings of Fact](https://www.justice.gov/atr/media/1340251/dl)
- [Google Content Warehouse: ResearchScienceSearchNavboostQueryInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ResearchScienceSearchNavboostQueryInfo.html)

### Google search-data documentation

- [Google Ads: About Keyword Planner forecasts and historical metrics](https://support.google.com/google-ads/answer/3022575)
- [Google Trends: FAQ about Google Trends data](https://support.google.com/trends/answer/4365533)
- [Google Trends: Find related searches](https://support.google.com/trends/answer/4355000)
- [Google Search Console: Performance report query dimensions and data groupings](https://support.google.com/webmasters/answer/17011259)
- [Google Search: How Autocomplete predictions work](https://blog.google/products-and-platforms/products/search/how-google-autocomplete-predictions-work/)

### Search research and Google patents

- [Clustering Query Refinements by User Intent](https://research.google/pubs/clustering-query-refinements-by-user-intent/)
- [A Taxonomy of Web Search](https://research.google/pubs/a-taxonomy-of-web-search/)
- [Adapting to the Shifting Intent of Search Queries](https://research.google/pubs/adapting-to-the-shifting-intent-of-search-queries/)
- [US8706750B2: Predictive query completion and predictive search results](https://patents.google.com/patent/US8706750B2/en)
- [US8868548B2: Determining user intent from query patterns](https://patents.google.com/patent/US8868548B2/en)
- [US9582766B2: Clustering query refinements by inferred user intent](https://patents.google.com/patent/US9582766B2/en)

### Independent search research

- [Microsoft Research: Inferring Query Intent from Reformulations and Clicks](https://www.microsoft.com/en-us/research/publication/inferring-query-intent-from-reformulations-and-clicks/)
- [Microsoft Research: Learning web search intent representations from massive web search logs](https://www.microsoft.com/en-us/research/blog/learning-web-search-intent-representations-from-massive-web-search-logs/)

### Practitioner methodology

- [Ahrefs: Keyword Research](https://ahrefs.com/seo/keyword-research)
- [Ahrefs: Keyword Strategy](https://ahrefs.com/blog/keyword-strategy/)
- [Semrush: Keyword Research](https://www.semrush.com/blog/keyword-research/)

</details>
