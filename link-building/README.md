# Link Building

Link Building is the deliberate acquisition and stewardship of external hyperlinks from other web resources to a site's resources.

External links can carry several kinds of evidence at once. Anchor text and source context can describe the destination. The web link graph contributes to PageRank and Google's broader quality systems. The source page, relationship, spam state, and other properties can also affect how Google represents the link.[^pxr0356][^pxr0357][^anchors][^anchor-source]

[SEO Authority](../seo-fundamentals/authority/) explains what link-derived and source-level authority means. Link Building owns the publisher workflow for earning, requesting, evaluating, measuring, and maintaining external links.

## The Four Link Building Workflows

Research supports four distinct Level 2 workflows:

| Area | Reader job |
| --- | --- |
| **Link Prospecting & Outreach** | Find plausible linking opportunities, qualify them, make relevant requests, and track placements. |
| **Link Earning & Linkable Assets** | Create or expose resources that other publishers independently choose to reference. |
| **Digital PR** | Turn newsworthy data, expertise, events, or stories into earned media coverage, mentions, and links. |
| **Backlink Analysis & Monitoring** | Understand the existing backlink graph, measure acquisition, detect meaningful losses, reclaim value, and diagnose risk. |

These workflows share the same underlying link systems while using different operating loops. Prospecting and outreach asks individual publishers for a relationship. Link earning creates resources that attract references. Digital PR works through media and journalist workflows. Backlink analysis maintains and interprets the resulting external graph.

Tactics such as broken-link building, resource-page outreach, guest contributions, unlinked mentions, competitor backlink research, and link reclamation fit inside these workflows.

## Links Carry Relevance and Graph Evidence

Google engineer Hyung-Jin Kim described **Anchors, Body, and Clicks** as fundamental components of query-dependent Topicality. In that model, an anchor is evidence from a source page pointing to a target document.[^pxr0356] An earlier internal Google presentation summarized anchors as what the web says about a document.[^life-click]

PageRank answers a different question. Kim described PageRank as one input to Google's Quality system, and Pandu Nayak independently said PageRank remains a factor in page-quality signals.[^pxr0356][^pxr0357]

Google's internal `GDocumentBase` documentation identifies `PagerankNS`, PageRank-NearestSeeds, as the production PageRank value.[^pagerank] A Google patent separately documents a compatible link-graph system based on distance from high-quality seed pages.[^nearest-seeds] The exact production formula, seed set, refresh cadence, and weight remain undisclosed.

This gives external links two important conceptual roles:

| Role | What the link can contribute |
| --- | --- |
| **Descriptive relationship** | Anchor wording and surrounding source context can help describe the target in relation to a query. |
| **Graph relationship** | The source-to-target edge participates in link-graph evidence such as PageRank. |

A backlink count therefore measures observed relationships. It does not measure a fixed amount of ranking value.

## Link Value Is Multi-Dimensional

Google's internal anchor structures preserve substantially more information than a domain-level authority score.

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

For publisher analysis, evaluate a link opportunity through several questions:

1. **Source page:** Is this a real and useful resource that can reasonably cite the target?
2. **Relationship:** Why would a reader benefit from following this source-to-target connection?
3. **Relevance:** Does the source passage and anchor make the destination relationship clear?
4. **Target quality:** Is the destination genuinely useful for the reference being made?
5. **Editorial independence:** Is the publisher making a genuine editorial or functional decision?
6. **Source quality:** Does the linking resource show credible editorial, informational, or functional value?
7. **Spam state:** Does the placement show manufactured, automated, network, or anchor-manipulation patterns?
8. **Referral value:** Can the relationship produce useful visits, customers, citations, recognition, or partnerships?
9. **Durability:** Is the link likely to remain because it belongs in the source resource?

This is a publisher evaluation framework. Google exposes no equivalent public link-quality score.

## Evaluate the Page and Relationship, Then Use Domain Metrics as Proxies

Commercial metrics such as Ahrefs Domain Rating, Moz Domain Authority, and Semrush Authority Score can help sort large prospect sets and compare backlink profiles within the same tool.

They represent each provider's own crawl data and scoring model. [SEO Authority](../seo-fundamentals/authority/) covers their conceptual boundary in more depth.

Google's disclosed systems separately represent PageRank, source-page quality, link context, spam, site-level authority information, and other dimensions.[^pagerank][^anchors][^quality]

Use third-party authority metrics for triage. Review the actual source page, relationship, and target before accepting or rejecting an opportunity.

The same principle applies to estimated organic traffic on a linking page. Traffic can indicate referral potential and help prioritize investigation. Current evidence does not establish third-party traffic estimates as a Google link-weight multiplier.

## Anchor Text Describes the Target

Google stores anchor words and nearby context, and court-released evidence places Anchors inside Topicality.[^pxr0356][^anchors]

