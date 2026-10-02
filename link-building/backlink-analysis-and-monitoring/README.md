# Backlink Analysis & Monitoring

Backlink analysis turns observations about external links into decisions: which relationships matter, which changes need action, where acquisition is working, and whether a risk is real.

**Every backlink report reflects one observer's crawl, retention, and grouping rules.** Search Console's Links report is sampled, can retain links that have disappeared, and groups data in ways that affect the counts shown. Commercial crawlers have their own coverage, retention, and reporting rules.[^gsc][^majestic]

Build a useful inventory from those observations, verify important changes on the source and destination pages, and act on the diagnosed problem. **Verify the relationship before a tool label triggers outreach, a redirect, or a disavowal.**

## Start With a Decision

Choose the question before exporting data:

| Question | Useful unit of analysis |
| --- | --- |
| Did an acquisition campaign work? | Verified placements tied to the campaign, with editorial origins and outcomes |
| Which existing links deserve attention? | Important source-to-target relationships and their current states |
| What happened after a migration? | Old and new destinations, redirect chains, source links, and verification dates |
| Where are competitors earning references? | Publisher relationships, cited assets, contexts, and plausible opportunities |
| Is there a link-related problem? | Documented link history, manual-action evidence, affected relationships, and competing explanations |

Use a total backlink count as an inventory summary. The questions above require finer units of analysis.

## Preserve the Observation Before Normalizing It

Combine relevant commercial indexes, Search Console exports, placement records, partner records, and [Digital PR](../digital-pr/) coverage logs. Record where each observation came from. Treat their union as a broader observed set whose completeness remains unknown.

Keep the raw source and target URLs before applying normalization. Grouping everything by root domain destroys information about individual articles, destinations, repeated links, and link context. Conversely, counting tracking variants as independent relationships exaggerates the inventory.

A practical record contains:

| Field | Meaning |
| --- | --- |
| Observer and export date | The tool or internal record that supplied the observation |
| Raw source URL and raw linked target | What the observer actually reported |
| Verified source URL and resolved target | Where the pages currently lead after redirects |
| First observed, last observed, last verified | Separate discovery history from direct verification |
| Anchor, surrounding context, and link attributes | What relationship the published page expresses |
| Source and target status | Live, redirected, unavailable, or otherwise unresolved |
| Campaign, asset, and editorial origin | Why the relationship exists and how it should be grouped |
| Tool change label and verified diagnosis | Keep the alert separate from the conclusion |

Document normalization rules. Preserve distinctions that may matter, including language, meaningful parameters, article editions, and different destinations. When uncertain whether two URLs are equivalent, inspect their content and behavior before merging them.

Search Console groups some link data by canonical URL and root domain; its tables and exports also have limits. The report omits nofollow qualification. Read it as its own product view and interpret totals using its documented grouping and export rules.[^gsc]

## Treat First Seen as an Observation Timestamp

**A newly discovered link can be an old link.** Majestic explicitly distinguishes when its crawler found a link from when the publisher created it. A link that falls out of a fresh index and later reappears can also look new.[^majestic]

Google's internal anchor schema similarly contains a field describing whether first-seen time is likely to be close to actual creation. This establishes that the distinction is represented internally. Google's current discovery coverage and timing rules remain undisclosed.[^anchors]

Use a known publication date, publisher confirmation, or your own earlier verification when available. Otherwise label the date “first observed.” Reserve acquisition dates for links with evidence of when the relationship was created.

## Verify a Loss Before Reclaiming It

A “lost” alert means the reporting system's observation changed. It can reflect removal, a deleted or redirected source, a changed target, a failed crawl, or data retention. **Verify high-value alerts before contacting anyone.**

Check the sequence:

1. Fetch the reported source and follow its redirects.
2. Inspect the current page, including the rendered content when necessary.
3. Find the actual hyperlink, its destination, surrounding text, and attributes.
4. Follow the destination and inspect its HTTP status, redirect chain, and content.
5. Record the time, evidence, and diagnosis. If access is blocked or the error may be transient, record an unknown state and recheck appropriately.

Then act on the failure mode:

| Verified condition | Appropriate response |
| --- | --- |
| Link is live and useful | Correct the internal record; no reclamation request is needed |
| Owned destination broke | Restore the resource or implement a relevant replacement through [Technical SEO](../../technical-seo/) |
| Source moved | Inspect the successor page and its current citation before classifying the relationship |
| Link was removed from an otherwise live article | Consider a focused request if the reference still helps readers |
| Source page was retired | Look for a genuine successor; otherwise close the record as a lost source |
| Source cannot be accessed or repeatedly returns ambiguous errors | Retain an unresolved state; avoid claiming confirmed removal |
| Link changed attributes or destination | Record the changed relationship and reassess its actual value |

A page that never contained a hyperlink belongs to unlinked-mention acquisition. [Link Prospecting & Outreach](../link-prospecting-and-outreach/) covers that request.

Redirecting every broken linked page to the homepage sacrifices context. Choose a destination that actually fulfills the old resource's purpose. If no replacement exists, a truthful removal state may be the right outcome.

## Prioritize Relationships Worth Maintaining

Verification and repair have a cost. Prioritize links according to the source and destination's importance, observed referral value, relevance, independent editorial value, and likelihood that a repair will help readers.

Useful triggers include:

- A site migration or URL change affecting resources with known external references.
- A major campaign whose strongest placements need verification.
- A valuable resource that was removed, merged, or substantially changed.
- A meaningful decline in referrals from a previously useful source.
- A reported manual action or credible evidence of a manipulative acquisition history.

