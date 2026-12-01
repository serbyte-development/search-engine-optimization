# Backlink Analysis & Monitoring

Backlink analysis examines which websites link to your site, where those links point, and how they contribute to your SEO and business goals. Backlink monitoring tracks changes to those relationships over time.

The goal is to understand your backlink profile, identify valuable acquisition opportunities, recover lost links, and address manipulative link schemes.

Google uses links as relevance and authority evidence. Court-released interviews with Google engineers Hyung-Jin Kim and Pandu Nayak identify Anchors as a fundamental input to Topicality and PageRank as an input to Quality/Q*.[^kim][^nayak] Google's internal anchor structures also represent source quality, surrounding context, spam information, link history, and PageRank-related weights.[^anchors][^anchor-source]

A backlink audit starts with the relationships themselves. [SEO Authority](../../seo-fundamentals/authority/) explains the underlying authority mechanisms.

## Where to find backlink data

Backlink tools maintain their own views of the web. Each provider discovers, revisits, groups, and retains links differently. Two tools can report different backlink totals for the same website.

| Data source | What it helps you analyze |
| --- | --- |
| **Google Search Console** | Google's reported linking sites, linked pages, anchor text, and sampled external links to your verified property. |
| **Ahrefs, Semrush, Majestic, and other backlink indexes** | Referring URLs and domains, competitor profiles, anchor text, relationship attributes, new and lost links, and historical observations. |
| **Direct page inspection** | The actual link, its surrounding content, relationship attributes, and destination. |
| **Website analytics** | Referral traffic, engagement, leads, and conversions associated with linking sources. |

Search Console groups links by canonical URL, deduplicates relationships, and reports a sample. Its individual link tables contain up to 1,000 rows, with larger downloadable samples available. Historical links can remain in the report.[^gsc-links]

Commercial indexes also have different time windows. Semrush's fresh backlink index uses observations from the previous six months. Majestic maintains separate Fresh and Historic indexes.[^semrush][^majestic]

Choose one consistent data source, scope, and filter set for recurring reports. Use other providers to discover links or investigate discrepancies. Preserve the original URLs and observation dates when combining exports.

## How to analyze a backlink profile

Start with an inventory of source pages and target pages. Evaluate the source passage, the reason for the link, and the value of the relationship.

| Dimension | What to inspect |
| --- | --- |
| **Referring pages** | Individual source URLs, article content, publication type, and actual link placement. |
| **Referring domains** | Distinct websites and the relationships behind recurring links. |
| **Target pages** | Which resources receive links and whether their destinations still serve the original reference. |
| **Anchor text** | The wording and nearby context describing each destination. |
| **Relationship attributes** | Editorial links, `nofollow`, `sponsored`, and `ugc`. |
| **Acquisition history** | When the link was observed, how it was acquired, and whether it remains available. |
| **Referral value** | Relevant visits, useful citations, leads, and business relationships. |

### Count meaningful relationships

A sitewide footer link can appear on thousands of URLs. A syndicated article can appear on dozens of domains. Preserve raw backlink counts, unique referring domains, and distinct editorial placements separately.

Google's internal `AnchorsAnchor` structure represents parallel links and PageRank-related weights. Its `IndexingDocjoinerAnchorStatistics` structure also includes counters for dropped redundant anchors and forwarded anchors.[^anchors][^anchor-stats] These structures support a more useful audit model than treating every observed link as an equal unit.

Domain Rating, Domain Authority, and other commercial scores help prioritize large inventories. Review the individual source page before deciding a relationship is valuable or harmful. A niche publication with a modest domain score can provide a highly relevant reference and qualified referral traffic.

### Compare your profile with competitors

Select competing pages that rank for the queries you want to target. Compare the resources and references supporting those pages:

- Which pages attract the most relevant external citations?
- Which publishers, communities, and organizations refer to several competitors?
- What assets, studies, tools, or expertise have earned those references?
- Where does your site lack comparable resources or genuine relationships?

Compare similar page types and search opportunities. A national publisher's total referring-domain count offers little practical direction for a local service page.

