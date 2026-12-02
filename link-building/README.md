# Link Building

Link building is the process of acquiring and maintaining external links to a site's resources.

External links can carry several kinds of evidence at once. Anchor text and source context can describe the destination. The web link graph contributes to PageRank and Google's broader quality systems. The source page, relationship, spam state, and other properties can also affect how Google represents the link.[^pxr0356][^pxr0357][^anchors][^anchor-source]

[SEO Authority](../seo-fundamentals/authority/) explains link-derived and source-level authority.

## The Four Link Building Workflows

| Area | Reader job |
| --- | --- |
| **[Link Prospecting & Outreach](./link-prospecting-and-outreach/)** | Find plausible linking opportunities, qualify them, make relevant requests, and track placements. |
| **[Link Earning & Linkable Assets](./link-earning-and-linkable-assets/)** | Create or expose resources that other publishers independently choose to reference. |
| **[Digital PR](./digital-pr/)** | Turn newsworthy data, expertise, events, or stories into earned media coverage, mentions, and links. |
| **[Backlink Analysis & Monitoring](./backlink-analysis-and-monitoring/)** | Understand the existing backlink graph, measure acquisition, detect meaningful losses, reclaim value, and diagnose risk. |

## Links Carry Relevance and Graph Evidence

Google engineer Hyung-Jin Kim described **Anchors, Body, and Clicks** as fundamental components of query-dependent Topicality. In that model, an anchor is evidence from a source page pointing to a target document.[^pxr0356] An earlier internal Google presentation summarized anchors as what the web says about a document.[^life-click]

PageRank represents a separate graph mechanism. Kim described PageRank as one input to Google's Quality system, and Pandu Nayak independently said PageRank remains a factor in page-quality signals.[^pxr0356][^pxr0357]

Google's internal `GDocumentBase` documentation identifies `PagerankNS`, PageRank-NearestSeeds, as the production PageRank value.[^pagerank] A Google patent separately documents a compatible link-graph system based on distance from high-quality seed pages.[^nearest-seeds] The exact production formula, seed set, refresh cadence, and weight remain undisclosed.

A backlink count measures observed relationships whose ranking value can vary.

## Link Value Is Multi-Dimensional

Google's internal anchor structures preserve many dimensions of a link relationship.

`AnchorsAnchor` and `AnchorsAnchorSource` represent concepts including:[^anchors][^anchor-source]

- anchor words and surrounding context
- source page and source site information
- source PageRank and related quality information
- source outdegree
- high-, medium-, and low-quality source classifications
- spam-related information
- same-domain or locality relationships
- PageRank-related link weight
- first-seen and update timing
- link order and source-document position
- repeated or parallel links

Evaluate each link opportunity:

1. **Source quality:** Is this a credible editorial, informational, or functional resource?
2. **Relevance and fit:** Does the target satisfy a specific reader need, and does the source passage make that relationship clear?
3. **Editorial independence:** Can the publisher freely decide whether and how to link?
4. **Spam risk:** Does the placement show manufactured, automated, network, or anchor-manipulation patterns?
5. **Referral value:** Could it produce useful visits, customers, citations, recognition, or partnerships?
6. **Durability:** Is the link likely to remain useful on the source page?

Google exposes no equivalent public link-quality score.

## Use Domain Metrics as Triage Proxies

Commercial metrics such as Ahrefs Domain Rating, Moz Domain Authority, and Semrush Authority Score can help sort large prospect sets and compare backlink profiles within the same tool.

These metrics reflect each provider's crawl data and scoring model. Use them to prioritize review of the source page, relationship, and target. Google's systems separately represent PageRank, source-page quality, link context, spam, and site-level authority information.[^pagerank][^anchors][^quality]

Estimated organic traffic on a linking page can indicate referral potential and help prioritize investigation. Current evidence establishes no Google link-weight multiplier based on third-party traffic estimates.

## Anchor Text Describes the Target

Google stores anchor words and nearby context, and court-released evidence places Anchors inside Topicality.[^pxr0356][^anchors]

External anchor text is usually controlled by the linking publisher. The defensible acquisition goal is an accurate, natural description of the destination that fits the source context.

Internal Google structures also expose anchor-spam, trusted-anchor, phrase-pattern, and changing-anchor information.[^spam][^anchor-stats][^trusted]

Those systems establish that Google can evaluate link and anchor patterns. They expose no safe exact-match percentage, branded-anchor quota, or publisher-reproducible spam threshold.

