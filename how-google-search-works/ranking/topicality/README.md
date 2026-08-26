# Google Topicality

**Topicality**, also described as **T\***, is Google's query-dependent relevance layer for ranking web documents. Court-released notes from Google engineer Hyung-Jin Kim describe Topicality as Google's determination of how relevant a document is to a query and identify **Anchors, Body, and Clicks (ABC)** as its key components.

Kim described ABC as three fundamental raw signals and said T\* effectively combines at least those signals in a relatively hand-crafted way. The disclosed record establishes the architecture and the importance of ABC to Topicality while leaving the current formula, weights, transformations, and complete input set undisclosed.

## Where Topicality Fits in Ranking

Kim identified three high-level buckets that compose Google's Final IR score:

```mermaid
flowchart LR
    Q[Query] --> T[Topicality / T*]
    D[Retrieved document] --> T
    A[Anchors] --> T
    B[Body] --> T
    C[Clicks] --> T
    T --> F[Final IR]
    N[Navboost] --> F
    Y[Quality] --> F
```

| Bucket | Disclosed role |
| --- | --- |
| **Topicality / ABC** | Query-dependent relevance between the search and document. |
| **[Navboost](../navboost/)** | Separate query-document interaction component built from historical user activity. |
| **Quality** | Largely query-independent page/site quality evidence, with documented query-dependent exceptions. |

This makes Topicality a ranking-stage relevance layer. **[Retrieval](../../retrieval/)** selects candidate documents first; Topicality helps score those candidates for the interpreted query. General relevance as an SEO concept belongs in **[SEO Relevance](../../../seo-fundamentals/relevance/)**.

## Anchors, Body, and Clicks

Kim's interview notes define the ABC inputs directly:

| Input | What the disclosed evidence establishes |
| --- | --- |
| **Anchors (A)** | Links from source pages to a target document provide anchor-derived evidence about that document. |
| **Body (B)** | Terms in the document provide document-side relevance evidence. |
| **Clicks (C)** | Historical user interaction with a result provides query-document evidence; Kim's notes specifically describe time spent before returning to the SERP. |

An earlier internal Google presentation used **Body, Anchors, and User-interactions** as the "3 Pillars of Ranking" and noted that "clicks" could be used as shorthand for user interactions. That presentation included clicks, attention on a result, carousel swipes, and subsequent queries as examples of interaction data. Combined with Kim's later ABC description, the evidence strongly supports interaction-derived information as a fundamental relevance input while leaving the exact current contents of C undisclosed.

### Anchors

Anchors provide information about a target document from linking source pages. Kim defines A as a source page pointing to a target page. Google's Content Warehouse anchor structures independently corroborate that Google stores anchor words, nearby context, source-page information, locality, and ranking-related metadata.

Those internal fields establish a rich anchor representation. They do not establish the current T\* weight of any individual field or a formula for manipulating anchor text to produce a predictable ranking change.

### Body

Body is the document-side component of ABC. Kim's notes describe B as **terms in the document**, consistent with Topicality's role in judging relevance to query terms.

This evidence supports lexical document relevance as a core part of T\*. It does not establish keyword density, exact-match repetition, term-frequency thresholds, or any public scoring formula as direct proxies for Topicality.

### Clicks

Clicks are the user-side component of ABC. Kim's notes describe C historically in terms of how long a user stayed on a linked page before returning to the SERP. The older "3 Pillars" presentation uses user interactions more broadly and explicitly warns that "clicks" can be shorthand.

The disclosed C input represents interaction-derived relevance evidence broader than a raw click-through-rate metric. Public evidence does not disclose a dwell-time threshold, a Search Console CTR mapping, or the exact interaction features currently included in T\*.

## Topicality Is Query-Dependent

Kim explicitly described Topicality as connected to a given query. T\* judges a document using query-relative evidence, so the same document can receive different relevance treatment across searches.

The interview also characterizes Topicality at its core as an older-style information-retrieval metric that underwent substantial engineering development. That description supports a query-document relevance interpretation without implying that T\* is a simple lexical score. ABC itself spans document terms, links, and user interaction evidence.

## Topicality and Navboost

Topicality and Navboost share a relationship with user interaction evidence. The disclosed ranking architecture keeps them as separate high-level buckets.

Kim's notes create an important boundary detail: the discussion of **Clicks (C)** mentions "things like Navboost," while the same interview later lists **ABC/topicality** and **Navboost** separately among the high-level components of Final IR. This supports a relationship between the systems without exposing the exact wiring between them.

The evidence does not establish whether T\* consumes a Navboost output directly, whether the systems share upstream interaction data, or whether C includes distinct click-derived signals. This page therefore treats C as Topicality's disclosed interaction input and Navboost as the separate ranking component documented in **[Google Navboost](../navboost/)**. Navboost's history window, aggregation, segmentation, and click-statistic structures belong on that page.

## What Topicality Means for SEO

Topicality provides a concrete Google mechanism behind query-document relevance: ranking can combine evidence from the document itself, the web's links to it, and historical user interactions with it.

That architecture does not provide a direct optimization formula. The disclosed evidence does not justify treating keyword density, anchor-text ratios, CTR, dwell time, or any single observable metric as a standalone T\* score.

Use **[SEO Relevance](../../../seo-fundamentals/relevance/)** for the general query-resource relationship. **[On-Page SEO](../../../on-page-seo/)**, **[SEO Content](../../../seo-content/)**, and **[Link Building](../../../link-building/)** own implementation decisions. This page stays focused on Google's disclosed ranking mechanism.

## Evidence

> [!NOTE]
> Court evidence strongly supports Topicality/T\* as a query-dependent ranking layer, ABC as its key components, and Anchors, Body, and Clicks as fundamental raw signals. The public record does not disclose T\*'s complete current feature set, formula, weights, thresholds, or exact data flow between Clicks and Navboost.

<details>
<summary><strong>Primary sources</strong></summary>

- [DOJ PXR0356 - Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ UPX0004 - Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl)
- [Google Content Warehouse - `AnchorsAnchor`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)

</details>