Use the resulting opportunities in [Link Prospecting & Outreach](../link-prospecting-and-outreach/) and [Link Earning & Linkable Assets](../link-earning-and-linkable-assets/).

## Monitor new and lost backlinks

Record the date a provider first discovered a link separately from the actual publication or placement date. A newly reported link may have existed for months. Google itself represents this distinction through `firstseenDate` and `firstseenNearCreation` in its internal anchor data.[^anchors]

Web resources also disappear. Pew Research Center's 2024 study of approximately one million sampled webpages from 2013 through 2023 found that about one quarter were inaccessible by October 2023.[^web-decay] Monitoring helps preserve the valuable relationships affected by these changes.

When a tool reports a lost link, inspect the live source and the target. Ahrefs documents several lost-link reasons, including link removal, source-page errors, redirects, canonical changes, and exclusion from its index.[^lost-reasons]

| Finding | Response |
| --- | --- |
| The link still exists and the destination works | Keep the relationship in your inventory and recheck the provider's reporting. |
| The source page temporarily fails or blocks the crawler | Retry later or inspect it through another available source. |
| The publisher removed the link or replaced the reference | Determine why and whether your resource still deserves the citation. |
| The source page redirects or changes canonical URL | Inspect the surviving page and verify whether it retains the reference. |
| The linked destination is broken | Restore the resource or redirect to its relevant replacement. |
| The link's wording or relationship attributes changed | Record the change and review its context. |

Monitor important placements after site migrations, major content updates, and campaign launches. Set a regular review cadence according to the value of the resources and the volume of new links.

Prioritize links that refer to important landing pages, original research, useful assets, or established business relationships. Large changes in backlink totals can also result from repeated sitewide links, syndication, or changes in a provider's index.

## Reclaim valuable links

Link reclamation restores a useful external relationship that has been lost, broken, or displaced.

Start with backlinks that point to unavailable pages on your own website. These are often the easiest problems to fix because you control the destination.

1. Identify linked URLs returning errors or redirecting incorrectly.
2. Inspect the original source page and the material it cited.
3. Restore the missing resource or redirect its old URL to an equivalent replacement.
4. Verify the destination's response, canonical URL, and content.
5. Contact the publisher when an updated link or restored reference would materially improve the source page.

Google's internal anchor records include original target URLs and forwarded-anchor counts.[^anchors][^anchor-stats] Preserve useful references during URL changes. See [Redirects and Status Codes](../../technical-seo/redirects-and-status-codes/) and [Canonicalization](../../technical-seo/canonicalization/) for implementation.

Google's URL Inspection API can help diagnose your own linked destinations using fields such as `googleCanonical`, `userCanonical`, `lastCrawlTime`, and `pageFetchState`.[^inspection]

### Worked example: Lost links after a migration

Suppose a redesign produces a report of 300 lost backlinks.

| Investigation result | Action |
| --- | --- |
| 260 source pages could not be crawled by the tool | Recheck their availability and actual links before classifying them as losses. |
| 30 links point to an accidentally deleted guide | Restore the guide or redirect to an equivalent resource. |
| 10 publishers removed their references | Review each relationship and pursue the placements that are worth recovering. |

The broken guide deserves immediate attention because 30 existing links point to it. Verify that the restored destination still supports those citations, then monitor search and referral performance.

## How to handle spam and toxic backlinks

Most sites accumulate unsolicited links from scrapers, spam sites, automated pages, and low-quality directories. Their appearance in a backlink report alone is insufficient reason to remove or disavow them.

Google has systems that detect and neutralize manipulative links. Gary Illyes described Penguin's shift toward granular link devaluation in 2016. Google's December 2022 link-spam update also described SpamBrain's ability to detect sites buying links and sites used to pass outgoing links.[^penguin][^spambrain]

Internal anchor-spam structures represent phrase frequencies, spam classifications, discovery patterns, and trusted-anchor comparisons.[^anchor-spam] A third-party toxicity score is a vendor's assessment of risk. It cannot identify a Google penalty.

Investigate suspicious links when the acquisition history indicates a real problem:

- Purchased ranking-credit placements or large-scale link schemes.
- A former agency's documented manipulative campaigns.
- Networks created to manufacture references.
- An unnatural-links manual action in Search Console.

