# Technical SEO

Technical SEO helps search engines access and understand a website and improves how its pages are delivered to users.

Each page's purpose guides the work. An article intended for search needs accessible content and consistent indexing signals. A moved page needs a route to its replacement. A private account page needs access protection.

## How Technical SEO Supports Search

For a page to meet Google's minimum technical requirements, Googlebot must be able to access it, its server must return a working `200` response, and it must contain indexable content. Meeting these requirements makes the page eligible for consideration. Google still decides whether to index it.[^requirements]

Technical SEO also supports search presentation and the experience after someone visits a page. Structured data can enable eligible search features, and Core Web Vitals measure loading, responsiveness, and visual stability.[^structured-data][^vitals]

The work falls into seven areas:

| Area | Scope |
| --- | --- |
| **[Crawlability](./crawlability/)** | Whether crawlers can discover and fetch the intended URLs and resources. |
| **Indexability** | Technical eligibility for indexing and controls for excluding pages. |
| **Canonicalization** | How the publisher signals a preferred URL for duplicate content. |
| **Redirects and status codes** | Server responses for successful requests, moves, removals, and failures. |
| **JavaScript SEO** | Whether rendered pages expose the intended content, links, and metadata. |
| **Structured data** | Machine-readable descriptions of page content and eligibility for search features. |
| **Web performance** | How efficiently pages load, respond to interactions, and remain visually stable. |

These areas affect one another. A rendering error can remove a canonical tag, a server rule can block an entire section, and a template change can affect thousands of URLs. Start by identifying the behavior that needs to change and how you will verify it.

## Crawlability: Make Important URLs Reachable

Crawlers need to discover URLs and be able to fetch them. Link to important pages with crawlable `<a>` elements that have an `href`. XML sitemaps provide another discovery source, especially for large or newly launched sites. A sitemap entry does not guarantee crawling or indexing; the search engine makes those decisions.[^links][^sitemaps]

`robots.txt` controls crawler access to URL paths. Check that its rules allow access to the pages, scripts, and styles needed to understand public content. Google's open-source robots parser provides direct implementation evidence for how these rules work.[^robots][^parser]

Filter combinations, calendars, session parameters, and alternate sort orders can generate excessive numbers of URLs on larger sites. **Faceted navigation**, such as filtering a product collection by several attributes, needs a deliberate crawl policy. Google describes how near-infinite URL combinations can consume crawling resources.[^facets]

**Crawl budget** concerns the URLs Google can and wants to crawl. Detailed crawl-budget analysis is most relevant to large, rapidly changing, or poorly discovered sites. Before treating an indexing delay as a crawl-budget problem, check server logs, crawl reports, and the URLs the site generates.[^crawl-budget]

## Indexability: Control Which Content Can Enter Search

Indexability covers a page's technical eligibility for indexing and the controls used to exclude it. A publicly accessible page can carry a `noindex` rule in a robots meta tag or an `X-Robots-Tag` response header. Google removes the page from Search after crawling and processing that rule.[^noindex]

**Google must be able to fetch a page to read its `noindex` rule.** A `robots.txt` block can prevent Google from seeing the rule. The blocked URL can still appear in search results based on information from elsewhere, such as links pointing to it.[^noindex]

For a page intended to appear in search, inspect its response, indexing directives, and actual content. When many pages become excluded at once, check staging settings, shared templates, and server headers. Password-protect genuinely private material. Search-exclusion directives provide no access security.[^requirements][^robots]

Technical eligibility does not guarantee selection for the index. Google's [indexing decisions](../how-google-search-works/indexing/) include document processing and duplicate selection.

## Canonicalization: Align Duplicate URLs

Google selects a **canonical URL** to represent duplicate or very similar pages. The publisher can signal a preferred URL through canonical annotations, redirects, sitemap inclusion, and consistent internal links. Google may choose a different representative.[^canonical]

First establish whether the resources are genuinely duplicates. [Information Architecture](../seo-fundamentals/information-architecture/) owns that identity decision.

For example, a tracking URL such as `/guide?campaign=email` might show the same content as `/guide`. A canonical annotation can identify the preferred URL while both URLs remain usable. Use a redirect when visitors should move to the replacement URL.[^canonical-signals][^redirects]

Keep these signals consistent. A sitemap that lists one URL, a canonical tag that names another, and internal links that favor a third send conflicting signals. Google describes redirects and canonical annotations as strong canonical signals; sitemap inclusion is a weaker signal.[^canonical-signals]

To check how Google interpreted the implementation, compare the publisher-declared and Google-selected canonicals in Search Console.[^inspection]

## Redirects and Status Codes: Return the Right Response

