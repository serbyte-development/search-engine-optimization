# Google Navboost

**Navboost** is Google's query-document interaction system for web-result ranking. Court-released Google evidence describes it as a traditional, count-based system that aggregates historical user activity for particular queries and documents and contributes to Google's broader web-ranking score.

A 2025 interview with Google engineer Pandu Nayak describes Navboost as measuring how frequently users click a particular document for a particular query, with users segmented by location and device type. The same evidence describes Navboost as a **query-to-document (QD) lookup table** containing counts or frequencies of user query activity by document. Google's disclosed configuration used the most recent **13 months** of data.

## Query-Document Interaction History

Navboost is built around accumulated interaction history rather than one isolated click.

| Evidence | What it establishes |
| --- | --- |
| **Query + document** | Navboost stores or derives interaction information for a particular query-document relationship. |
| **Historical aggregation** | Court evidence describes Navboost as a memorization system aggregating click-and-query data and, in the disclosed configuration, using 13 months of history. |
| **Contextual segmentation** | Nayak's interview notes explicitly identify location and device-type subsets. |
| **Multiple interaction fields** | Navboost-related Content Warehouse structures contain impressions, clicks, good clicks, bad clicks, last-longest clicks, and squashed/unsquashed variants. |

The Content Warehouse structures add more detail to the aggregation model. `QualityNavboostCrapsFeatureCrapsData` has country, language, device, and location fields, with absent values representing aggregation across the corresponding dimension. Its `signals` field points to click/impression statistics for that slice.

These structures corroborate segmentation and richer interaction data. They do not disclose the current production weight of any individual field, the exact meaning of every internal label, or the formulas that transform those fields into ranking scores.

## Click Data Is More Than Raw CTR

Reducing Navboost to **"CTR is a ranking factor"** loses important parts of the disclosed mechanism.

Nayak's 2025 interview notes say Google avoids simply predicting clicks because clicks are easy to manipulate and are a poor proxy for improving user experience. The notes also describe an earlier shown-versus-clicked signal that was biased by result position: a higher-ranked result naturally receives more exposure and clicks, which can reinforce the existing order if position is ignored.

Google's interaction evidence is therefore more structured than a raw clicks/impressions ratio:

- it is tied to a **query-document relationship**;
- it is accumulated across **history**;
- it can be **segmented by context** such as location and device;
- internal structures distinguish several types of click and impression data;
- Google's own engineering notes explicitly recognize **position bias** and the limits of directly predicting clicks.

Search Console CTR is an observable reporting metric. The disclosed evidence does not establish that Search Console CTR is Navboost's input, reveal a CTR threshold that changes rank, or support a formula where increasing CTR by a given amount mechanically increases ranking.

## Ranking Role

Navboost belongs inside **[Google Ranking](../)** because it contributes to ranking web documents for a query.

Google engineer Hyung-Jin Kim's 2025 interview notes identify three high-level buckets composing the Final IR score: **ABC/topicality, Navboost, and Quality**. Nayak's interview separately identifies Navboost as a traditional signal and shows top-level signals feeding the combined Final IR score used for blue-link ranking.

Court records also characterize Navboost as an important ranking system and a "memorization system" that aggregates click-and-query data about web results delivered to the SERP. This supports a substantive ranking role while leaving exact current weights, thresholds, and execution details undisclosed.

Navboost is one part of a larger ranking system. Query-document interaction history does not replace **[relevance](../../../seo-fundamentals/relevance/)**, quality, links, learned signals, or other ranking evidence.

## Navboost and Glue Are Different Boundaries

Navboost and **Glue** are closely related interaction systems, but they operate across different result boundaries in this repository.

| System | Primary boundary |
| --- | --- |
| **Navboost** | Query-document interaction history for web results and web-result ranking. |
| **Glue** | Interaction data extended across other Search features and used in whole-page ranking. |

The 2025 remedies opinion says Glue contains Navboost information and quotes Nayak describing Glue as Navboost extended to the other features on the page. Glue also includes broader SERP interaction information and feeds the whole-page system. That treatment belongs under **[Google Whole-Page Ranking](../../whole-page-ranking/)** rather than under this page.

This boundary prevents two common errors: treating all SERP interaction data as Navboost, and treating web-result ranking as the same system as whole-page feature composition.

## What Navboost Means for SEO

The defensible conclusion is that historical user interaction with a web result can contribute to Google's ranking of that query-document pair.

That does not create a reliable "increase CTR, increase rank" tactic. Google's own evidence says simplistic click prediction is inadequate, acknowledges position bias, and shows a system built from aggregated and segmented interaction data alongside many other ranking signals.

For analysis, treat clicks as evidence generated after a result is exposed to users, then evaluate them in context with query fit, result presentation, post-click usefulness, device, location, and competing results. Do not infer Navboost values or ranking causality directly from a standalone CTR change.

## Evidence

> [!NOTE]
> Court evidence supports Navboost's query-document structure, historical click/query aggregation, disclosed 13-month window, segmentation by location/device, and web-ranking role. Content Warehouse structures corroborate additional segmentation and interaction fields. The public evidence does not disclose current weights, complete scoring formulas, field semantics for every click label, or a direct mapping from Search Console CTR to Navboost.

<details>
<summary><strong>Primary sources</strong></summary>

- [DOJ PXR0356 - Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 - Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact - Navboost and user-side data](https://www.justice.gov/atr/media/1340251/dl)
- [U.S. District Court 2025 Memorandum Opinion - Navboost and Glue user-side data](https://www.govinfo.gov/content/pkg/USCOURTS-dcd-1_20-cv-03010/pdf/USCOURTS-dcd-1_20-cv-03010-3.pdf)
- [Google Content Warehouse - `QualityNavboostCrapsFeatureCrapsData`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNavboostCrapsFeatureCrapsData.html)
- [Google Content Warehouse - `QualityNavboostCrapsCrapsClickSignals`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNavboostCrapsCrapsClickSignals.html)

</details>