Inspect the acquisition history and source relationships before taking action. Check the Search Console Manual Actions report when diagnosing a suspected manual penalty.[^manual-actions]

### When to disavow backlinks

Reserve Google's disavow tool for substantial manipulative link histories associated with an existing or credible risk of a link-related manual action. Attempt to remove or appropriately qualify links you control or commissioned.

Experiments illustrate the risk of indiscriminate disavowal. In 2021, Ahrefs disavowed 3,476 links to three articles and observed visibility declines followed by partial recovery after reversal. A 2024 Ahrefs test disavowed 129 URLs classified as toxic by a commercial tool and observed a 7.1% decline in clicks, with little overall change in estimated visibility.[^disavow-test][^toxic-test] Both tests lacked untreated controls. Routine toxicity-based cleanup has no demonstrated benefit in these experiments.

If disavowal is warranted, review the existing file before uploading changes. The tool replaces the previous list on upload, accepts URL or domain entries, and processes the changes as Google recrawls affected pages.[^disavow-tool] Keep a record of the evidence, prior file, revised entries, and reason for the change.

## Measure backlink performance

Backlink monitoring should inform acquisition and maintenance decisions. Keep a baseline and record material changes over time.

| Measurement | What it tells you |
| --- | --- |
| New referring pages and domains | Observed acquisition and discovery. |
| Retained and lost placements | Durability of external relationships. |
| Recovered links and repaired destinations | Value preserved through reclamation. |
| Target-page impressions, clicks, and rankings | Search performance of the linked resources. |
| Referral visits and conversions | Direct business value from linking sources. |

Group acquisitions by campaign, target, and editorial origin. Record other changes to the same resources when measuring SEO outcomes, including content revisions, internal linking, migrations, and shifts in demand.

Judge acquisition campaigns by the relevant relationships they build and the outcomes those relationships support. Use backlink analysis to decide where to acquire, preserve, recover, or stop investing.

[^kim]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^nayak]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025.
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^anchor-source]: [Google Content Warehouse: AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html).
[^anchor-stats]: [Google Content Warehouse: IndexingDocjoinerAnchorStatistics](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorStatistics.html).
[^gsc-links]: [Search Console: Links report](https://support.google.com/webmasters/answer/9049606), report behavior and exports.
[^semrush]: [Semrush: How are backlinks updated?](https://www.semrush.com/kb/77-how-are-backlinks-updated).
[^majestic]: [Majestic: FAQs](https://majestic.com/help/faq) and [Backlink History API](https://developer-support.majestic.com/api/commands/get-back-links-history.shtml).
[^web-decay]: Pew Research Center, [When Online Content Disappears](https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/), May 17, 2024.
[^lost-reasons]: [Ahrefs: Understanding link lost reasons](https://help.ahrefs.com/en/articles/920461-understanding-link-lost-reasons).
[^inspection]: [Google Search Console API: UrlInspectionResult](https://developers.google.com/webmaster-tools/v1/urlInspection.index/UrlInspectionResult).
[^penguin]: [Search Engine Journal: Interview with Google's Gary Illyes on Penguin](https://www.searchenginejournal.com/penguin-questions-concerns-cleared-interview-googles-gary-illyes/177424/), November 2016.
[^spambrain]: [Google: December 2022 link spam update](https://developers.google.com/search/blog/2022/12/december-22-link-spam-update), December 14, 2022.
[^anchor-spam]: [Google Content Warehouse: IndexingDocjoinerAnchorSpamInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorSpamInfo.html).
[^manual-actions]: [Search Console: Manual Actions report](https://support.google.com/webmasters/answer/9044175).
[^disavow-test]: Patrick Stox, [Ahrefs: What Happens When You Disavow Links?](https://ahrefs.com/blog/impact-of-links/), 2021.
[^toxic-test]: [Ahrefs: Toxic Backlink Disavowal Experiment](https://ahrefs.com/blog/toxic-backlink-disavowal/), 2024.
[^disavow-tool]: [Search Console: Disavow links to your site](https://support.google.com/webmasters/answer/2648487), tool behavior and usage.