HTTP status codes tell clients how a request was handled. The response code should match the returned content and the URL's intended lifetime.

| Situation | Response and Search implications |
| --- | --- |
| A working content page | `200` makes the returned content available for processing. |
| A permanent move | `301` or `308` directs visitors to the replacement and signals a permanent URL change. |
| A temporary move | `302` or `307` communicates a temporary destination. |
| A removed page with no suitable replacement | `404` or `410` communicates that the resource is unavailable. |
| A temporary service failure | A suitable `5xx` response reports the failure. Persistent server errors can slow crawling and eventually affect index retention. |

Google documents these response behaviors separately from its indexing and ranking decisions.[^http][^redirects]

A **soft 404** occurs when a response suggests success while its content looks like an error or missing page. Check the status returned by error templates and application routes, including URLs that exist only after JavaScript runs.[^http]

For a moved page, redirect directly to the relevant destination and avoid loops or unnecessary chains. Redirecting every removed URL to an unrelated homepage can produce soft-404 treatment.[^moves]

## JavaScript SEO: Verify the Rendered Page

Google can execute JavaScript with a Chromium-based renderer. Rendering depends on required scripts being accessible, requests succeeding, and the resulting page exposing the intended content. When diagnosing missing text, links, titles, or canonical annotations, compare the initial HTML response with the rendered HTML.[^javascript]

Server-side rendering and prerendering can make content available in the initial response. Client-side rendering can also work. Validate the chosen implementation's output, including direct visits to deeper URLs. A framework choice alone does not guarantee search visibility.[^javascript]

Google's mobile-first indexing uses the mobile version of content. Keep essential text, metadata, and structured data equivalent across mobile and desktop versions. Google can miss content that loads only after a click, swipe, or typed input.[^mobile]

Test with a fresh session as well as a developer's logged-in browser. A page that appears correct while logged in can fail for a fresh visitor or crawler. Google's engineering guidance also identifies fetch-size limits and stateless rendering as constraints on what its systems can process.[^fetching]

## Structured Data: Describe the Visible Content

Structured data describes page content in an explicit, machine-readable form. Google supports JSON-LD, Microdata, and RDFa and generally recommends JSON-LD for maintainability. Supported markup can make a page eligible for enhanced search appearances called **rich results**.[^structured-data]

Choose types and properties using the applicable feature documentation. Keep markup accurate, consistent with visible content, and available in the rendered page. Valid syntax is one requirement; content, quality, and feature-specific requirements also apply.[^structured-policies]

Use the Rich Results Test for validation, then inspect relevant Search Console reports after deployment. Google chooses which eligible results to display, so correct markup does not guarantee a particular rich result.[^structured-policies]

General markup implementation belongs here. Product-specific applications connect to [Ecommerce SEO](../ecommerce-seo/), and location-specific business applications to [Local SEO](../local-seo/).

## Web Performance: Improve the Page Experience

Web performance covers loading, responsiveness to interactions, and layout stability. The current Core Web Vitals are:[^vitals]

| Metric | Experience measured | Good threshold |
| --- | --- | --- |
| **Largest Contentful Paint (LCP)** | When the largest visible content element renders | At most 2.5 seconds |
| **Interaction to Next Paint (INP)** | Responsiveness to user interactions | At most 200 milliseconds |
| **Cumulative Layout Shift (CLS)** | Unexpected visual movement | At most 0.1 |

Assess these thresholds at the 75th percentile of real-world page visits, separately for mobile and desktop. **Field data** reflects actual visits. **Lab tests** use controlled conditions to help diagnose problems. Use both to investigate slow resources, excessive JavaScript work, or unstable layouts.[^vitals]

Google says its ranking systems use Core Web Vitals. It also says there is no single page-experience ranking signal and that good scores do not guarantee top rankings. Keep performance work focused on the experience people receive and include it in the broader SEO program.[^page-experience]

## Technical SEO Audits: Trace Symptoms to Causes

An audit should connect each observed problem to its underlying implementation, the affected URLs, and a testable fix. Start with important page types. Compare what should be accessible, indexed, canonical, and visible with what the site actually returns.

| Observation | First checks |
| --- | --- |
| Important pages are undiscovered or rarely fetched | Internal links, sitemap discovery, crawler access, server availability, and expanding URL patterns. |
| A public page is excluded | HTTP response, robots meta tags, response headers, rendered content, and canonical selection. |
| Google selects an unexpected URL | Duplicate content, canonical annotations, redirects, sitemaps, and internal-link consistency. |
| Content is missing after rendering | Script and data requests, interaction-dependent loading, mobile output, and fresh-session behavior. |
| Expected rich results are absent | Supported feature requirements, markup validity, content consistency, and Search Console reports. |
| Pages perform poorly for users | Field metrics, affected templates and devices, then lab diagnostics. |

