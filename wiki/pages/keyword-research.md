---
summary: "Research synthesis for Keyword Research: durable child topics, evidence sources, metric limits, and boundaries with neighboring SEO disciplines."
paths:
  - keyword-research/
---

# Keyword Research

Verified 2026-09-04.

## Scope

Keyword Research owns the search-opportunity model: discovering how people search, estimating demand, inferring the need behind searches, grouping related queries, evaluating opportunities, and selecting search targets for downstream SEO work.

The working flow is:

`discover queries → measure demand → infer intent → group related queries → evaluate and select search opportunities`

The output is a search opportunity or query set with supporting evidence. Information Architecture decides whether that opportunity should map to an existing resource, a new resource, multiple distinct resources, or no resource. SEO Strategy decides whether and when the resulting initiative receives resources.

## Current Level 2 Ontology

Five concepts justify durable standalone coverage:

1. `keyword-discovery/`
2. `search-demand/`
3. `search-intent/`
4. `keyword-clustering/`
5. `keyword-selection/`

No public child directories should be created until each landing page is substantive.

## Keyword Discovery

Keyword Discovery owns methods for finding candidate searches and language used by an audience.

Substantive coverage includes:

- seed terms and expansion
- Search Console query mining
- Google Autocomplete and related searches
- Google Trends related and rising searches
- competitor keyword discovery and keyword-gap methods
- modifiers, questions, long-tail queries, branded and non-branded queries
- customer, sales, support, community, and other first-party language as discovery inputs
- limitations of every discovery source

Google states that Autocomplete predictions are based on real searches but also depend on language, location, freshness, and filtering. Autocomplete therefore provides discovery evidence without serving as a direct popularity ranking. Google Trends related searches provide another distinct signal: terms frequently searched with the entered term in the same session and terms whose demand is rising.

Google patents add mechanism-level support for treating query suggestions as behavioral evidence rather than a literal keyword inventory. `US8706750B2` describes query suggestions derived from query-log frequency, co-occurrence, stemming, and search history. `US20220245178A1` describes predictive suggestions using prior query logs, selected results, location, and local query popularity. These patents document mechanisms Google protected, not proof that the exact implementations remain in production.

Google also states that a meaningful share of searches are new. Query discovery should therefore seek useful opportunity coverage rather than assume any tool can enumerate a complete, fixed keyword universe.

Competitor research belongs here as a discovery method. A competitor's ranking set can expose candidate demand, but the competitor's targets do not establish relevance or value for another site.

The substantive landing page is now published at `keyword-research/keyword-discovery/`. The page models discovery as a candidate-generation and coverage problem. Its key implementation rule is to preserve provenance before deduplication or grouping because Search Console, Autocomplete, Trends, Keyword Planner, competitor datasets, audience research, third-party tools, and AI-assisted expansion expose different evidence with different selection biases.

Current research does not justify Level 3 children beneath Keyword Discovery. `competitor-keyword-research` is the strongest future depth candidate because it has meaningful independent demand and a substantial workflow, but it remains a discovery method within the current ontology. Seed keywords, questions, modifiers, branded/non-branded terms, Autocomplete mining, Search Console mining, and AI-assisted expansion remain techniques or source-specific methods.

## Search Demand

Search Demand owns evidence about how much, where, and when people search.

Substantive coverage includes:

- estimated search volume
- trends and temporal demand
- seasonality and event-driven demand
- geographic and language variation
- demand distribution across query variants
- first-party observed demand from Search Console
- differences among Keyword Planner, Trends, Search Console, and third-party estimates
- uncertainty, sampling, aggregation, and privacy limits

Google Keyword Planner defines average monthly searches as the average number of searches for a keyword and its close variants under the selected time, geography, and network settings. The default period is 12 months. Its Competition field measures advertiser competition, so it should not be interpreted as organic ranking difficulty.

