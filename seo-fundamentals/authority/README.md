# SEO Authority

Authority is evidence that a resource or source has accumulated strength, prominence, or credibility beyond what it says about itself.

For this guide, authority covers **link-derived and source-level evidence** that can make a relevant resource more competitive. It does not mean Google's entire quality system, and it is not one universal domain score.

## Authority Exists at More Than One Scope

Google's disclosed systems contain authority-related evidence at both document and site level.

| Scope | Evidence-supported interpretation |
| --- | --- |
| **Document / URL** | PageRank evaluates a document through the link graph. Leaked internal documentation identifies `PagerankNS` as Google's production PageRank value. |
| **Source / site** | Internal serving structures contain `siteAuthority` and a site's homepage PageRank, while court evidence describes Quality/Q* as largely static and largely related to the site. |
| **Link context** | Anchor text, surrounding context, source-page information, and link-quality metadata describe the relationship between a source and target. |
| **Broader quality** | Google's Quality/Q* layer contains PageRank and authority-related inputs alongside many other quality signals. Authority is therefore one part of a broader quality model. |

These scopes should not be collapsed into a single number. A page can be evaluated with source-level evidence while still having its own link-graph position, relevance, and page-level quality characteristics.

## Links Carry Relevance and Authority Evidence

A link can contribute two conceptually different kinds of information.

**Descriptive evidence** helps explain what the target is about. Google's internal anchor structures retain anchor words, nearby context, source information, and other relationship metadata. Court-released evidence separately identifies Anchors as a fundamental component of query-dependent topicality. This part of the link relationship belongs primarily to **[Relevance](../relevance/)**.

**Graph evidence** concerns the strength or importance of the relationship and the pages connected by it. The same anchor structures include source-quality classifications and PageRank-related weighting, while PageRank itself is an input to Google's broader Quality score.

This distinction matters because anchor text and PageRank answer different questions. One helps describe the target in relation to a query; the other contributes evidence about the strength or quality of the target within the web graph.

## PageRank Is Link-Graph Authority Evidence

PageRank is Google's clearest disclosed link-graph authority mechanism. The original Google research described a weighted recursive calculation over the web's link graph rather than simple backlink counting.

Recent court-released evidence shows PageRank remains active. Pandu Nayak said PageRank continues to feed page-quality signals, while Hyung-Jin Kim described it as one input to Google's broader Quality system. Content Warehouse documentation independently identifies a production PageRank value.

That is enough to establish the conceptual role here: **Google still uses link-graph evidence as one form of authority and quality evidence.** The deeper production mechanics belong under Google's ranking-quality architecture rather than in this Fundamentals page.

## Source-Level Authority Sits Within Broader Quality

Google also represents quality and authority above the individual URL level.

The Content Warehouse `CompressedQualitySignals` structure contains a `siteAuthority` field documented as being applied in Qstar, as well as separate authority promotions, unauthoritative scores, page-quality data, spam/quality classifiers, and other signals.

Court evidence points in the same direction. Kim described Q* as largely static, largely related to the site rather than the query, and connected to Google's attempt to identify authoritative sources. PageRank is only one input to that Quality layer.

This supports two conclusions:

1. Google evaluates source-level characteristics in addition to individual-page evidence.
2. Google's source-level quality system cannot be reduced to PageRank or backlinks alone.

Internal field names establish that these concepts exist. They do not reveal a public formula, universal weight, or one Google metric equivalent to common third-party authority scores.

## Third-Party Authority Metrics Are Proxies

Commercial SEO authority metrics can be useful for comparison, prospecting, and competitive analysis. They are proprietary models built from each provider's data and scoring method.

They should not be interpreted as Google's PageRank, Q*, `siteAuthority`, or a direct measurement of ranking strength. Google combines authority-related evidence with relevance, broader quality signals, interactions, learned signals, and later ranking systems. **[Google Ranking](../../how-google-search-works/ranking/)** covers that production architecture.

## Authority Does Not Replace Relevance

Authority is largely evidence about a resource or source beyond a particular query. Relevance is the relationship between a resource and the interpreted search.

A highly authoritative source can still be a poor match for a query. A highly relevant resource can still lose to candidates with stronger quality or authority evidence. Google's disclosed ranking architecture reflects this separation: query-dependent Topicality/ABC and broader Quality/Q* are distinct high-level components of ranking.

For SEO analysis, authority is therefore best treated as one competitive dimension: **how much link-derived or source-level evidence supports this resource or source, independent of whether it is the right answer for the current search.**

## Evidence

> [!NOTE]
> Court-released engineer interviews support current PageRank and Quality relationships. Content Warehouse documentation establishes internal fields and serving structures, including explicit production labeling for `PagerankNS`; it does not disclose every current weight or causal relationship. The seed-distance patent documents a compatible mechanism but does not independently prove the exact production implementation.

<details>
<summary><strong>Primary evidence</strong></summary>

- [DOJ PXR0356: Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357: Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse: GDocumentBase (`PagerankNS`)](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GDocumentBase.html)
- [Google Content Warehouse: CompressedQualitySignals (`siteAuthority`, Q* signals)](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Brin & Page: The Anatomy of a Large-Scale Hypertextual Web Search Engine](https://snap.stanford.edu/class/cs224w-readings/Brin98Anatomy.pdf)

</details>
