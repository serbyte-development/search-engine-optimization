# Backlink Analysis & Monitoring

Backlink analysis examines where your backlinks come from, where they point, and how they contribute to SEO and business goals. Backlink monitoring tracks changes over time. Use both to find new link opportunities, recover lost links, and address manipulative link schemes.

Google uses links as relevance and authority evidence. Court-released interviews with Google engineers Hyung-Jin Kim and Pandu Nayak identify Anchors as a fundamental input to Topicality and PageRank as an input to Quality/Q*.[^kim][^nayak] Google's internal anchor structures also represent source quality, surrounding context, spam information, link history, and PageRank-related weights.[^anchors][^anchor-source]

[SEO Authority](../../seo-fundamentals/authority/) explains how links contribute to authority.

## Where to find backlink data

Backlink tools report different totals because each provider discovers, revisits, groups, and retains links differently.

| Data source | What it helps you analyze |
| --- | --- |
| **Google Search Console** | Google's reported linking sites, linked pages, anchor text, and sampled external links to your verified property. |
| **Ahrefs, Semrush, Majestic, and other backlink indexes** | Referring URLs and domains, competitor profiles, anchor text, relationship attributes, new and lost links, and historical observations. |
| **Direct page inspection** | The actual link, its surrounding content, relationship attributes, and destination. |
| **Website analytics** | Referral traffic, engagement, leads, and conversions associated with linking sources. |

Search Console groups links by canonical URL, removes duplicates, and reports a sample that can include historical links. Each link table contains up to 1,000 rows. Larger samples are available for download.[^gsc-links]

Semrush's fresh backlink index uses observations from the previous six months. Majestic maintains separate Fresh and Historic indexes.[^semrush][^majestic]

Use the same data source, scope, and filters for recurring reports. Use other providers to discover links or investigate discrepancies. Keep the original URLs and observation dates when combining exports.

## How to analyze a backlink profile

Start with total backlinks, unique referring domains, and the pages that receive the most links. Then inspect individual links to understand why each publisher chose the destination.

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

Google's internal `AnchorsAnchor` structure represents parallel links and PageRank-related weights. Its `IndexingDocjoinerAnchorStatistics` structure counts dropped redundant anchors and forwarded anchors.[^anchors][^anchor-stats] Raw backlink counts alone cannot measure the ranking value of those links.

Domain Rating, Domain Authority, and other commercial scores help prioritize large inventories. Review the individual source page before deciding a relationship is valuable or harmful. A niche publication with a modest domain score can provide a highly relevant reference and qualified referral traffic.

### Compare your profile with competitors

Choose competing pages that rank for your target queries. Compare their resources and backlinks:

- Which pages attract the most relevant external citations?
- Which publishers, communities, and organizations refer to several competitors?
- What assets, studies, tools, or expertise have earned those references?
- Which comparable resources or relationships does your site lack?

Compare similar page types and search opportunities. A national publisher's total referring-domain count offers little practical direction for a local service page.

Use [Link Prospecting & Outreach](../link-prospecting-and-outreach/) to contact relevant publishers and [Link Earning & Linkable Assets](../link-earning-and-linkable-assets/) to develop resources worth citing.

## Monitor new and lost backlinks

Record the provider's discovery date separately from the actual placement date. A newly reported link may have existed for months. Google's internal anchor data represents this distinction through `firstseenDate` and `firstseenNearCreation`.[^anchors]

Pew Research Center's 2024 study of approximately one million sampled webpages from 2013 through 2023 found that about one quarter were inaccessible by October 2023.[^web-decay]

When a tool reports a lost link, inspect the live source and the target. Ahrefs documents several lost-link reasons, including link removal, source-page errors, redirects, canonical changes, and exclusion from its index.[^lost-reasons]

| Finding | Response |
| --- | --- |
| The link still exists and the destination works | Keep the relationship in your inventory and recheck the provider's reporting. |
| The source page temporarily fails or blocks the crawler | Retry later or inspect it through another available source. |
| The publisher removed the link or replaced the reference | Determine why and whether your resource still deserves the citation. |
| The source page redirects or changes canonical URL | Inspect the surviving page and verify whether it retains the reference. |
| The linked destination is broken | Restore the resource or redirect to its relevant replacement. |
| The link's wording or relationship attributes changed | Record the change and review its context. |

Regularly review links to important landing pages, original research, and useful assets, along with links from established business relationships. Check them after migrations, major content updates, and campaign launches. Adjust review frequency to the value of the linked resources and the volume of new links. Investigate large changes in totals for sitewide links, syndication, or changes in the provider's index.

## Reclaim valuable links

Link reclamation restores a useful external relationship that has been lost, broken, or displaced.

Start with broken destinations on your own site, where you control the fix.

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

Most sites accumulate unsolicited links from scrapers, spam sites, automated pages, and low-quality directories. Leave unsolicited spam links alone unless an investigation establishes a reason to act.

Google has systems that detect and neutralize manipulative links. Gary Illyes described Penguin's shift toward granular link devaluation in 2016. Google's December 2022 link-spam update also described SpamBrain's ability to detect sites buying links and sites used to pass outgoing links.[^penguin][^spambrain]

Internal anchor-spam structures represent phrase frequencies, spam classifications, discovery patterns, and trusted-anchor comparisons.[^anchor-spam] A third-party toxicity score is a vendor's assessment of risk. It cannot identify a Google penalty.

Investigate suspicious links when there is evidence of:

- Purchased ranking-credit placements or large-scale link schemes.
- A former agency's documented manipulative campaigns.
- Networks created to manufacture references.
- An unnatural-links manual action in Search Console.

Review the acquisition history and source pages before taking action. Check the Search Console Manual Actions report for suspected manual penalties.[^manual-actions]

### When to disavow backlinks

Reserve Google's disavow tool for substantial manipulative link activity associated with a manual action or a credible risk of one. Try to remove or appropriately qualify links you control or commissioned.

In 2021, Ahrefs disavowed 3,476 links to three articles and observed visibility declines followed by partial recovery after reversal. A 2024 Ahrefs test disavowed 129 URLs classified as toxic by a commercial tool and observed a 7.1% decline in clicks, with little overall change in estimated visibility.[^disavow-test][^toxic-test] Both tests lacked untreated controls and demonstrated no benefit from routine toxicity-based cleanup.

Review any existing disavow file before uploading changes. The tool replaces the previous list, accepts URL or domain entries, and processes changes as Google recrawls affected pages.[^disavow-tool] Keep the evidence, prior file, revised entries, and reason for each change.

## Measure backlink performance

Record a baseline before each campaign and track these measurements over time:

| Measurement | What it tells you |
| --- | --- |
| New referring pages and domains | Observed acquisition and discovery. |
| Retained and lost placements | Durability of external relationships. |
| Recovered links and repaired destinations | Value preserved through reclamation. |
| Target-page impressions, clicks, and rankings | Search performance of the linked resources. |
| Referral visits and conversions | Direct business value from linking sources. |

Group acquisitions by campaign, target, and editorial origin. Record other changes to the same resources when measuring SEO outcomes, including content revisions, internal linking, migrations, and shifts in demand.

## Myths

### Toxic backlinks require regular disavowal

Leave unsolicited spam links alone. Google has systems for neutralizing manipulative links, and vendor toxicity scores cannot establish a Google penalty. Reserve disavowal for substantial manipulative link activity associated with a manual action or a credible risk of one.[^penguin][^spambrain][^toxic-test][^disavow-tool]

### Search Console shows every backlink Google counts

Search Console reports a sample of known links, including some historical links. A link's inclusion or absence in that report cannot establish its ranking contribution.[^gsc-links]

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
