# Keyword Clustering

Keyword clustering groups related queries into research sets that can be evaluated together.

The output is a **query cluster with supporting evidence**: which queries are included, why they appear related, where the evidence is strong or weak, and which queries may need to be split later. A cluster is a research object. Decisions about pages, URLs, and content briefs happen downstream.

## Clustering Solves a Relationship Problem

Keyword lists usually contain many phrases that are related without being interchangeable.

Two queries can:

- use different words while expressing the same need
- share most of their words while expressing different needs
- represent broad and narrow versions of one task
- appear in the same search journey without belonging to the same intent
- return many of the same results
- return different results even when they are semantically close

Keyword clustering tries to determine which of these relationships are strong enough to analyze together.

```mermaid
flowchart LR
    Q[Candidate queries] --> L[Lexical evidence]
    Q --> I[Intent evidence]
    Q --> S[SERP overlap]
    Q --> B[Behavioral relationships]
    Q --> E[Embedding similarity]
    L --> C[Query cluster]
    I --> C
    S --> C
    B --> C
    E --> C
    C --> K[Keyword Selection]
    C --> A[Information Architecture]
```

Strong clustering decisions usually combine several signals. Each signal captures a different part of the relationship between queries.

## Intent Defines the Main Semantic Boundary

Queries with similar wording can represent different information needs, while queries with different wording can represent the same need.

Google research on query refinements provides a mechanism-level example. Researchers grouped related queries by likely underlying user intent using anonymized query-session and clicked-document evidence. The approach outperformed methods based only on clicks or only on query sessions because each signal captured a different part of the relationship.

For clustering, the practical implication is that a useful group should reflect a shared or closely related user need. Shared vocabulary alone cannot establish that relationship.

**[Search Intent](../search-intent/)** provides the intent profile for individual queries and query sets. Keyword Clustering uses that evidence to decide which queries belong together.

## Lexical Similarity Finds Candidate Relationships

Lexical similarity is the simplest clustering signal. It can identify stems, synonyms, modifiers, reordered phrases, singular/plural variants, and other surface relationships.

For example, `espresso recipe`, `how to make espresso`, and `making espresso at home` use different wording but may describe a closely related task. Other query pairs can share nearly identical vocabulary while implying different needs, such as a definition query and a product comparison query.

Text similarity is useful for generating candidate groups, especially at scale. When a bad merge would be costly, those candidates should be tested against stronger evidence.

## SERP Overlap Provides Observable Relationship Evidence

One of the most common practitioner methods is comparing the search results returned for two queries.

When Google repeatedly ranks many of the same URLs for both queries, that overlap is evidence that similar resources can satisfy both searches under the current search environment. Current Ahrefs and Semrush clustering workflows both use SERP similarity or overlap as an important grouping signal.

SERP overlap is useful because it observes the output of a live search system rather than relying only on query language.

It also has important limitations:

- results can change over time
- location and device can alter the result set
- personalization and search features can change what is visible
- a shared dominant result set can hide meaningful secondary intent
- low-quality or weak SERPs can produce misleading overlap
- different thresholds can produce very different clusters

No Google documentation establishes a universal SERP-overlap percentage that means two publisher keywords belong on one page.

Store SERP overlap as evidence. Page decisions still require downstream analysis.

## Search Behavior Reveals Relationships That Text Misses

Google research and patents provide unusually direct evidence that query relationships can be inferred from user behavior.

Google's work on clustering query refinements models related searches as a graph containing:

- the original query
- subsequent query refinements
- queries that co-occur in sessions
- documents users selected from the results

The model combines query-to-query transitions with query-to-document relationships. Two query refinements can be treated as related when typical search sessions lead users toward similar information, even when the query strings differ.

Google patent `US9582766B2` describes clustering query refinements into groups likely to represent distinct information needs. Patent evidence establishes a documented mechanism without proving that the exact implementation remains in production.

Independent Microsoft research reaches a similar conclusion. Work using reformulations, shared clicks, and learned intent representations shows how behavioral evidence can connect queries with different wording while exposing the limits of purely lexical clustering.

