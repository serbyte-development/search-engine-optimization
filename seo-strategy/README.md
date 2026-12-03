# SEO Strategy

An effective SEO strategy starts with searches your website can realistically compete for. Build useful pages around those opportunities, strengthen your website's credibility, and pursue more competitive searches as visibility grows.

## How to rank on Google

Google ranks individual resources against competing results for each search. A page needs enough evidence of relevance, quality, and authority to compete.

Google's disclosed ranking architecture includes topicality, quality, and historical search interactions. Topicality combines evidence from document content, anchors, and clicks. Quality also draws on broader source-level evidence, including PageRank.[^ranking][^site-authority]

Work toward two objectives:

- **Make each page competitive for its intended searches.** Provide the right resource, clear information, and useful evidence.
- **Strengthen the website over time.** Develop related resources, relevant internal links, credible backlinks, and recognition within its subject.

Both objectives depend on Google being able to access and index the relevant pages.

See [How Google Search Works](../how-google-search-works/) for ranking systems and [SEO Fundamentals](../seo-fundamentals/) for optimization concepts.

## Choose keywords you can rank for

Identify commercial searches, questions customers ask before a purchase, and related tasks your website can satisfy particularly well.

Evaluate the actual search results for each opportunity:

1. Identify the intended task and the types of resources Google ranks.
2. Examine the competing pages and their websites.
3. Identify gaps in their information, functionality, experience, or evidence.
4. Determine whether you have the expertise, resources, and authority to produce a competitive alternative.

Prioritize searches with meaningful demand, relevance to your website, and attainable competition. Check the results even for low-volume keywords: less popular variations of competitive queries frequently return the same established pages.[^long-tail]

For example, a company selling acoustic panels might investigate these searches:

| Search opportunity | Strategic consideration |
| --- | --- |
| Acoustic panels | Broad commercial demand and potentially strong competition. Establish a useful main product or service resource. |
| Acoustic panels for restaurants | A narrower market where the company may have specialized experience and a competitive offering. |
| How many acoustic panels does a restaurant need? | A specific planning task the company could satisfy with a calculation, explanation, or interactive tool. |

Inspect actual results and demand before selecting targets.

Build commercially important pages early, even when their most competitive queries require longer-term work. Target related, attainable searches to attract relevant visitors.

Use [Keyword Research](../keyword-research/) to discover opportunities, [Search Intent](../keyword-research/search-intent/) to determine what customers need, and [Keyword Selection](../keyword-research/keyword-selection/) to evaluate feasibility.

## Build topical authority

Focus on subjects where you have genuine expertise and a reason to compete.

Google's internal quality documentation identifies site-level topic representations, including topical focus (`siteFocusScore`) and how far page representations deviate from the site's topic representation (`siteRadius`). A February 2025 Google engineer interview describes quality scoring that can favor specialized sources for narrow technical queries.[^topic-embeddings][^ranking]

Specialization is a practical ranking strategy. Current field weights and any universal topical-authority threshold remain unknown.

Organize the website around its main offerings or subjects. Identify distinct customer questions, comparisons, problems, and tasks. Create resources that address them and link to relevant primary pages.

The acoustic panel company could build a focused collection around restaurant acoustics:

```text
Restaurant acoustics
  Restaurant acoustic panels
  How to calculate acoustic panel coverage
  Acoustic treatment costs
  Panel placement and installation
  Completed restaurant projects
```

Each resource has its own purpose. Related search variations that can be satisfied by the same resource belong together.

Use [Keyword Clustering](../keyword-research/keyword-clustering/) to group related searches and [Information Architecture](../seo-fundamentals/information-architecture/) to decide which resources should exist.

Expand into adjacent topics when they support your expertise and audience. A fixed publishing quota or prescribed number of articles cannot establish topical authority on its own.

## Outperform competing pages

Before creating content, examine the ranking pages and identify how yours can better satisfy the searcher's task.

### Match the resource to the search

A product search may need a product or category page, a planning question a guide, and a calculation a working calculator.

Matching the resource to the search can improve rankings substantially. In 2018, Ahrefs replaced its promotional backlink-checker page with a functioning free tool at the same URL and reported that the page reached first position for the target search shortly afterward.[^intent-case]

Use [SEO Relevance](../seo-fundamentals/relevance/) to understand how a resource matches a query.