Prioritize consequential repairs over low-value alert volume. Set monitoring frequency around how quickly a meaningful failure needs a response. A launch or migration may need closer review than a stable reference library.

Link decay is a normal feature of the web. Pew's 2024 study found that a substantial share of sampled pages from earlier years had become inaccessible. Its sample measures page availability; backlink retention and ranking contribution fall outside the study scope.[^pew]

## Use Competitors to Find Relationships

Competitor backlinks reveal where relationships have existed. They can expose reference needs, publications, associations, research formats, or asset types that a prospecting list missed.

Group the evidence by questions such as:

- Which pages are repeatedly cited, and for what information?
- Which publishers cover the subject independently?
- Which links arise from real partnerships, memberships, products, or local relationships?
- Which apparent advantages are repeated sitewide links or syndicated copies?
- Which references are still live, and which point to outdated or broken material?

Then assess whether your own resource has a defensible reason to earn the relationship. Treat each competitor link as evidence of a relationship with its own content, context, reputation, and business history.

**Use referring-domain counts as inventory statistics.** Google court evidence describes anchors and PageRank as inputs to broader relevance and quality systems. Public evidence provides no rule that a page needs one more referring domain than its competitor.[^kim][^nayak]

## Treat Commercial Scores as Sorting Tools

Authority, trust, and toxicity scores reflect a provider's data and model. Use them to organize investigation or compare similar observations inside the same system. Google's own judgment of a link remains undisclosed.

Google's internal anchor structures represent context, source properties, spam-related information, timing, and PageRank-related data. The field names expose represented concepts while the current formula remains undisclosed.[^anchors]

Review the actual source and relationship before rejecting a relevant publisher or escalating a risk. A low metric can describe a small or newly discovered site. A high metric can coexist with an irrelevant or manipulated placement.

## Keep Disavowal Exceptional

**Require provenance and manual-action evidence before considering disavow.** First inspect the acquisition history, actual placements, manual-action status, and whether the links form a meaningful manipulative pattern. A commercial “toxic” label by itself supplies insufficient evidence.

The disavow tool's current conditions combine a substantial problematic link set with an existing or likely manual action. Its documentation says use is unnecessary for most sites and warns that incorrect use can hurt search performance.[^disavow] In a May 2023 office-hours answer about ordinary spam backlinks, Gary Illyes advised ignoring them.[^gary]

Where a documented scheme or manual action makes intervention appropriate, retain the evidence, investigate removal where feasible, and review the exact URLs or domains proposed for disavowal. Keep the previous file and decision history. Uploading a new file replaces the existing list, so an incremental file can unintentionally discard prior entries.[^disavow]

Diagnose a traffic decline across indexing, content changes, demand, technical changes, and other plausible causes before attributing the loss to suspicious inbound links.

## Report Verified Cohorts and Unknowns

Define what each count means. Useful measures include verified new placements, independent referring publishers, useful targets reached, verified losses, recoveries, and referral outcomes.

For retention, choose a dated cohort of previously verified relationships and recheck that same cohort. For example, a hypothetical campaign starts with 40 verified linked pages. At the next review, 30 are live, 6 are confirmed lost, and 4 cannot be checked. Report all three states. The unknowns are neither confirmed retained nor confirmed lost.

Keep editorial origins separate from raw URLs. Ten copies of one syndicated article can be ten observed links and one distribution origin. Neither count establishes how Google values them.

Compare like with like: the same provider, extraction scope, filters, grouping, and observation window. If those change, annotate the break in the series. A tool migration can create an apparent acquisition spike without any publisher adding a link.

Finally, separate link outcomes from search outcomes. A campaign's placements can be verified directly. Its contribution to traffic or revenue requires a measurement design that accounts for other changes. [SEO Analytics & Measurement](../../seo-analytics/) covers that distinction.

[^gsc]: Google Search Console, [Links report product help](https://support.google.com/webmasters/answer/9049606?hl=en). Product contract checked October 2, 2026: sampled reporting, grouping, export limits, historical observations, and link-attribute limitations. Used only for reporting behavior.
[^majestic]: Majestic, [Frequently asked questions](https://majestic.com/help/faq/), especially Fresh/Historic indexes and old links marked as new. Provider explanation of its own crawler and index behavior.
[^anchors]: Google Content Warehouse, [AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html) and [AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html). Historical internal representation evidence; current weights and deployment are undisclosed.
[^pew]: Pew Research Center, [When Online Content Disappears](https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/), May 17, 2024. Availability checks of sampled webpages from 2013–2023; a specific site's backlink retention falls outside the study scope.
[^kim]: US DOJ, [PXR0356: Hyung-Jin Kim interview notes](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025, p. 1, on Anchors in Topicality and PageRank in Quality.
[^nayak]: US DOJ, [PXR0357: Pandu Nayak interview notes](https://www.justice.gov/media/1398866/dl), January 31, 2025, p. 1, on the continuing PageRank role.
[^disavow]: Google Search Console, [Disavow links tool instructions](https://support.google.com/webmasters/answer/2648487?hl=en), checked October 2, 2026. Used for the tool's eligibility, replacement behavior, and operational risks.
[^gary]: Gary Illyes, [May 2023 Google SEO office hours](https://developers.google.com/search/help/office-hours/2023/may), answer about spam backlinks. Direct public Search commentary; ordinary unsolicited spam differs from a documented link scheme.