## Internal Query-Document Data Supports the Same Relationship Model

Google's Content Warehouse exposes query-level interaction structures such as `ResearchScienceSearchNavboostQueryInfo`, including query counts, estimated impressions, long-click counts, and query-document counts.

These fields establish that Google maintains query-specific and query-document interaction representations internally. They do not reveal Google's clustering rules, current weights, or a publisher-accessible keyword-clustering system.

Court-released Google evidence also shows that Google's Search systems transform queries through expansion and decomposition before later retrieval and ranking. This reinforces the broader point that literal query strings are only one representation of a search need.

Keyword Clustering should therefore treat query language as one evidence layer among several.

## Search Console Provides a Current Grouping Example

Google Search Console provides a publisher-facing example of query grouping.

For properties with enough data, the Insights report groups similar queries so performance can be analyzed at a higher level. Google names each group after its best-performing query and aggregates clicks across the queries in that group. The Performance report remains available for the underlying individual queries.

Google does not publish the complete grouping algorithm. The feature still demonstrates that individual query strings and grouped query concepts can serve as different analytical representations.

Search Console groups should not be copied directly into site architecture. They represent observed site queries for reporting purposes rather than instructions for resource design.

## Common Clustering Methods

Different clustering methods emphasize different evidence classes. The right method depends on query volume, available data, and the cost of a wrong merge.

### Manual Clustering

Manual clustering uses researcher judgment to compare language, intent, SERPs, and context.

It works well for small or high-value query sets where the cost of a wrong merge is high. Its main constraints are scale and consistency.

### Lexical and Semantic Clustering

Text-based methods use token overlap, stemming, vector similarity, embeddings, or related language models to place similar queries near one another.

These methods are fast and useful for large candidate sets. They can also group queries that are topically similar but behaviorally different, so semantic similarity alone does not establish shared search intent.

### SERP-Based Clustering

SERP-based methods group queries by overlapping ranking URLs or similar result sets.

This is a strong practitioner signal because it incorporates the current search environment. Its output still depends on location, time, threshold design, result depth, and how search features are handled.

### Behavioral Clustering

Behavioral methods use reformulations, co-occurrence, clicked documents, or other search-log relationships.

Search engines can apply these methods using large-scale interaction data. Publishers usually have only partial behavioral evidence through products such as Search Console, analytics, and their own internal search data.

### Hybrid Clustering

Hybrid clustering combines two or more evidence classes.

A practical workflow often uses semantic similarity to generate candidate groups, intent analysis to identify obvious mismatches, SERP overlap to test the relationship, and manual review for ambiguous or high-value clusters.

Hybrid methods are generally more robust because one signal can expose weaknesses in another.

## Handle Mixed and Ambiguous Clusters Explicitly

Some queries do not belong cleanly in one group.

Ambiguity can come from:

- multiple likely intents
- broad head terms
- entities with several meanings
- location-sensitive needs
- unstable or changing SERPs
- queries that sit between two task stages
- sparse behavioral data

Preserve that uncertainty instead of forcing every query into exactly one cluster.

A useful cluster record can include:

| Field | Purpose |
| --- | --- |
| **Cluster label** | Human-readable name for the research group |
| **Included queries** | Queries currently treated as related |
| **Primary relationship** | Intent, SERP overlap, semantic similarity, behavior, or another basis |
| **Evidence** | Observed SERPs, intent notes, source data, similarity measures, or query relationships |
| **Confidence** | How strongly the evidence supports the grouping |
| **Ambiguous queries** | Queries that may belong in more than one group |
| **Split conditions** | Evidence that would justify separating part of the cluster later |

## Head Terms and Supporting Queries

A cluster often has one query that works well as a human-readable label. It may be the highest-demand query, the broadest query, or simply the clearest description of the shared need.

That label does not imply a special Google-defined "primary keyword."

Other queries in the cluster can represent:

- synonyms
- alternate phrasings
- questions
- narrower formulations
- modifiers
- supporting sub-needs
- close variants

The cluster label is an organizational convenience. Later analysis determines which queries are central, secondary, ambiguous, or weakly attached.