### Provide a reason to choose your page

Give searchers a reason to choose your page:

- Original evidence, measurements, demonstrations, or firsthand experience.
- More useful explanations of the steps, decisions, and tradeoffs involved.
- Working tools, comparisons, tables, or other functionality that helps complete the task.
- Accurate, current information and clear next steps.

For the acoustic panel company, an original coverage calculator using appropriate acoustic assumptions and documented installation examples could provide a stronger planning resource than a generic article.

Use clear titles, headings, terminology, and page structure so readers and search engines can understand the resource. [On-Page SEO](../on-page-seo/) explains those elements, and [SEO Content](../seo-content/) covers the process of creating and maintaining competitive resources.

Judge page quality by how well it satisfies the searcher's task. Word count, keyword density, and competitor-derived content scores alone are insufficient.

## Build website authority

Build authority alongside content. Established competitors can benefit from years of accumulated references and recognition, even when a new website publishes strong resources.

Anchor evidence contributes to topicality, and PageRank contributes to quality. Google's internal quality documentation identifies a site-level authority field used in Q*.[^ranking][^site-authority]

### Earn relevant external links

Develop resources that relevant publications, organizations, and other websites have a reason to reference.

A commercial page may attract few natural references. Original studies, useful tools, detailed technical guides, and reliable datasets give a broader group of publishers reasons to link.

Promote these resources to relevant audiences, build industry relationships, and seek credible editorial coverage. Evaluate link opportunities by relevance and source strength.

A 2021 Ahrefs experiment disavowed 3,476 backlinks across three articles and later reversed the disavowal. Rankings and estimated traffic declined during the intervention and recovered to varying degrees afterward.[^link-test] The small experiment supports the value of links. A required backlink count remains unestablished.

See [SEO Authority](../seo-fundamentals/authority/), [Link Building](../link-building/), [Link Earning & Linkable Assets](../link-building/link-earning-and-linkable-assets/), and [Digital PR](../link-building/digital-pr/) for methods of developing this evidence.

### Connect important pages through internal links

Internal links help search engines discover resources, understand their relationships, and distribute link-derived authority within a website.

Connect related guides to the appropriate commercial resources. Give important pages clear paths from navigation and other relevant pages. Use descriptive anchor text that helps readers understand the destination.

In a controlled grocery-site experiment, adding internal links between related category levels increased organic traffic across the participating page groups by an estimated 25%.[^internal-link-test] The result measures traffic, which can reflect changes in rankings and click behavior.

Use [Internal Linking](../on-page-seo/internal-linking/) to strengthen related resources and important pages with little internal support.

## Establish technical eligibility

Check technical eligibility early. Important pages need to be accessible, understood by Google, and indexed under their intended URLs.

Verify that:

- Important URLs can be discovered and fetched.
- Their main content and links are available after rendering.
- Indexing directives permit the intended pages to appear in search.
- Canonicalization and redirects identify the intended resources consistently.

Use Search Console's URL Inspection data to investigate crawling, indexing, and Google's canonical selection. The API exposes these states separately, including `lastCrawlTime`, `pageFetchState`, `indexingState`, and `googleCanonical`.[^inspection]

Fix technical problems that prevent important pages from appearing in search. Once they are eligible, address the remaining constraints on visibility.

[Technical SEO](../technical-seo/) covers implementation. Use its [Crawlability](../technical-seo/crawlability/), [Indexability](../technical-seo/indexability/), and [Canonicalization](../technical-seo/canonicalization/) guides to investigate specific problems.

## Strategies for new and established websites

### New or weak websites

Establish the site's purpose and create essential commercial and foundational pages. Target a focused set of related searches where you can produce competitive resources.

Earn external references through original work and relevant outreach while building initial content. Expand subjects with demonstrated visibility and demand.

Competition affects the time required to rank. In a May 2025 Ahrefs study of two million newly created, nonempty English-language URLs, 6.11% reached the top ten within a year.[^ranking-time] The sample covers new pages, including pages on established websites. A universal ranking timeline for new domains remains unestablished.

### Growing and established websites

Identify subjects where the website is already competitive. Improve important pages with demonstrated demand, strengthen supporting resources and internal links, and pursue closely related opportunities.