Google Trends measures relative search interest. Google normalizes a sample of searches against total search activity for the selected geography and time, then scales the result from 0 to 100. Equal Trends scores across regions do not imply equal absolute search volume. Very low-volume terms can display zero, and Google adds statistical noise.

Search Console exposes queries that produced impressions or clicks for the property. It omits anonymized queries and does not expose every query row, so it is evidence about demand intersecting the site's existing Search visibility rather than a complete market-demand dataset.

Court evidence gives the long tail a stronger definition than common SEO shorthand. Google's own witness testimony described tail queries as individually rare queries that collectively make up a significant part of the query stream. The same record says whether a query is head or tail is relative to the volume and composition of a search engine's query stream. It also documents fresh queries and location-specific queries as areas where additional query-scale data is particularly valuable.

Content Warehouse independently exposes query-level measurement structures. `ResearchScienceSearchNavboostQueryInfo` includes a query string, an estimated impression count, a query count, long-click counts, and query-document long-click counts. These fields establish that Google has internal query-level count and interaction representations. They do not make those internal counts available to publishers or establish equivalence with Keyword Planner, Trends, or Search Console metrics.

Search demand is therefore broader than one volume number.

The substantive landing page is now published at `keyword-research/search-demand/`. It models demand as a profile across magnitude, query-frequency distribution, time, geography, query aggregation, and measurement confidence. Search volume is a major measurement inside that model, while traffic potential remains downstream in Keyword Selection.

Current research does not justify Level 3 children beneath Search Demand. `search-volume` has meaningful standalone query demand but is the central magnitude measurement of the parent rather than an independent domain. Long-tail queries remain a frequency-distribution concept; seasonality and search trends remain temporal dimensions; Google Trends and Keyword Planner remain data sources rather than ontology owners.

## Search Intent

Search Intent owns the practitioner inference about the need or task behind a search.

Substantive coverage includes:

- informational, navigational, transactional, commercial, local, and other useful intent labels
- why fixed intent taxonomies are analytical shortcuts rather than universal Search buckets
- mixed and ambiguous intent
- context such as device, location, time, and events
- SERP composition as observable intent evidence
- query reformulation and multi-query search tasks
- confidence when intent is uncertain

Google research has long modeled intent in multiple ways. Broder's historical taxonomy separated informational, navigational, and transactional searches. Later Google research shows that users reformulate queries across sessions, query refinements can be clustered by underlying intent, and the intent associated with the same literal query can shift over time.

Court-released testimony provides a concrete contextual example. Pandu Nayak explained that the same `Bank of America` query can carry stronger local or ATM-seeking intent on mobile and stronger online-banking or research intent on desktop.

The broader trial record reinforces that this is structural rather than anecdotal. Google and other search witnesses described mobile and desktop query mixes as materially different, with user location changing the likely information need for some searches. Search Quality Rater Guidelines independently treat query interpretation, user intent, locale, and user location as separate considerations and explicitly allow multiple possible intents for the same query interpretation.

Google patent `US8868548B2` provides another independent mechanism model. It describes inferring intent from query refinements across sessions, result interactions, language, and location, then using that inferred intent in subsequent search processing. The patent does not establish current deployment, but it strongly supports the conclusion that intent cannot be reduced to a fixed modifier taxonomy.

Search intent belongs here as a research conclusion about user need. Google's internal query expansion, rewriting, decomposition, and learned query representations remain under How Google Search Works / Query Understanding.

The substantive landing page is now published at `keyword-research/search-intent/`. It models intent as an evidence-backed profile rather than a fixed property of a keyword: interpretation, user task, primary and secondary needs, context, SERP evidence, and confidence. The page distinguishes the historical Broder taxonomy, Google's rater taxonomy, and the current four-label practitioner taxonomy instead of presenting them as one Google system.

Current research does not justify Level 3 children beneath Search Intent. Informational, navigational, commercial, transactional, local, mixed intent, and SERP intent analysis are components of the same inference problem rather than independently coherent domains.

## Keyword Clustering