## Link Placement and Context Can Matter Without a Public Multiplier

Google's historical Reasonable Surfer patent models link features including placement, anchor wording, surrounding words, visual prominence, source-page context, and same-domain relationships.[^reasonable-surfer] Current internal anchor data independently preserves source context and position information.[^anchors]

These sources support evaluating a link in its actual page context. They establish no fixed body-versus-footer multiplier or single placement rule.

A useful external link belongs where it makes sense for the source resource and its readers.

## Relationship Attributes Describe the Link

Google introduced `sponsored` and `ugc` in 2019 and changed `nofollow` so these attributes act as hints about how links should be considered for Search.[^nofollow]

| Relationship | Appropriate interpretation |
| --- | --- |
| **Ordinary editorial link** | A publisher independently chooses to reference the destination. |
| **Sponsored or paid relationship** | Compensation influenced the placement; qualify the relationship appropriately. |
| **User-generated link** | The link comes from user-submitted content where `ugc` can describe the relationship. |
| **Other qualified relationship** | `nofollow` can identify a link whose relationship the publisher wants to qualify. |

A followed link carries no guaranteed ranking credit. Qualified links can still have discovery, referral, reputation, and business value.

## Separate Legitimate Relationships From Manufactured Ranking Credit

Google's internal systems expose anchor-spam classification, penalties, trusted-anchor comparison, redundant-anchor handling, and backlink-related spam information.[^spam][^anchor-stats][^trusted] Google has also publicly described SpamBrain systems that can neutralize unnatural links.[^spambrain]

Google's link-spam policy identifies manipulative patterns including buying or selling links for ranking purposes, excessive exchanges, automated link creation, low-quality directory or bookmark links, optimized links in distributed content, and other schemes intended to manipulate rankings.[^link-spam]

Business relationships can create legitimate links. Sponsorships, partnerships, advertising, associations, contributions, and events can have real value. Describe compensated relationships accurately and keep the business objective separate from attempts to manufacture ranking credit.

## Choose the Workflow That Matches the Opportunity

### Link Prospecting & Outreach

Use direct outreach when a specific publisher has a reason to reference the target.

Common prospect sources include:

- pages linking to comparable or competing resources
- broken references where the target is a legitimate replacement
- resource pages and curated references
- unlinked mentions where a link improves attribution or navigation
- publishers covering related research or topics
- partners, associations, and existing relationships
- legitimate industry directories
- guest or expert contributions with a real editorial purpose

Competitor backlink analysis generates leads. A competitor link shows that a relationship has existed; the current source page and target fit still require review.

### [Link Earning & Linkable Assets](./link-earning-and-linkable-assets/)

Some resources attract links because they satisfy a recurring reference need.

Examples can include:

- proprietary datasets and original studies
- experiments and surveys
- calculators, tools, and templates
- reference databases and statistics resources
- technical documentation
- original maps, imagery, and visualizations
- useful interactive resources
- primary research and public evidence

Use [SEO Content](../seo-content/) to plan, produce, and maintain resources worth citing.

### [Digital PR](./digital-pr/)

Digital PR uses media relationships and newsworthiness to earn coverage. Data-led campaigns, expert commentary, reactive responses, events, and original stories can generate linked and unlinked media mentions. Research journalists, validate the story and its methodology, time the pitch, and measure coverage. Broader goals can include awareness, reputation, and journalist relationships.

Track links and mentions separately. A brand mention has no established PageRank or anchor relationship unless it includes a hyperlink.

### [Backlink Analysis & Monitoring](./backlink-analysis-and-monitoring/)

Typical work includes:

- auditing referring pages and domains
- measuring campaign acquisition
- identifying meaningful lost links
- reclaiming links after URL changes or broken targets
- monitoring important placements
- finding linked pages that now redirect or fail
- reviewing suspicious acquisition histories
- using competitor profiles to understand external relationship patterns

Use [Technical SEO](../technical-seo/) to repair broken targets, redirects, canonicals, status codes, and indexing problems.

## Measure Acquisition and Outcomes Separately

Record the backlink, search, referral, and business baseline before each campaign. Compare verified placements and downstream outcomes with that baseline to improve future acquisition.

### Acquisition output

Track:

- qualified prospects
- outreach and responses
- earned placements
- live links
- unique referring pages and domains
- target URLs
- anchor and surrounding context
- relationship qualification
- campaign source
- retained and lost placements