External anchor text is usually controlled by the linking publisher. The defensible acquisition goal is an accurate, natural description of the destination that fits the source context.

Internal Google structures also expose anchor-spam, trusted-anchor, phrase-pattern, and changing-anchor information.[^spam][^anchor-stats][^trusted]

Those systems establish that Google can evaluate link and anchor patterns. They expose no safe exact-match percentage, branded-anchor quota, or publisher-reproducible spam threshold.

## Link Placement and Context Can Matter Without a Public Multiplier

Google's historical Reasonable Surfer patent models link features including placement, anchor wording, surrounding words, visual prominence, source-page context, and same-domain relationships.[^reasonable-surfer] Current internal anchor data independently preserves source context and position information.[^anchors]

These sources support evaluating a link in its actual page context. They do not establish a fixed body-versus-footer multiplier or a rule that only one particular placement can carry value.

A useful external link belongs where it makes sense for the source resource and its readers.

## Relationship Attributes Describe the Link

Google introduced `sponsored` and `ugc` in 2019 and changed `nofollow` so these attributes act as hints about how links should be considered for Search.[^nofollow]

This creates several relationship states:

| Relationship | Appropriate interpretation |
| --- | --- |
| **Ordinary editorial link** | A publisher independently chooses to reference the destination. |
| **Sponsored or paid relationship** | Compensation influenced the placement; qualify the relationship appropriately. |
| **User-generated link** | The link comes from user-submitted content where `ugc` can describe the relationship. |
| **Other qualified relationship** | `nofollow` can identify a link whose relationship the publisher wants to qualify. |

A followed link provides no guaranteed ranking credit. A qualified link can still have discovery, referral, reputation, and business value.

## Separate Legitimate Relationships From Manufactured Ranking Credit

Google's internal systems expose anchor-spam classification, penalties, trusted-anchor comparison, redundant-anchor handling, and backlink-related spam information.[^spam][^anchor-stats][^trusted] Google has also publicly described SpamBrain systems that can neutralize unnatural links.[^spambrain]

Google's link-spam policy identifies manipulative patterns including buying or selling links for ranking purposes, excessive exchanges, automated link creation, low-quality directory or bookmark links, optimized links in distributed content, and other schemes intended to manipulate rankings.[^link-spam]

Business relationships can still create legitimate links. Sponsorships, partnerships, advertising, associations, contributions, and events can have real value. Describe compensated relationships accurately and separate the business objective from attempts to manufacture ranking credit.

## Choose the Acquisition Workflow That Matches the Opportunity

### Link Prospecting & Outreach

Use direct acquisition when a specific publisher has a defensible reason to reference the target.

Common prospect sources include:

- pages linking to comparable or competing resources
- broken references where the target is a legitimate replacement
- resource pages and curated references
- unlinked mentions where a link improves attribution or navigation
- publishers covering related research or topics
- partners, associations, and existing relationships
- legitimate industry directories
- guest or expert contributions with a real editorial purpose

Competitor backlink analysis generates leads. A competitor link creates evidence that a relationship has existed, then the current source page and target fit still need review.

### Link Earning & Linkable Assets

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

[SEO Content](../seo-content/) owns planning, production, and maintenance of the resource itself. Link Building owns understanding the linking audience, distribution, external acquisition, and backlink response.

### Digital PR

Digital PR uses media relationships and newsworthiness to earn coverage. Data-led campaigns, expert commentary, reactive responses, events, and original stories can generate linked and unlinked media mentions.

Digital PR deserves a distinct workflow because journalist research, story validation, timing, methodology, pitching, and coverage measurement differ from ordinary one-to-one link outreach.

Track links and mentions separately. A brand mention is not a hyperlink and has no established PageRank or anchor relationship.

### Backlink Analysis & Monitoring

Backlink stewardship examines what already exists.

Typical work includes:

- auditing referring pages and domains
- measuring campaign acquisition
- identifying meaningful lost links
- reclaiming links after URL changes or broken targets
- monitoring important placements
- finding linked pages that now redirect or fail
- reviewing suspicious acquisition histories
- using competitor profiles to understand external relationship patterns

Technical fixes for redirects, canonicals, status codes, and indexing belong to [Technical SEO](../technical-seo/). Link Building detects external relationship problems and routes implementation to the appropriate owner.

## Measure Acquisition and Outcomes Separately

Link Building produces observable campaign outputs. Search and business outcomes happen downstream.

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

Backlinks and referring domains are inventory measurements. Google's disclosed link systems provide no basis for treating each one as an equal authority unit.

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

A link can create useful business value even when its isolated ranking contribution cannot be measured.

## Keep Link Building in Its External-Relationship Domain