Keyword Clustering owns analytical grouping of related queries into search-opportunity sets.

Substantive coverage includes:

- lexical and semantic similarity
- shared or distinct intent
- SERP overlap as behavioral evidence
- query-refinement relationships
- head terms and supporting variants
- ambiguous or mixed clusters
- manual, SERP-based, embedding-based, and hybrid clustering methods
- confidence thresholds and reasons to split or merge research clusters

Google research on clustering query refinements demonstrates that related searches can be grouped by likely underlying intent using session and click evidence. Current SEO tools commonly use SERP overlap, semantic relationships, or proprietary parent-topic methods for the practitioner version of this problem.

Google patent `US9582766B2` makes this relationship more explicit. It models query-refinement clustering as a graph containing query-to-query transitions and query-to-clicked-document relationships, then clusters refinements that are likely to represent distinct information needs. That provides strong conceptual support for combining query language, session behavior, and result overlap when evaluating whether searches belong together.

Independent search research reaches a similar conclusion. Microsoft work on query intent has used reformulations, co-clicks, and shared clicked URLs to infer equivalent or related intents, while also showing that tail-query sparsity makes purely behavioral grouping less reliable. This corroborates the need for hybrid clustering rather than one universal SERP-overlap threshold.

A keyword cluster is a research object. It does not automatically imply one page. Deciding how many independent resources should exist belongs to Information Architecture.

The substantive landing page is now published at `keyword-research/keyword-clustering/`. It models clustering as multi-signal inference across query language, intent, SERP overlap, reformulations, clicked-document relationships, embeddings, and manual judgment. It explicitly separates the analytical query cluster from the later resource-identity decision.

Current research does not justify Level 3 children beneath Keyword Clustering. SERP clustering, semantic clustering, intent clustering, keyword grouping, and tool-specific clustering remain methods inside the same relationship problem.

## Keyword Selection

Keyword Selection owns evaluation and selection among discovered search opportunities.

Substantive coverage includes:

- relevance to the business, audience, product, service, or information objective
- search intent fit
- demand and temporal stability
- expected click or traffic opportunity
- SERP composition and competing result strength
- organic ranking feasibility
- business or conversion potential
- uncertainty in third-party metrics
- tradeoffs among opportunity dimensions

Current practitioner frameworks consistently evaluate multiple dimensions rather than volume alone. Ahrefs combines traffic potential, business potential, ranking difficulty, intent, competitor evidence, and clustering. Semrush combines demand, click potential, conversion potential, trend, difficulty, and real-world business evidence.

Keyword difficulty is a useful concept but third-party scores are proprietary estimates. Ahrefs documents a backlink-based Keyword Difficulty model, while Semrush uses different generic and domain-specific calculations. These scores can support triage but should not be treated as a shared or Google-defined ranking metric.

Keyword Research can rank search opportunities inside a research set. SEO Strategy owns portfolio-level prioritization, sequencing, resource allocation, forecasting, and roadmap decisions.

The second-pass mechanism research did not surface a Google-internal analogue of an SEO "keyword opportunity score." That absence matters. Google evidence strongly supports query frequency, context, user intent, query relationships, result interactions, and temporal variation as separate dimensions. Combining those with business value and publisher feasibility remains a practitioner decision model.

The substantive landing page is now published at `keyword-research/keyword-selection/`. It models selection as gates plus trade-offs across relevance, intent fit, demand, organic click opportunity, site-relative ranking feasibility, business value, and evidence confidence. The output is a pursue, reject, or defer decision with a traceable rationale rather than a universal opportunity score.

Current research does not justify Level 3 children beneath Keyword Selection. Keyword difficulty, traffic potential, business potential, conversion potential, low-competition keywords, and keyword prioritization remain dimensions or decision methods inside the same selection problem. Portfolio prioritization remains with SEO Strategy.

## Shared Methods That Stay on the Parent

Several important topics span multiple children and do not currently justify independent Level 2 pages:

- **SERP analysis** informs intent, clustering, click opportunity, competitive assessment, and selection.
- **Keyword difficulty** is one feasibility input inside Keyword Selection.
- **Search volume** is one demand measurement inside Search Demand.
- **Long-tail keywords** are a real query-distribution concept, but remain inside Search Demand because tail status is fundamentally about relative query frequency. **Question keywords**, **seed keywords**, modifiers, and branded/non-branded terms are query types or discovery techniques.
- **Keyword research tools** are implementations and data sources rather than durable ontology concepts.
- **AI-assisted keyword research** is a method when AI helps brainstorm, classify, cluster, or analyze conventional search demand. Research specific to AI prompts, citations, AI Overviews, AI Mode, and generative-search visibility belongs to AI SEO.

## Boundaries

| Neighbor | Keyword Research owns | Neighbor owns |
| --- | --- | --- |
| **SEO Fundamentals / Relevance** | Selecting the intended search opportunity | The query-resource match as a conceptual relationship |
| **Information Architecture** | Query grouping and search targets | Resource identity, hierarchy, overlap, consolidation, and the decision to create or reuse a resource |
| **On-Page SEO** | Target evidence | Page-level expression through titles, headings, body, links, semantics, and presentation |
| **SEO Content** | Search opportunity evidence | Content planning, coverage, creation, maintenance, and editorial execution |
| **SEO Strategy** | Ranking opportunities within the research set | Initiative prioritization, sequencing, resource allocation, testing, and roadmap decisions |
| **SEO Analytics** | Using observed query data as a research input | Performance measurement, attribution, rank tracking, reporting, and longitudinal analysis |
| **How Google Search Works / Query Understanding** | Practitioner inference about user intent and query relationships | Google's query expansion, rewriting, decomposition, and internal representations |
| **AI SEO** | AI used as a conventional research method | AI-search prompts, answer systems, citations, generative discovery, and AI-surface visibility |

## Concepts Rejected as Level 2

- `keyword-mapping/`: assigning queries or clusters to URLs requires a resource-identity decision and belongs primarily to Information Architecture.
- `keyword-difficulty/`: important metric category, but one input to selection and heavily tool-dependent.
- `serp-analysis/`: cross-cutting research method used by several children.
- `competitor-keyword-research/`: major discovery method that fits inside Keyword Discovery.
- `long-tail-keywords/`: useful query characteristic, not an independent research domain.
- `keyword-cannibalization/`: when it means competing resources and consolidation, its primary home is Information Architecture.
- `keyword-research-tools/`: high search demand but tool/product entities are cross-cutting and volatile.
- `topic-clusters/`: when it means a content or site architecture pattern, ownership belongs to Information Architecture and SEO Content.

## Research Data Notes

Directional US Keyword Planner checks were used to challenge naming and topic depth. Tool-related terms had substantial demand, while durable analytical concepts such as clustering and intent had lower exact-term demand. The head term `keyword research` also showed unusually large monthly spikes in the sampled 12-month series, making its average unsuitable as a stable ontology signal.

This reinforces the project rule that query demand informs naming and prioritization but does not determine hierarchy.

## Evidence Base

Primary and near-primary evidence used in this research includes Google Keyword Planner documentation, Google Trends documentation, Search Console query-data documentation, Google Autocomplete documentation, Google Search and information-retrieval research on intent and query reformulation, and court-released Pandu Nayak testimony on contextual query intent and Google query processing.

The second-pass evidence base also includes Google patents on query suggestions, intent inference, and query-refinement clustering; Content Warehouse query-count and query-document interaction structures; broader DOJ trial evidence on tail queries, fresh queries, location, and device differences; Search Quality Rater Guidelines on query interpretation and locale; and independent information-retrieval research on intent inference and tail-query sparsity.

Current Ahrefs and Semrush material was used as planning evidence for practitioner workflows, terminology, clustering methods, difficulty metrics, and opportunity-selection frameworks. These sources do not establish Google ranking mechanisms.
