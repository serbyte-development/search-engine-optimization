# Backlink Analysis & Monitoring

**The fastest backlink opportunity may be a valuable link you already earned pointing to a broken page.** Before expanding acquisition, inspect important linked resources for failed destinations, irrelevant redirects, and content that no longer supports the citation.

Backlink tools supply leads for that investigation. Each index sees a different portion of the web on a different schedule. Search Console's Links report is sampled and can retain historical links; Majestic distinguishes discovery time from creation time.[^gsc][^majestic] A “new,” “lost,” or “toxic” label is an observation to investigate.

## Find the Relationships Worth Acting On

Start with the decision:

| Decision | Inspect |
| --- | --- |
| Recover existing value | Important source pages pointing to broken, moved, or substantially changed resources |
| Improve acquisition | Repeated reference needs in competitor links and successful campaigns |
| Evaluate a campaign | Verified placements, independent publishers, targets, and useful outcomes |
| Diagnose a possible link problem | Actual acquisition history, placements, manual-action status, and other causes of the performance change |

Rank the work by source relevance, target importance, observed referral value, and repairability. Fixing a broken report cited by several active industry publications is more actionable than reacting to hundreds of low-value crawler alerts.

Google's disclosed systems use anchors for relevance and PageRank as a quality input.[^kim][^nayak] That supports inspecting the **individual relationship**, not trying to match a competitor's referring-domain total.

## Verify a Lost Link Before Reclaiming It

Follow the source to the destination:

1. Open the source URL and follow its redirects.
2. Inspect the current hyperlink, including rendered content where necessary.
3. Read the passage to establish why the target was cited.
4. Follow the target's redirect chain and inspect the final content.
5. Classify the failure from the observed evidence.

| Observed state | Action |
| --- | --- |
| Link still exists and reaches the right resource | Correct the monitoring record |
| Your target broke | Restore it or an equivalent successor |
| Source moved | Inspect the successor and its current reference |
| Live article removed a still-useful citation | Consider a focused reclamation request |
| Source retired with no successor | Record the loss; avoid pointless outreach |
| Access is blocked or errors are ambiguous | Keep the state unresolved and recheck |

**Repair the reader's route.** Redirecting every broken linked page to the homepage preserves a response code while abandoning the reason the source linked. [Technical SEO](../../technical-seo/) explains redirect and status implementation; the old resource's purpose determines the appropriate destination.

## Use Competitors to Discover Demand for References

Look for patterns across the pages competitors earn links to:

- Which statistics, tools, explanations, or original documents are repeatedly cited?
- Which publications independently cover the subject?
- Which references are outdated, broken, or poorly supported?
- Which links come from real memberships, partnerships, or products?
- Which apparent volume is sitewide repetition or syndication?

Open the citing passage. If several publishers cite an obsolete industry benchmark, the opportunity may be a better benchmark and targeted distribution. A list of their domains alone misses the contribution that earned the links.

Qualify prospects through [Link Prospecting & Outreach](../link-prospecting-and-outreach/), and turn recurring reference needs into [linkable assets](../link-earning-and-linkable-assets/).

## Keep Observation Dates Honest

**First seen is not necessarily newly earned.** A crawler can discover an old link, or rediscover one after it leaves a fresh index.[^majestic] Google's internal anchor representation also distinguishes first observation from whether that observation was close to creation.[^anchors]

Use publication dates or your own earlier checks when available. Otherwise label the event “first observed.” Keep the original source and target URLs before normalization, along with observer, export date, anchor, context, attributes, resolved target, and verification date.

Domain-level grouping helps summarize a profile but can erase distinct articles and destinations. URL-level totals can inflate it with tracking variants. Preserve raw observations and group only after deciding which distinction matters.

## Treat Scores as Filters

Authority and toxicity scores are vendor models. Use them to sort a large set, then inspect the source page and relationship. A high-scoring domain can host an irrelevant placement; a small specialist publication can provide a useful reference.

Google's internal anchor structures represent source quality, context, spam information, timing, and PageRank-related data.[^anchors] Their presence supports a multidimensional assessment, but does not expose current weights.

A traffic decline also needs an indexing, relevance, competition, demand, and release-history diagnosis. Suspicious backlinks are one hypothesis only when evidence connects them to the problem.

## Keep Disavowal Exceptional

Ordinary unsolicited spam links do not justify routine disavowal. Gary Illyes advised ignoring them in a May 2023 office-hours response.[^gary]

For a documented manipulative acquisition history, inspect the actual placements and manual-action status. The disavow tool's stated conditions require a substantial problematic link set plus an existing or likely manual action; incorrect use can hurt performance.[^disavow] A vendor's “toxic” score supplies neither condition by itself.

If the evidence warrants using the tool, review the complete proposed list and retain the previous file. Uploading replaces the existing list, so submitting only new additions can discard prior entries.[^disavow]

## Report Verified Results

Use a dated cohort for retention. If 40 verified campaign links become 30 live, six confirmed lost, and four inaccessible at the next check, report those three states. Unknown does not mean lost.

Keep independent editorial origins beside raw URLs, and compare the same provider, filters, grouping, and observation window over time. A tool change can create an acquisition spike in the report without a publisher changing anything.

Finally, distinguish repaired or earned links from downstream search gains. The link's state is directly verifiable. Its isolated ranking contribution requires stronger [causal evidence](../../seo-analytics/seo-experiments-and-causal-evaluation/).

[^gsc]: Google Search Console, [Links report product help](https://support.google.com/webmasters/answer/9049606?hl=en). Product contract checked October 2, 2026: sampled reporting, grouping, export limits, historical observations, and link-attribute limitations. Used only for reporting behavior.
[^majestic]: Majestic, [Frequently asked questions](https://majestic.com/help/faq/), especially Fresh/Historic indexes and old links marked as new. Provider explanation of its own crawler and index behavior.
[^kim]: US DOJ, [PXR0356: Hyung-Jin Kim interview notes](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025, p. 1, on Anchors in Topicality and PageRank in Quality.
[^nayak]: US DOJ, [PXR0357: Pandu Nayak interview notes](https://www.justice.gov/media/1398866/dl), January 31, 2025, p. 1, on the continuing PageRank role.
[^anchors]: Google Content Warehouse, [AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html) and [AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html). Historical internal representation evidence; current weights and deployment are undisclosed.
[^gary]: Gary Illyes, [May 2023 Google SEO office hours](https://developers.google.com/search/help/office-hours/2023/may), answer about spam backlinks. Direct public Search commentary; ordinary unsolicited spam differs from a documented link scheme.
[^disavow]: Google Search Console, [Disavow links tool instructions](https://support.google.com/webmasters/answer/2648487?hl=en), checked October 2, 2026. Used for the tool's eligibility, replacement behavior, and operational risks.