Backlinks and referring domains are inventory measurements. Google's disclosed link systems provide no basis for treating each as an equal authority unit.

### Search outcome

For targeted resources and query sets, measure:

- impressions and clicks
- ranking distributions
- organic traffic
- query breadth
- conversions

Link attribution is difficult because content, competitors, internal links, demand, algorithms, and other external links change concurrently.

### Referral and business outcome

Also measure:

- referral visits
- assisted conversions
- leads or revenue
- subscriber growth
- partnerships and relationships
- brand or media outcomes where relevant

A link can create useful business value even when its isolated ranking contribution remains unmeasurable.

## Related SEO Practices

Use [Information Architecture](../seo-fundamentals/information-architecture/) to decide which resources should exist and [Internal Linking](../on-page-seo/internal-linking/) to connect them. For deeper ranking-system context, see [How Google Search Works](../how-google-search-works/).

Connect link acquisition to your broader [SEO Strategy](../seo-strategy/), focusing on the topics and resources you want to strengthen. [Local SEO](../local-seo/) covers local citations, NAP consistency, and local relationships; [AI SEO](../ai-seo/) covers citations in generative answers.

## Avoid Link-Building Formulas

Google's disclosed systems provide no publisher formula for:

- an exact PageRank amount transferred by one link
- a referring-domain count needed to outrank a competitor
- a fixed number of links to build each month
- a safe link-velocity curve
- a universal freshness bonus for new backlinks
- a rule that only the first link from a domain matters
- a rule that every link must come from an exact topical niche

The evidence also provides no minimum DR or DA, linking-page traffic threshold, or fixed placement multiplier.

## Myths

### Domain Authority or Domain Rating is Google's authority score

Commercial authority metrics are proprietary estimates. Google's PageRank, Q*, `siteAuthority`, source quality, anchor context, spam information, and the ranking value of a specific link remain separate from those estimates.[^pagerank][^quality][^anchors]

### Nofollow links never count for anything

Google treats `nofollow`, `sponsored`, and `ugc` as hints.[^nofollow] Qualified links can also create referral, discovery, reputation, and business value. Google exposes no formula for when a particular qualified link contributes to ranking.

### There is a safe anchor-text percentage for backlinks

Google represents anchor relevance, context, phrase patterns, spam, trusted anchors, and changing-anchor statistics.[^pxr0356][^anchors][^spam][^anchor-stats][^trusted] These systems expose no safe percentage for exact-match, branded, partial-match, naked-URL, or generic anchors.

## Evidence and Interpretation

Court-released interviews identify ranking inputs; Content Warehouse artifacts describe internal data structures. Patents describe possible mechanisms, and public announcements establish relationship qualification and link-spam neutralization. Exact current weights remain undisclosed. The opportunity-evaluation framework is a practical synthesis of this evidence and practitioner workflows.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025.
[^life-click]: [DOJ UPX0004: Life of a Click](https://www.justice.gov/atr/media/1322476/dl).
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^anchor-source]: [Google Content Warehouse: AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html).
[^pagerank]: [Google Content Warehouse: GDocumentBase](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GDocumentBase.html).
[^quality]: [Google Content Warehouse: CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
[^spam]: [Google Content Warehouse: IndexingDocjoinerAnchorSpamInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorSpamInfo.html).
[^anchor-stats]: [Google Content Warehouse: IndexingDocjoinerAnchorStatistics](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorStatistics.html).
[^trusted]: [Google Content Warehouse: IndexingDocjoinerAnchorTrustedInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerAnchorTrustedInfo.html).
[^reasonable-surfer]: [Google patent US8117209B1: Ranking documents based on user behavior and/or feature data](https://patents.google.com/patent/US8117209B1/en).
[^nearest-seeds]: [Google patent US9165040B1: Producing a ranking for pages using distances in a web-link graph](https://patents.google.com/patent/US9165040B1/en).
[^nofollow]: [Google: Evolving nofollow, new ways to identify the nature of links](https://developers.google.com/search/blog/2019/09/evolving-nofollow-new-ways-to-identify), September 10, 2019.
[^spambrain]: [Google: December 2022 link spam update](https://developers.google.com/search/blog/2022/12/december-22-link-spam-update).
[^link-spam]: [Google Search spam policies: link spam](https://developers.google.com/search/docs/essentials/spam-policies#link-spam).
