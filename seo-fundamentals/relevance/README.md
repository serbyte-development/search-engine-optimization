# SEO Relevance

Relevance is the relationship between an interpreted search and a resource: whether the query and resource concern the same subject.

A 2019 internal Google email defined basic relevance as determining whether a document and query are "talking about the same thing." Court-released engineer interviews separately describe topicality as Google's determination of how relevant a document is to a given query.

## Relevance Is Query-Dependent

Relevance exists relative to a particular search.

The same page can be a strong match for one query, a partial match for another, and irrelevant to a third. Google engineer Hyung-Jin Kim described topicality as explicitly connected to the query, while Google's Quality bucket is generally static across queries and not connected to a specific query, with documented exceptions.

Search participation, relevance, quality, and ranking answer different questions:

| Question | Concept |
| --- | --- |
| Can the resource participate in search? | Eligibility and indexing |
| Does the resource match this search? | **Relevance** |
| How strong is the resource beyond the match itself? | Quality and authority |
| Which candidate should appear above the others? | Ranking |

High relevance does not guarantee high visibility. A relevant resource still has to enter the candidate set and compete against other relevant resources using additional ranking evidence.

## What Relevance Must Match

For SEO analysis, one useful way to examine the search-resource relationship is across several dimensions:

| Dimension | Question |
| --- | --- |
| **Subject or entity** | Is the resource about the thing the search refers to? |
| **Need or task** | Does the resource address what the searcher is trying to find, learn, compare, reach, or accomplish? |
| **Resource purpose** | Is the resource the right kind of answer or destination for that need? |
| **Context** | Do qualifiers such as language, location, or freshness materially change the match? |

These are analytical dimensions, not disclosed Google scoring buckets. **[Keyword Research](../../keyword-research/)** owns search-demand discovery, intent research, and target selection. Relevance owns the resulting conceptual question: how well the chosen search need corresponds to the resource.

## Relevance Extends Beyond Literal Keywords

Words remain fundamental relevance evidence. Google's disclosed systems still use document body terms and query terms.

Google also transforms queries and uses learned query-resource representations. Pandu Nayak's 2025 interview shows query expansion and decomposition, name and spelling interpretation, and learned query-document representations used in retrieval and ranking. Court-released material separately identifies **Body, Anchors, and User Interactions** as the three pillars of ranking; Kim later described **Anchors, Body, and Clicks (ABC)** as three fundamental signals and key components of topicality.

Relevance therefore includes lexical evidence plus information that can connect a search and resource beyond exact wording. Anchor text and surrounding context can describe a resource from outside its body, while historical query-document interactions can provide additional relevance and ranking evidence. Google's production mechanisms for query transformation, topicality, learned systems, and interaction processing belong under **[How Google Search Works](../../how-google-search-works/)**.

No single metric such as keyword density, exact-match repetition, or raw click-through rate describes this broader relevance relationship.

## Relevance and Neighboring Concepts

Relevance is not a single pipeline stage. Query-resource matching can influence candidate retrieval and later ranking, while participation and final ordering remain separate problems.

| Concept | Boundary |
| --- | --- |
| **Participation and eligibility** | Whether a resource can enter the relevant search process. Publisher-side implementation belongs in **[Technical SEO](../../technical-seo/)**. |
| **Relevance** | How well the interpreted search corresponds to a resource. |
| **Quality and authority** | Evidence about resource or source strength beyond the search-resource match itself. |
| **Retrieval** | Google's selection of candidate resources. See **[Google Retrieval](../../how-google-search-works/retrieval/)**. |
| **Ranking** | Google's scoring and ordering of retrieved candidates using relevance and other evidence. See **[Google Ranking](../../how-google-search-works/ranking/)**. |

Court-released evidence describes retrieval as preliminary candidate selection before ranking. RankEmbedBERT provides a concrete boundary example: it retrieves additional documents that are then scored during ranking, while related RankEmbed evidence describes learned query-document representations used in both retrieval and ranking. Query expansion, rewriting, decomposition, and other query-side mechanisms belong in **[Google Query Understanding](../../how-google-search-works/query-understanding/)**.

## Relevance Across SEO Work

Relevance is the shared concept; different SEO disciplines act on different parts of the relationship.

**[Keyword Research](../../keyword-research/)** identifies demand, studies intent, and chooses targets. **[On-Page SEO](../../on-page-seo/)** owns page-level implementation used to express relevance. **[SEO Content](../../seo-content/)** owns content planning, creation, coverage, and maintenance. **Information architecture** owns the conceptual organization and relationships among resources. Google's query interpretation, retrieval, topicality, learned systems, interaction systems, and ranking mechanisms remain under **[How Google Search Works](../../how-google-search-works/)**.

For practitioners, the objective is strong correspondence between a resource's purpose and information and the searches it is intended to compete for.

## Evidence

<details>
<summary><strong>Primary evidence</strong></summary>

- [DOJ UPX0197 — Internal Google email on relevance and deep learning](https://www.justice.gov/d9/2023-11/417828.pdf)
- [DOJ UPX0004 — Life of a Click / The 3 Pillars of Ranking](https://www.justice.gov/atr/media/1322476/dl)
- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact — retrieval and ranking testimony](https://www.justice.gov/atr/media/1340251/dl)
- [Google Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)

</details>
