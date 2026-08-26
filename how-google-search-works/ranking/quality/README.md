# Google Quality and Q*

Google's ranking system includes a high-level **Quality** bucket for evaluating the quality and trustworthiness of web documents and their sources. Court-released Google evidence identifies **Q***, pronounced "Q star," as Google's measure of document quality and describes Quality as one of the high-level buckets that contributes to the final information-retrieval score.

Quality is largely independent of the current query. It combines page-level and site-level evidence, and **PageRank is one input within that broader quality system**.

## Where Quality Fits in Ranking

Hyung-Jin Kim described three high-level buckets that compose Google's Final IR score:

| Bucket | Primary relationship |
| --- | --- |
| **Topicality / ABC** | Query-dependent relevance between query and document |
| **Navboost** | Query-document interaction information |
| **Quality** | Largely query-independent page and site quality evidence |

Pandu Nayak independently described Q* as Google's measure of the quality of a document and PageRank as one of the factors feeding page-quality signals.

```mermaid
flowchart LR
    D[Retrieved document] --> T[Topicality]
    D --> N[Navboost]
    D --> Q[Quality / Q*]
    P[Page-level evidence] --> Q
    S[Site-level evidence] --> Q
    PR[PageRank] --> Q
    T --> F[Final IR]
    N --> F
    Q --> F
```

This architecture places Quality inside **[Google Ranking](../)**. It is a scoring layer applied to retrieved web documents, alongside query-dependent topicality and interaction-derived evidence.

## Quality Is Largely Query-Independent

Kim described Quality as generally static across multiple queries and usually disconnected from a specific query. He also described Q* as largely static and largely related to the site.

That does not make Quality completely query-independent. Kim gave an explicit exception: Google can incorporate query information when the search calls for a more specialized or technical source. The quality component can therefore include query-sensitive adjustments while remaining primarily based on evidence that persists across queries.

This is an important boundary between Quality and topical relevance. A document's topicality can change sharply from one query to another. Much of its quality evidence can be reused across many queries.

## Q* Has Page and Site Scope

The disclosed evidence supports both scopes at once.

Nayak defined Q* as a measure of **document quality**. Kim described Q* as **page quality**, while also saying Q is largely related to the **site**. Google's Content Warehouse structures show the same mixed scope in implementation data.

`CompressedQualitySignals` is a per-document serving structure containing both page-level and site-level quality data. Examples include:

| Internal field or signal | Documented scope / relationship |
| --- | --- |
| `pqData` / `pqDataProto` | Encoded or stripped page-level PQ signals |
| `siteAuthority` | Site-authority signal explicitly documented as applied in Qstar |
| `lowQuality` | Low-quality score explicitly documented as applied in Qstar |
| `scamness` | Web-page quality Qstar signal |
| `unauthoritativeScore` | Web-page quality Qstar signal |
| Product-review signals | Separate page and site promotion/demotion fields |
| `pandaDemotion` | Site-quality-derived demotion data stored with document quality signals |

The nested `QualityNsrPQData` structure adds URL-level and page-level quality fields, including URL-level predictions, page-level adjustments, link-derived values, and model outputs.

These structures establish that Google's quality machinery can combine evidence attached to an individual URL with evidence inherited or derived from a broader site or source. They do not disclose a complete Q* formula or the current production weight of each field.

## PageRank Is One Quality Input

PageRank has a specific relationship to Quality in the court record. Kim described PageRank as a single signal related to distance from a known good source and said it is used as an input to the Quality score. Nayak separately said PageRank continues to be one of the factors that goes into quality signals for pages.

Content Warehouse documentation independently confirms that Google maintains a production PageRank value. `GDocumentBase.PagerankNS` is documented as **PageRank-NearestSeeds**, calculated using a NearestSeeds method, and identified as the production PageRank value teams should use.

PageRank therefore contributes link-graph evidence to Quality while Q* also receives other page-level and site-level quality signals. **[Google PageRank](./pagerank/)** covers the production NearestSeeds evidence and the boundary with the original published algorithm. Link-derived authority concepts are covered separately in **[SEO Authority](../../../seo-fundamentals/authority/)**.

## Quality Is a Composite System

The evidence does not support treating Q* as one simple site score.

Three facts point toward a composite quality layer:

1. Nayak described Google's top-level signals as aggregates of lower-level raw signals.
2. Kim described PageRank as one input to Quality rather than the Quality score itself.
3. Content Warehouse exposes multiple Qstar-related page, site, authority, low-quality, scam, demotion, and experimental fields within serving structures.

Content Warehouse also contains `experimentalQstarSignal`, `experimentalQstarSiteSignal`, and `experimentalQstarDeltaSignal` fields intended for experimental Q* components. Their documentation shows that Q* development can test general, site, and delta components separately. Those experimental fields do not establish launched production behavior.

## What the Evidence Supports

The strongest supported model is:

- **Quality is a high-level Google ranking bucket** contributing to Final IR.
- **Q*** is an internal measure of document/page quality associated with trustworthiness.
- **Quality is largely static across queries**, with documented query-sensitive exceptions.
- **Quality operates across page and site scope**, rather than belonging exclusively to either level.
- **PageRank feeds Quality as one input** within a broader set of quality evidence.
- **Q* is composite**, with internal structures exposing multiple page-level, site-level, authority, demotion, and quality signals.

The disclosed evidence does not establish exact weights, a complete Q* formula, universal thresholds, or a public metric equivalent to Google's Quality score. Search Quality Rater Guidelines can describe Google's evaluation concepts, but rater criteria alone do not establish direct Q* ranking inputs.

## Evidence

> [!NOTE]
> Court-released engineer interviews directly establish Quality/Q* as ranking machinery, its largely query-independent character, mixed page/site scope, and PageRank relationship. Content Warehouse documentation corroborates the internal signal structure and explicitly labels several fields as Qstar inputs. Internal field existence alone does not establish current weight or launch status unless the documentation says so.

<details>
<summary><strong>Primary evidence</strong></summary>

- [DOJ PXR0356: Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357: Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse: CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html)
- [Google Content Warehouse: GDocumentBase (`PagerankNS`)](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GDocumentBase.html)

</details>