These checks apply the mechanisms covered above. Each symptom can have several causes, so preserve a reproducible example before changing a shared template or server rule.

Search Console's **URL Inspection** separates Google's indexed information from a live test of the current page. Use the live test to check a deployed fix. It cannot establish that Google has already reprocessed the page or selected its canonical; verify those outcomes separately.[^inspection]

Use crawler output to identify recurring implementation patterns, server logs to examine requests, and rendering tests to inspect delivered content. Set priorities according to the affected resources and consequences. An accidental section-wide `noindex` has a different impact from one broken link on an obsolete page. The audit supplies evidence for the wider priorities set in [SEO Strategy](../seo-strategy/).

## Site Migrations: Coordinate Technical Changes

A domain, URL, platform, or rendering migration can affect several systems at once. Before moving URLs, map old resources to relevant new destinations. At launch, align permanent redirects, canonical annotations, internal links, and sitemaps. Remove any development-only indexing blocks.[^moves]

After deployment, verify representative URLs, retest shared templates and important user journeys, and monitor crawling and indexing as Google processes the change. Treat the migration as operationally complete only after checking the intended behavior, even if the new site is already reachable.

## How Technical SEO Connects to Other Disciplines

[How Google Search Works](../how-google-search-works/) explains Google's internal search mechanisms. Technical SEO implements the website behavior those systems encounter. [On-Page SEO](../on-page-seo/) and [SEO Content](../seo-content/) determine how a resource expresses and satisfies its subject; technical implementation makes that content accessible and delivers it correctly.

Specialized implementations build on the same controls. [International SEO](../international-seo/) handles language and regional targeting, including hreflang. [Ecommerce SEO](../ecommerce-seo/) applies them to catalogs, categories, and facets. [SEO Analytics & Measurement](../seo-analytics/) evaluates the resulting search performance.

## Evidence

Google's technical documentation and public implementations establish the behaviors described on this page. Court-released engineer evidence describes crawled content in the search index, while Content Warehouse records duplicate and indexing-related structures. These sources corroborate the distinction between delivered content, stored representations, and later search decisions.[^court][^internal]

Google's sitemap-scheduler patent describes using publisher-provided URL information in crawl scheduling. It supports the mechanism behind sitemap-assisted discovery. It does not establish the exact current scheduler or promise indexing.[^patent]

The seven-part organization and audit workflow are practical synthesis. Internal fields and patent descriptions document structures and designs. Claims about current behavior rely on the applicable technical documentation.

[^requirements]: [Google Search technical requirements](https://developers.google.com/search/docs/essentials/technical).
[^links]: [Google: Make your links crawlable](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).
[^sitemaps]: [Google: Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).
[^robots]: [Google: Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro).
[^parser]: [Google's robots.txt parser and matcher](https://github.com/google/robotstxt).
[^facets]: [Gary Illyes: Crawling December, faceted navigation](https://developers.google.com/search/blog/2024/12/crawling-december-faceted-nav).
[^crawl-budget]: [Google: Optimize your crawl budget](https://developers.google.com/crawling/docs/crawl-budget).
[^noindex]: [Google: Block Search indexing with noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing).
[^canonical]: [Google: What is URL canonicalization?](https://developers.google.com/search/docs/crawling-indexing/canonicalization).
[^canonical-signals]: [Google: Specify a canonical URL](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).
[^inspection]: [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289).
[^http]: [Google: How HTTP status codes affect crawling and downstream processing](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
[^redirects]: [Google: Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects).
[^moves]: [Google: Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
[^javascript]: [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics).
[^mobile]: [Google: Mobile-first indexing best practices](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing).
[^fetching]: [Gary Illyes: Inside Googlebot, crawling, fetching, and processing bytes](https://developers.google.com/search/blog/2026/03/crawler-blog-post).
[^structured-data]: [Google: Introduction to structured data markup](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).
[^structured-policies]: [Google: General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).
[^vitals]: [Philip Walton: Web Vitals](https://web.dev/articles/vitals).
[^page-experience]: [Google: Understanding page experience](https://developers.google.com/search/docs/appearance/page-experience).
[^court]: [DOJ PXR0356: February 2025 interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), page 3, Search Index.
[^internal]: [Content Warehouse: CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) and [IndexingDocjoinerDataVersion](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerDataVersion.html).
[^patent]: [Google patent US7769742B1: Web crawler scheduler that utilizes sitemaps from websites](https://patents.google.com/patent/US7769742B1/en).
