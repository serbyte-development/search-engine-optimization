# Link Building

**Links contribute relevance evidence as well as link-graph evidence.** Google's disclosed ranking systems place Anchors inside query-dependent Topicality and PageRank inside broader quality evaluation.[^pxr0356][^pxr0357] The useful question is what relationship a link creates for the target page.

That makes the useful acquisition unit a **source page linking to a particular resource in a meaningful context**. A referring-domain total hides most of that relationship. Build links to pages that deserve the reference, from publishers whose readers have a reason to follow it.

## Evaluate the Page and the Reference

Google's internal anchor structures represent source quality, PageRank-related information, anchor words, surrounding text, outdegree, placement, timing, and spam information.[^anchors][^anchor-source] These are distinct properties; a domain score cannot summarize them for every link.

Use four questions to qualify an opportunity:

| Question | What to inspect | Decision |
| --- | --- | --- |
| **Why this source?** | The actual article, publisher, audience, and editorial history | Prefer a real publication or functional resource over pages created to sell placements |
| **Why this target?** | The claim, explanation, tool, or evidence the source needs | Link to the page that fulfills that reference |
| **Why this passage?** | Anchor wording and surrounding context | Make the destination's relevance clear to the reader |
| **Will the relationship last?** | Continued usefulness, maintenance, and referral activity | Favor references that belong in the source after promotion ends |

A specialist's small reference site can be a better prospect than a high-metric domain selling unrelated articles. Domain metrics can help sort candidates; the source-to-target relationship should decide where effort goes.

## Choose the Acquisition Method From the Reference Need

| Situation | Useful approach |
| --- | --- |
| A specific page would improve by citing your resource | [Link Prospecting & Outreach](./link-prospecting-and-outreach/): qualify the page and make a precise request |
| Publishers repeatedly need a statistic, explanation, dataset, or tool | [Link Earning & Linkable Assets](./link-earning-and-linkable-assets/): supply the missing reference and help those publishers find it |
| New evidence or expertise changes a story journalists cover | [Digital PR](./digital-pr/): make the finding reportable and verifiable |
| Valuable references already exist but may be broken or disappearing | [Backlink Analysis & Monitoring](./backlink-analysis-and-monitoring/): verify and repair the relationship |

Competitor backlinks help identify these situations. Inspect what was cited and why. Copying a competitor's domain list without matching the underlying reference need produces weak prospects.

## Earn Links to the Resource That Needs to Compete

A campaign can earn many links to a research asset while its commercial target barely changes. First establish which page receives the links and which queries that page should serve. Then connect related resources through useful [internal links](../on-page-seo/internal-linking/).

For example, a parts retailer might publish original failure-rate data that mechanics cite. The study should explain the measurements and link relevant component categories where they help readers act on the findings. A campaign about an unrelated viral topic provides a less direct relationship to the retailer's commercial resources.

This is a practical inference from anchor relevance and link-graph mechanisms, not a promise that authority moves between pages at a fixed rate. PageRank remains a quality input, while the published internal structures and patents do not reveal a transferable amount per link.[^pxr0357][^pagerank][^nearest-seeds]

## Read Anchors in Context

Anchor wording helps describe a destination. The surrounding passage also matters to the represented relationship.[^pxr0356][^anchors] Seek an accurate description that fits the publisher's sentence.

Google also represents anchor spam, phrase patterns, and trusted-anchor comparisons.[^spam][^anchor-stats][^trusted] A campaign built around prescribed exact-match percentages mistakes a detectable pattern for a ranking recipe.

Link attributes express another part of the relationship. Google treats `nofollow`, `sponsored`, and `ugc` as hints; its 2019 announcement does not promise ranking credit for an individual qualified link.[^nofollow]

Compensation changes the relationship. Qualify paid placements appropriately and evaluate sponsorship through its business return. Google's SpamBrain announcement describes neutralizing unnatural links, so buying placements to manufacture ranking credit introduces a different risk from earning independent editorial references.[^spambrain]

## Measure What the Campaign Actually Changed

Start with the target pages and their query populations. Record the campaign dates alongside content edits, internal-link changes, and other promotion.

Measure three distinct results:

- **Acquisition:** verified source pages, independent publishers, linked targets, context, attributes, and retention.
- **Search:** impressions, clicks, and visibility for the affected resources and query families.
- **Business:** useful referral visits, qualified leads, sales, and relationships.

A placement is directly observable. Its isolated contribution to a ranking change usually is not. Use a credible comparison when making a causal claim; [SEO experiments](../seo-analytics/seo-experiments-and-causal-evaluation/) explain the available designs.

The fastest repair opportunity is often an existing valuable reference pointing to a broken resource. Restore the resource or an equivalent successor before paying to acquire more links.

## Myths

### Domain Authority or Domain Rating is Google's authority score

**DR, DA, and similar scores describe a vendor's model.** Google separately represents PageRank, source quality, site-level signals, anchor context, and spam.[^pagerank][^quality][^anchors] Use commercial scores to sort a large list, then inspect the actual page.

### Nofollow links never count for anything

A qualified link can send relevant visitors and introduce your work to other publishers. Google's hint treatment also rules out treating the attribute as a complete explanation of Search behavior.[^nofollow] Value the observed relationship without inventing guaranteed ranking credit.

### There is a safe anchor-text percentage for backlinks

No disclosed system provides a safe quota. Anchor relevance and anchor-spam analysis coexist.[^pxr0356][^spam][^trusted] Accurate external descriptions are a better acquisition objective than manufactured ratios.

For the underlying systems, see [Topicality](../how-google-search-works/ranking/topicality/), [Quality](../how-google-search-works/ranking/quality/), and [SEO Authority](../seo-fundamentals/authority/).

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025.
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^anchor-source]: [Google Content Warehouse: AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html).
[^pagerank]: [Google Content Warehouse: GDocumentBase](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GDocumentBase.html).
[^nearest-seeds]: [Google patent US9165040B1: Producing a ranking for pages using distances in a web-link graph](https://patents.google.com/patent/US9165040B1/en).
[^spam]: [Google Content Warehouse: IndexingDocjoinerAnchorSpamInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorSpamInfo.html).
[^anchor-stats]: [Google Content Warehouse: IndexingDocjoinerAnchorStatistics](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorStatistics.html).
[^trusted]: [Google Content Warehouse: IndexingDocjoinerAnchorTrustedInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorTrustedInfo.html).
[^nofollow]: [Google: Evolving nofollow, new ways to identify the nature of links](https://developers.google.com/search/blog/2019/09/evolving-nofollow-new-ways-to-identify), September 10, 2019.
[^spambrain]: [Google: December 2022 link spam update](https://developers.google.com/search/blog/2022/12/december-22-link-spam-update). Direct Search announcement of unnatural-link neutralization.
[^quality]: [Google Content Warehouse: CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