Improving existing pages can produce substantial gains. In an April 2025 controlled experiment, enriching nutritional-information pages with specifications and related products increased organic traffic by nearly 20%.[^content-test]

Review existing resources before commissioning new ones. Expand, improve, consolidate, or create pages according to their search opportunities and weaknesses. [Content Maintenance & Lifecycle](../seo-content/content-maintenance-and-lifecycle/) covers these decisions.

A new website can pursue a competitive query when it has a strong opportunity. Established websites may still need foundational improvements.

## Diagnose and improve rankings

Record search demand, indexed pages, queries, rankings, impressions, clicks, and customer outcomes. Use that baseline to diagnose the website's weaknesses.

| Observation | Next step |
| --- | --- |
| Important pages are excluded from the index. | Investigate discovery, access, rendering, indexing directives, and canonical selection. |
| Relevant demand has no suitable resource. | Create or adapt a page that satisfies the search intent. |
| An indexed page has few or no impressions. | Check actual demand, query relevance, competing results, and reporting coverage. |
| A relevant page ranks below stronger competitors. | Compare information, resource quality, internal support, and external authority. |
| Strong positions generate few clicks. | Examine search result features, displayed titles and snippets, and query-specific click opportunity. |
| Search traffic generates few customers. | Check audience fit, the offer, and the experience of taking the next step. |

Investigate possible causes before changing the website. Several can produce the same symptoms.

For example, suppose the restaurant acoustic panel page regularly appears near the bottom of the second page for relevant commercial searches. Compare it with the pages that rank higher. Determine whether it lacks product information, proof of relevant installations, suitable internal links, or strong external references. Address the actual differences that matter to customers and search systems.

Record changes and compare performance against the baseline. Use controlled comparisons where practical to account for changes in search results and demand. Traffic gains alone leave the responsible ranking mechanism uncertain.

Use [SEO Analytics & Measurement](../seo-analytics/) to evaluate results and inform the next round of work.

For businesses competing geographically, apply this process alongside [Local SEO](../local-seo/). Track the separate search surfaces and prioritize the opportunities that can bring actual customers.

## Myths

### E-E-A-T is a ranking factor

E-E-A-T is a framework for evaluating experience, expertise, authoritativeness, and trustworthiness. Google uses it in search quality evaluation. There is no standalone E-E-A-T ranking factor or score. Google's ranking systems use separate signals that can reflect these qualities.[^eeat-evaluation][^eeat-ranking]

