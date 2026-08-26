# Google PageRank

PageRank is a link-graph signal inside Google's broader **[Quality / Q*](../)** ranking system. Modern court-released evidence shows that Google still uses PageRank, while internal Content Warehouse documentation identifies **PageRank-NearestSeeds** as the production PageRank value.

PageRank is one input to Quality. Q*, `siteAuthority`, and public domain-authority metrics are separate concepts.

## Where PageRank Fits

Two 2025 Google engineer interviews establish PageRank's current ranking role.

Hyung-Jin Kim described PageRank as a single signal related to **distance from a known good source** and said Google uses it as an input to the Quality score. Pandu Nayak independently said PageRank remains one of the factors that goes into quality signals for pages.

```mermaid
flowchart LR
    L[Web link graph] --> PR[PageRank]
    PR --> Q[Quality / Q*]
    O[Other page and site quality signals] --> Q
    Q --> F[Final IR contribution]
```

This places PageRank beneath **[Google Ranking > Quality](../)**. Broader SEO concepts around link-derived and source-level authority belong in **[SEO Authority](../../../../seo-fundamentals/authority/)**.

## Google's Production PageRank Uses NearestSeeds

Google's Content Warehouse documentation distinguishes two PageRank fields in `GDocumentBase`:

| Field | Internal documentation |
| --- | --- |
| `Pagerank` | Long deprecated and no longer maintained |
| `PagerankNS` | PageRank-NearestSeeds, calculated with the NearestSeeds method, identified as the production PageRank value teams should use |

This directly establishes a production **PageRank-NearestSeeds** document score. Kim's separate description of PageRank as distance from a known good source strongly corroborates the seed-distance interpretation.

The disclosed evidence does not reveal Google's seed set, exact current formula, score scale, update cadence, or ranking weight.

## Original Published PageRank and Current Production PageRank

Brin and Page's 1998 Google paper described PageRank as a recursive calculation over the web link graph. Links from pages with higher PageRank carried more weight, and contributions were normalized by the source page's outgoing links. The resulting score represented citation importance and helped prioritize search results.

That paper establishes PageRank's original link-graph model. Google's current production formula remains undisclosed.

The distinction is explicit in Google's internal documentation: the older `Pagerank` field is deprecated in favor of `PagerankNS`. Current PageRank should therefore be treated as an evolved production signal rather than assumed to be the unchanged 1998 algorithm.

## What NearestSeeds Evidence Establishes

Google patent US9165040B1 describes a PageRank variation that ranks pages from their shortest distances to selected high-quality seed pages in the web link graph. Link lengths can depend on properties such as source-page outdegree, and ranking scores are derived from computed seed distances.

The patent is technically consistent with both `PagerankNS` and Kim's known-good-source description. Production equivalence to the patent's exact equations, seed-selection process, and described embodiments remains unproven.

## What the Evidence Supports

- **PageRank remains active in Google Search ranking.**
- **PageRank feeds Google's broader Quality system as one input.**
- **Google documents `PagerankNS` as its production PageRank value.**
- **The production signal is PageRank-NearestSeeds and relates to distance from known good sources.**
- **The exact production formula and weight remain undisclosed.**

## Evidence

> [!NOTE]
> Court-released engineer interviews directly establish current PageRank use and its relationship to Quality. Content Warehouse documentation directly identifies the production PageRank field and NearestSeeds method. Historical research and the Google patent explain compatible link-graph mechanisms. Exact current implementation remains undisclosed.

<details>
<summary><strong>Primary evidence</strong></summary>

- [DOJ PXR0356: Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357: Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse: GDocumentBase (`PagerankNS`)](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GDocumentBase.html)
- [Google Patent US9165040B1: Producing a ranking for pages using distances in a web-link graph](https://patents.google.com/patent/US9165040B1/en)
- [Brin and Page: The Anatomy of a Large-Scale Hypertextual Web Search Engine](https://archives.iw3c2.org/www7/proceedings/1921/com1921.htm)

</details>
