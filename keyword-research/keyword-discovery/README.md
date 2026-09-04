# Keyword Discovery

Keyword discovery is the process of generating candidate searches and audience language for later analysis.

Its immediate output is a **candidate query set with provenance**: the query or phrase, where it came from, and enough context to interpret the observation correctly. Demand analysis, intent analysis, clustering, and opportunity selection happen later in **[Keyword Research](../)**.

## Discovery Is a Coverage Problem

Publisher-facing research sources expose partial views of what people search.

Court-released Google evidence describes tail queries as individually rare searches that collectively form a significant part of the query stream. In 2019, Google said that about 15% of daily searches were queries it had not seen before. Search language continually changes as people express new needs, use new wording, react to events, and refine previous searches.

The practical objective is therefore broad, useful coverage across multiple evidence sources.

```mermaid
flowchart LR
    S[Seed set] --> G[Google query surfaces]
    S --> F[First-party search data]
    S --> C[Competitor search footprints]
    S --> A[Audience language]
    S --> X[Tools and assisted expansion]
    G --> P[Candidate pool with provenance]
    F --> P
    C --> P
    A --> P
    X --> P
    P --> D[Search demand]
    P --> I[Search intent]
    P --> K[Keyword clustering]
```

Each source exposes a different slice of search behavior. Combining them reduces source-specific blind spots.

## Start With a Seed Set

A seed is an initial concept used to expose additional candidate searches. Useful seeds can come from:

- products and services
- problems and desired outcomes
- entities, categories, features, and attributes
- customer terminology
- existing Search Console queries
- known competitors
- existing pages and site sections
- locations, industries, audiences, and use cases

Seeds are inputs to exploration. They should be broad enough to open useful branches without becoming a preselected list of final targets.

Google Keyword Planner reflects this model directly. Its keyword-idea system can generate candidates from seed keywords, a URL, a whole website, or combinations of keyword and URL inputs. Different seeds can expose different parts of the available idea set.

## Use Multiple Discovery Sources

| Source | Useful discovery signal | Selection bias |
| --- | --- | --- |
| **Search Console** | Exact queries already associated with the site in Google Search | Existing impressions and visibility shape what appears; anonymized queries and row limits hide part of the query set |
| **Keyword Planner** | Related keyword ideas from words, URLs, or websites | Output is generated inside an advertising research product and depends on the supplied seeds, location, language, and network settings |
| **Autocomplete** | Common or trending query completions related to the characters already entered | Predictions depend on the typed prefix and factors such as language, location, freshness, and prior searches |
| **Google Trends** | Related searches and queries with rising interest | Related searches are conditioned on the entered term, selected scope, and Trends methodology |
| **Competitor search footprints** | Queries and pages already visible for relevant competing sites | A competitor's visibility includes opportunities that may have little relevance or value for another site |
| **Customer, sales, support, and community language** | Problems, questions, objections, terminology, entities, and desired outcomes expressed by real audiences | Strong language and relevance evidence with no inherent search-volume measurement |
| **Third-party SEO tools** | Large modeled keyword databases, competitor sets, questions, modifiers, and related terms | Coverage and metrics depend on proprietary crawling, clickstream, SERP, and modeling systems |
| **AI-assisted expansion** | Rapid brainstorming, reformulation, classification, and terminology expansion | LLM-generated candidates are language hypotheses without direct Google search-demand evidence unless connected to search data |

Source provenance should survive collection. A phrase observed in Search Console carries different evidence from an LLM-generated phrase or an Autocomplete prediction.

## Mine Search Console for Existing Search Associations

Search Console is first-party evidence about queries already intersecting a site's Google Search visibility.

The Performance report exposes query strings that produced impressions or clicks for the property. Query filters and regular expressions make it possible to surface recurring modifiers, questions, brands, entities, locations, and other patterns. Page filters can reveal the queries associated with a specific existing resource.

Google omits anonymized queries for privacy and limits the rows available through the standard interface. Search Console discovery therefore describes an observed slice of the site's search footprint.

Google's current Search Console Insights experience can also group similar queries for properties with enough query data. The Performance report still exposes individual query strings, while Insights can present related queries as a group. These are two useful representations of the same research space: raw observed queries and higher-level query groupings.

Search Console is especially valuable for finding:

- unexpected queries already earning impressions
- queries sitting near an existing page's current topic boundary
- new modifiers and entities appearing around established demand
- branded and non-branded query patterns
- questions and long-tail formulations hidden inside broader topic performance

## Expand Through Google's Query Surfaces

Google exposes several surfaces that can reveal additional language and relationships.

### Autocomplete

Google describes Autocomplete as predictions that help complete a search. Predictions begin from real searches and are influenced by factors including language, location, freshness, and previous searches.

Autocomplete is useful for discovering formulations around a seed or prefix. Its prediction order has no published equivalence to search volume, business value, or organic ranking opportunity.

Google patents provide mechanism-level context for why query prediction can expose more than literal prefix matching. Patented systems describe using query-log frequency, co-occurrence, stemming, search history, selected results, location, and regional query popularity when generating predictions. Patents establish documented mechanisms and require separate evidence for current production use.

### Related and Rising Searches

Google Trends reports **related searches** that users also searched in the same session and **rising searches** whose interest increased most strongly during the selected period.

These relationships can uncover adjacent language and emerging demand that a static keyword list misses. The output remains conditioned on the starting term, geography, time period, category, and Trends sampling and normalization.

### Keyword Planner

Keyword Planner can expand from words, URLs, and websites. URL and site seeds are useful when the researcher knows a relevant page or domain but does not yet know the vocabulary Google Ads will associate with it.

Its historical metrics are separate from the discovery step. Candidate generation answers what terms the system surfaced. **Search Demand** later evaluates how much demand the evidence supports.

## Discover Queries Through Competitor Search Footprints

Competitor research can expose candidate searches that have already produced observable organic visibility for another site.

The useful comparison set is usually **search competitors**: domains or pages competing in relevant search results. These can differ from the companies a business considers its commercial competitors.

A practical competitor-discovery workflow is:

1. Identify domains and pages repeatedly appearing across relevant searches.
2. Extract the queries and top pages associated with those competitors.
3. Find shared and unique query sets across several relevant competitors.
4. Inspect the pages and SERPs behind promising candidates.
5. Carry relevant candidates forward with the competitor and source URL recorded.

Keyword-gap tools automate portions of this process. Their output is candidate evidence. Relevance to one competitor does not transfer automatically to another site.

Practitioner evidence reaches the same conclusion operationally. Austin Serb's published Bespoke case study describes analyzing leading local competitors, identifying their high-traffic search terms, and reverse-engineering successful content patterns as inputs to a broader SEO strategy.

## Use Audience Language to Escape Tool Vocabulary

Keyword databases tend to reinforce language already present in search and advertising datasets. Audience research can expose vocabulary that has not yet been represented clearly in those systems.

Useful sources include:

- sales calls and sales objections
- support tickets and chat logs
- customer interviews
- product reviews
- community discussions
- surveys and on-site search logs
- product, service, and industry terminology used by subject-matter experts

These sources can reveal problems, entities, attributes, alternatives, comparisons, jobs to be done, and phrasing worth testing in search tools.

Audience language supplies candidate relevance evidence. Search demand still needs separate validation.

## Expand Query Forms Without Manufacturing Noise

Useful expansion follows plausible changes in information need or language.

Common dimensions include:

- questions
- features and attributes
- problems and outcomes
- comparisons and alternatives
- audiences and use cases
- locations
- brands and entities
- qualifiers such as cost, size, compatibility, timing, or availability

Mechanical permutation can produce thousands of strings with little additional information. The strongest expansions correspond to language people actually use, distinct contextual needs, or relationships supported by search data.

Google research on session-based query suggestion shows that users reformulate searches as they clarify complex information needs. Terms can be added, removed, copied, or replaced across successive queries. Independent search research similarly uses reformulations and query-transition graphs to discover related searches. Query discovery should therefore look for behavioral and contextual relationships alongside lexical variants.

Google's own **[Query Understanding](../../how-google-search-works/query-understanding/)** can expand, rewrite, and decompose submitted queries during Search processing. Keyword Discovery uses observable evidence to build a practitioner research set; it does not attempt to reproduce Google's internal query-processing graph.

## Preserve Provenance Before Grouping

Discovery data becomes more useful when each candidate retains where and how it was observed.

At minimum, preserve:

| Field | Purpose |
| --- | --- |
| **Candidate query or phrase** | The observed or generated language |
| **Source type** | Search Console, Autocomplete, competitor, customer research, tool, AI, or another source |
| **Source detail** | Seed, page, competitor, customer artifact, query report, or originating URL |
| **Context** | Geography, language, device, time period, or other conditions when relevant |
| **Observed data** | Impressions, clicks, trend direction, source metric, or other directly observed evidence |
| **Notes** | Why the candidate may matter and any caveat about the source |

Preserving provenance lets later stages distinguish an observed query from a generated hypothesis and prevents early deduplication from erasing useful context.

## When Discovery Has Enough Coverage

Discovery can continue indefinitely. A practical stopping condition is diminishing marginal information.

Coverage is usually strong enough to move downstream when:

- first-party query data has been mined where available
- several relevant competitors have been examined
- Google query surfaces have been explored from multiple seed families
- customer or audience language has been incorporated where available
- major entities, problems, attributes, questions, and contextual modifiers are represented
- additional sources mostly repeat existing candidates or add low-information permutations

The resulting candidate pool then moves into **Search Demand**, **Search Intent**, **Keyword Clustering**, and **Keyword Selection**. Those later stages determine magnitude, meaning, relationships, and priority.

## Common Keyword Discovery Errors

- Treating a single tool as a complete keyword universe.
- Interpreting Autocomplete order as search-volume order.
- Using Search Console as a complete market-demand database.
- Copying a competitor's keyword set without re-evaluating relevance.
- Filtering low-volume or unfamiliar candidates before other evidence is considered.
- Generating large modifier permutations that add no distinct need or language.
- Treating LLM brainstorming as observed search behavior.
- Removing duplicate-looking queries before preserving their source and context.
- Creating pages during discovery before clustering and resource-identity decisions are complete.

## Evidence

> [!NOTE]
> Keyword discovery combines observed search data, behavioral relationships, modeled databases, and practitioner inference. Court and Google evidence strongly support a large, changing query space with tail queries, novel queries, reformulations, contextual variation, and query-level behavioral data. The publisher-side workflow for combining these sources is practitioner synthesis.

<details>
<summary><strong>Primary and supporting sources</strong></summary>

### Court, internal, and engineer evidence

- [DOJ Plaintiffs' Proposed Findings of Fact](https://www.justice.gov/atr/media/1340251/dl)
- [DOJ PXR0357: 2025 interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse: ResearchScienceSearchNavboostQueryInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ResearchScienceSearchNavboostQueryInfo.html)
- [Google: Understanding searches better than ever before](https://blog.google/products-and-platforms/products/search/search-language-understanding-bert/)

### Google discovery and search-data surfaces

- [Google Search: How Autocomplete predictions work](https://blog.google/products-and-platforms/products/search/how-google-autocomplete-predictions-work/)
- [Google Trends: Find related searches](https://support.google.com/trends/answer/4355000)
- [Google Search Console: Performance report query dimensions and data groupings](https://support.google.com/webmasters/answer/17011259)
- [Google Search Console: Insights report](https://support.google.com/webmasters/answer/16308503)
- [Google Ads API: Generate keyword ideas](https://developers.google.com/google-ads/api/docs/keyword-planning/generate-keyword-ideas)

### Google research and patents

- [Learning to Attend, Copy, and Generate for Session-Based Query Suggestion](https://research.google/pubs/learning-to-attend-copy-and-generate-for-session-based-query-suggestion/)
- [Google Research: Clustering related queries based on user intent](https://research.google/blog/clustering-related-queries-based-on-user-intent/)
- [US8706750B2: Predictive query completion and predictive search results](https://patents.google.com/patent/US8706750B2/en)
- [US20220245178A1: Predictive Generation of Search Suggestions](https://patents.google.com/patent/US20220245178A1/en)

### Independent and practitioner evidence

- [Microsoft Research: Query Suggestion by Constructing Term-Transition Graphs](https://www.microsoft.com/en-us/research/publication/query-suggestion-by-constructing-term-transition-graphs/)
- [Microsoft Research: Optimal Rare Query Suggestion With Implicit User Feedback](https://www.microsoft.com/en-us/research/publication/optimal-rare-query-suggestion-with-implicit-user-feedback/)
- [Austin Serb: Bespoke Marketing SEO case study](https://www.austinserb.com/projects/bespoke)
- [Ahrefs: Keyword Research](https://ahrefs.com/seo/keyword-research)
- [Semrush: Keyword Research](https://www.semrush.com/blog/keyword-research/)

</details>