Author biographies, credentials, and expert-review labels provide context for readers. Improve the actual quality of the information and earn credible external references. See [On-Page SEO](../on-page-seo/README.md#e-e-a-t-is-a-ranking-factor) for the detailed explanation.

### Schema markup improves organic rankings

Adding structured data provides no generic organic ranking boost. It helps search engines interpret page information and can make pages eligible for supported rich results, which can change how a page appears in search.[^schema-ranking]

Implement accurate markup where it serves those purposes. Focus ranking improvements on relevance, quality, and authority. See [Structured Data](../technical-seo/structured-data/).

### PageSpeed Insights and Lighthouse scores improve rankings

Google does not use Lighthouse performance scores as ranking inputs. The 0–100 performance score displayed by PageSpeed Insights is a diagnostic measurement generated through lab testing.[^lighthouse-ranking][^lighthouse-scoring]

Core Web Vitals help improve the user experience. Fix severe performance problems, then focus ranking efforts on relevance, content quality, and authority. Core Web Vitals have documented ranking use, but their practical impact is small. Backlinko's analysis found no correlation between domain-level loading speed and first-page rankings.[^volt-ranking][^cwv-impact][^speed-study]

Once a website delivers a reasonably fast experience, further speed optimization is unlikely to produce meaningful ranking gains. Reducing an ordinary page's load time from four seconds to two seconds is a user-experience improvement with no reliable expectation of higher rankings. Optimize performance for users and conversions. See [Web Performance](../technical-seo/web-performance/).

### New websites must wait several months before they can rank

Google's internal `PerDocData.hostAge` field records the earliest first-seen date of pages on a host or domain. Its documentation describes an age-based control for newly discovered spam at serving time.[^host-age] A universal waiting period for legitimate new websites remains unestablished.

Build competitive pages and earn relevant references from launch. Assess ranking progress using the actual search opportunities, indexing status, and competition.

[^ranking]: [DOJ trial exhibit PXR0356: Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025, pp. 1-3, topicality, quality, specialization, and PageRank.
[^site-authority]: [Google Content Warehouse: CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html), v0.4.0, `siteAuthority` field.
[^long-tail]: Tim Soulo, [Long-tail Keywords: What They Are and How to Get Search Traffic From Them](https://ahrefs.com/blog/long-tail-keywords/), updated May 2026, supporting long-tail queries and search competition.
[^topic-embeddings]: [Google Content Warehouse: QualityAuthorityTopicEmbeddingsVersionedItem](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityAuthorityTopicEmbeddingsVersionedItem.html), v0.4.0, site and page embeddings.
[^intent-case]: Tim Soulo, [Search traffic study](https://ahrefs.com/blog/search-traffic-study/), December 2023, Ahrefs' 2018 backlink-checker case.
[^link-test]: Patrick Stox, [Do Links Still Matter for Rankings? A Study by Ahrefs](https://ahrefs.com/blog/impact-of-links/), December 9, 2021, three-page disavowal and reversal.
[^internal-link-test]: Emily Potter, [SEO test: The real SEO impact of internal linking changes](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-increasing-internal-linking), August 3, 2020, controlled category-page experiment.
[^inspection]: [Search Console API: UrlInspectionResult](https://developers.google.com/webmaster-tools/v1/urlInspection.index/UrlInspectionResult), inspection result and indexing status fields.
[^ranking-time]: Patrick Stox, [How Long Does It Take to Rank in Google? And How Old Are Top Ranking Pages?](https://ahrefs.com/blog/how-long-does-it-take-to-rank-in-google-and-how-old-are-top-ranking-pages/), May 15, 2025, new-page samples.
[^content-test]: Rida Abidi, [The SEO Impact of Enriching Page Content](https://www.searchpilot.com/resources/case-studies/the-seo-impact-of-enriching-page-content), April 11, 2025, controlled experiment.
[^host-age]: [Google Content Warehouse: PerDocData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.PerDocData.html), v0.4.0, `hostAge` field and serving-time spam control.
[^eeat-evaluation]: Elizabeth Tucker, [Our latest update to the quality rater guidelines: E-A-T gets an extra E for Experience](https://developers.google.com/search/blog/2022/12/google-raters-guidelines-e-e-a-t), December 15, 2022, purpose of E-E-A-T and rater evaluations.
[^eeat-ranking]: [Google to clarify E-E-A-T and quality rater guidelines documentation](https://www.seroundtable.com/google-clarify-e-e-a-t-quality-rater-guidelines-documentation-36835.html), February 6, 2024, reporting Danny Sullivan's statements about E-E-A-T and ranking scores.
[^schema-ranking]: Daniel Waisberg, [Rich Results and Search Console Webmaster Conference Lightning Talk](https://developers.google.com/search/blog/2020/08/rich-results-search-console), August 11, 2020, Q&A about structured data and rankings.
[^lighthouse-ranking]: Matt G. Southern, [Google: We Don't Use Third-Party SEO Tool Scores For Rankings](https://www.searchenginejournal.com/google-we-dont-use-third-party-seo-tool-scores-for-rankings/493956/), August 15, 2023, reporting John Mueller's Ask Googlebot explanation of Lighthouse scores.
[^lighthouse-scoring]: Chrome for Developers, [Lighthouse performance scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring), calculation of the lab performance score.
[^volt-ranking]: [Google Content Warehouse: IndexingMobileVoltCoreWebVitals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingMobileVoltCoreWebVitals.html) and [API reference: IndexingMobileVoltVoltPerDocData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/api-reference.html), field measurements and documented ranking use.
[^cwv-impact]: [Google: Why Lazy Loading Can Delay Largest Contentful Paint (LCP)](https://www.searchenginejournal.com/google-why-lazy-loading-can-delay-largest-contentful-paint-lcp/554418/), August 2025, reporting Martin Splitt's explanation of the small ranking contribution of Core Web Vitals.
[^speed-study]: [Backlinko: We Analyzed 11.8 Million Google Search Results](https://backlinko.com/search-engine-ranking), domain-level median loading time measured using Alexa data, with no correlation to first-page rankings. This observational analysis cannot rule out individual-page effects.