## Cluster Before Mapping Resources

Keyword clustering organizes the research set. Resource design comes later.

This boundary matters because current SEO tools often describe clustering as a direct one-cluster-to-one-page workflow. That can be a useful planning shortcut, but it combines two separate decisions.

Keyword Clustering asks:

> Which searches appear to belong to the same or closely related opportunity?

**[Information Architecture](../../seo-fundamentals/information-architecture/)** asks:

> What resources should exist, which existing resource should own the need, and when should related needs be split or consolidated?

One cluster can eventually map to one page, part of a page, multiple resources, an existing resource, or no new resource.

Keeping those stages separate prevents a clustering threshold from silently becoming a site-architecture rule.

## A Practical Clustering Workflow

1. **Start with discovered queries.** Preserve source provenance from Keyword Discovery.
2. **Attach demand and intent evidence.** Keep meaning and context with the query strings.
3. **Generate candidate groups.** Use lexical or semantic similarity to reduce the working set when needed.
4. **Compare SERPs.** Record overlapping URLs and meaningful result differences for important query pairs.
5. **Review behavioral relationships where available.** Search Console, internal search, and other first-party data can expose useful query relationships.
6. **Split obvious intent conflicts.** Shared vocabulary is insufficient when the underlying tasks differ materially.
7. **Preserve ambiguous queries.** Keep low-confidence assignments visible instead of forcing them into a tidy structure.
8. **Assign confidence.** High-confidence clusters should have converging evidence from multiple signals.
9. **Hand clusters downstream.** Keyword Selection evaluates opportunity; Information Architecture decides resource identity.

## Common Keyword Clustering Errors

- Grouping solely by shared words.
- Treating semantic similarity as proof of shared search intent.
- Using one arbitrary SERP-overlap percentage for every market and query type.
- Assuming overlapping SERPs are permanently stable.
- Ignoring location, device, time, or mixed intent when comparing results.
- Treating every cluster as a required new page.
- Letting a tool's proprietary cluster labels replace manual review for important opportunities.
- Merging broad head terms with narrower queries without checking whether the underlying tasks actually align.
- Forcing every ambiguous query into one mutually exclusive cluster.
- Discarding the evidence used to create the cluster.

## Evidence

> [!NOTE]
> Keyword clustering is a practitioner research process informed by search-system evidence. Google research, patents, internal schemas, Search Console grouping, and independent IR research strongly support multi-signal query relationships. They do not disclose a universal publisher-side clustering threshold or a rule that one cluster must equal one page.

<details>
<summary><strong>Primary and supporting sources</strong></summary>

### Google research, patents, and internal evidence

- [Google Research: Clustering Related Queries Based on User Intent](https://research.google/blog/clustering-related-queries-based-on-user-intent/)
- [Google Research: Clustering Query Refinements by User Intent](https://research.google/pubs/clustering-query-refinements-by-user-intent/)
- [US9582766B2: Clustering query refinements by inferred user intent](https://patents.google.com/patent/US9582766B2/en)
- [Google Content Warehouse: ResearchScienceSearchNavboostQueryInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ResearchScienceSearchNavboostQueryInfo.html)
- [DOJ PXR0357: 2025 interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)

### Public Google evidence

- [Google Search Console: Insights report](https://support.google.com/webmasters/answer/16308503)
- [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf)

### Independent search research

- [Microsoft Research: Inferring Query Intent from Reformulations and Clicks](https://www.microsoft.com/en-us/research/publication/inferring-query-intent-from-reformulations-and-clicks/)
- [Microsoft Research: Learning web search intent representations from massive web search logs](https://www.microsoft.com/en-us/research/blog/learning-web-search-intent-representations-from-massive-web-search-logs/)

### Practitioner methodology

- [Ahrefs: How To Do Keyword Clustering the Easy Way](https://ahrefs.com/blog/keyword-clustering/)
- [Semrush: How to Do Keyword Clustering & Why It Helps SEO](https://www.semrush.com/blog/keyword-clustering/)

</details>