| Topic | Primary home |
| --- | --- |
| Meaning of authority, PageRank concepts, and third-party authority metric boundaries | [SEO Authority](../seo-fundamentals/authority/) |
| Internal links between resources on the same site | [Internal Linking](../on-page-seo/internal-linking/) |
| Resource identity, hierarchy, relationships, split/merge decisions | [Information Architecture](../seo-fundamentals/information-architecture/) |
| Creation and maintenance of linkable resources | [SEO Content](../seo-content/) |
| PageRank, Topicality, Quality/Q*, anchor processing, spam systems | [How Google Search Works](../how-google-search-works/) |
| Portfolio priorities, budgets, staffing, vendors, and channel risk | [SEO Strategy](../seo-strategy/) |
| Redirects, canonicals, crawl/index state, and broken-target implementation | [Technical SEO](../technical-seo/) |
| Local citations, NAP consistency, and local-specific relationships | [Local SEO](../local-seo/) |
| AI citations and generative-answer visibility | [AI SEO](../ai-seo/) |

Broader public relations can pursue reputation, awareness, journalist relationships, brand coverage, and business goals beyond SEO. The Digital PR child in this cluster focuses on the SEO-facing acquisition and measurement workflow while preserving those broader outcomes.

## Avoid Link-Building Formulas

Google's disclosed systems support a multi-dimensional view of external links. They provide no publisher formula for:

- a minimum DR or DA threshold
- an exact PageRank amount transferred by one link
- a referring-domain count needed to outrank a competitor
- an organic-traffic threshold for linking pages
- an exact-match anchor percentage
- a branded-anchor percentage
- a body-link placement multiplier
- a fixed number of links to build each month
- a safe link-velocity curve
- a universal freshness bonus for new backlinks
- a rule that only the first link from a domain matters
- a rule that every link must come from an exact topical niche

Use metrics and formulas to generate investigation when useful. Evaluate the actual relationship before making the acquisition decision.

## A Practical Link Building Workflow

1. **Choose the target resource and objective.** Establish what deserves external references and why.
2. **Record the baseline.** Capture backlink, search, referral, and business evidence before the campaign.
3. **Choose an acquisition mode.** Use direct outreach, link earning, Digital PR, or a combination suited to the opportunity.
4. **Qualify the relationship.** Evaluate the source page, context, target fit, editorial independence, spam risk, referral value, and durability.
5. **Execute the workflow.** Let the relevant child process govern prospecting, asset promotion, media relations, or stewardship.
6. **Verify the outcome.** Record linked and unlinked placements, attributes, targets, anchors, context, and campaign source.
7. **Measure downstream response.** Compare search, referral, conversion, and relationship outcomes with the baseline.
8. **Monitor meaningful changes.** Detect important link losses, broken targets, and acquisition-quality problems.
9. **Reclaim or iterate when worthwhile.** Repair valuable relationships and improve the next campaign from observed evidence.

## Myths

### Domain Authority or Domain Rating is Google's authority score

Moz Domain Authority, Ahrefs Domain Rating, Semrush Authority Score, and similar metrics are third-party models. They can help compare and filter large datasets inside the tool that created them.

Google's disclosed systems separately represent production PageRank, site-level authority information, source-page quality, anchor context, spam information, and other link properties.[^pagerank][^quality][^anchors]

Use commercial authority metrics as workflow proxies. They do not reveal Google's PageRank, Q*, `siteAuthority`, or the ranking value of a specific link.

### Nofollow links never count for anything

Google changed `nofollow` in 2019 so `nofollow`, `sponsored`, and `ugc` act as hints about which links Search should consider or exclude.[^nofollow]

The attribute describes the relationship. A qualified link can still create referral traffic, discovery, reputation, and business value. Google exposes no publisher formula for when a particular qualified link contributes to ranking systems.

### There is a safe anchor-text percentage for backlinks

Google uses anchor text as relevance evidence and internally represents surrounding context, phrase patterns, spam information, trusted anchors, and changing-anchor statistics.[^pxr0356][^anchors][^spam][^anchor-stats][^trusted]

Those systems provide no publisher-facing percentage for exact-match, branded, partial-match, naked-URL, or generic anchors. Treat externally controlled anchor wording as part of the real source-to-target relationship and evaluate it in context.

## Evidence and Interpretation

Court-released Google engineer interviews directly establish Anchors as query-dependent relevance evidence and PageRank as a current input to Google's Quality systems. Content Warehouse artifacts provide deeper structural evidence for anchor text, source context, source quality, PageRank-related weighting, timing, redundancy, and spam processing. Exact current weights and publisher-facing formulas remain undisclosed.

Google patents provide compatible historical mechanisms for link placement and seed-distance graph ranking with normal patent limits. Google's public nofollow and SpamBrain announcements describe relationship qualification and link-spam neutralization without exposing ranking weights. The acquisition taxonomy and opportunity-evaluation framework are project synthesis informed by these mechanisms and practitioner workflows.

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
