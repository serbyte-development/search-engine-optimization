# Technical SEO

Technical SEO helps search engines access and understand a website. It also improves how pages are delivered to the people who use them.

The work starts with each page's purpose. An article intended for search needs accessible content and consistent indexing signals. A page that has moved needs a route to its replacement. A private account page needs access protection.

## How Technical SEO Supports Search

To meet Google's minimum technical requirements, a page must be accessible to Googlebot, return a working `200` response from its server, and contain indexable content. Meeting these requirements makes the page eligible for consideration. Google still decides whether to index it.[^requirements]

Technical SEO also supports how pages appear in search and the experience people have after visiting them. Structured data can enable eligible search features. Core Web Vitals measure loading, responsiveness, and visual stability.[^structured-data][^vitals]

These responsibilities fall into seven areas:

| Area | Scope |
| --- | --- |
| **[Crawlability](./crawlability/)** | Whether crawlers can discover and fetch the intended URLs and resources. |
| **[Indexability](./indexability/)** | Technical eligibility for indexing and controls for excluding pages. |
| **[Canonicalization](./canonicalization/)** | How the publisher signals a preferred URL for duplicate content. |
| **[Redirects and status codes](./redirects-and-status-codes/)** | Server responses for successful requests, moves, removals, and failures. |
| **[JavaScript SEO](./javascript-seo/)** | Whether rendered pages expose the intended content, links, and metadata. |
| **[Structured data](./structured-data/)** | Machine-readable descriptions of page content and eligibility for search features. |
| **[Web performance](./web-performance/)** | How efficiently pages load, respond to interactions, and remain visually stable. |

These areas interact. A rendering error can remove a canonical tag, a server rule can block an entire section, and a template change can affect thousands of URLs. For each issue, identify the behavior that needs to change and determine how you will verify the result.

## Crawlability: Make Important URLs Reachable

Crawlers need to find and fetch the intended URLs. Link to important pages with crawlable `<a>` elements that include an `href`. XML sitemaps provide another discovery source, especially for large or newly launched sites. A sitemap entry does not guarantee crawling or indexing. The search engine makes those decisions.[^links][^sitemaps]

`robots.txt` controls crawler access to URL paths. Check that its rules allow access to the pages, scripts, and styles needed to understand public content. Google's open-source robots parser provides a direct view of how these rules are implemented.[^robots][^parser]

On larger sites, filter combinations, calendars, session parameters, and alternate sort orders can generate excessive numbers of URLs. **Faceted navigation**, such as product filters that combine several attributes, needs a deliberate crawl policy. Google's guidance explains how near-infinite URL combinations can consume crawling resources.[^facets]

**Crawl budget** concerns the URLs Google can and wants to crawl. Detailed analysis is most useful for large sites, sites that change rapidly, or sites whose URLs are poorly discovered. Before attributing an indexing delay to crawl budget, check server logs, crawl reports, and the URLs your site generates.[^crawl-budget]

## Indexability: Control Which Content Can Enter Search

Indexability covers a page's technical eligibility for indexing and the controls used to exclude it. To exclude a publicly accessible page, use a `noindex` rule in a robots meta tag or an `X-Robots-Tag` response header. Google removes the page from Search after it crawls the page and processes the rule.[^noindex]

For HTML pages, place the robots meta tag in the `<head>`:[^noindex]

```html
<meta name="robots" content="noindex">
```

**Google must be able to fetch a page to read its `noindex` rule.** Blocking the page in `robots.txt` can prevent Google from seeing that rule. The blocked URL can still appear in search results based on information from other sources, such as links pointing to it.[^noindex]

For pages intended to appear in search, inspect the response, indexing directives, and actual content. If many pages become excluded at once, check staging settings, shared templates, and server headers.[^requirements]

Password-protect genuinely private material. Search-exclusion directives provide no access security.[^robots]

Technical eligibility does not guarantee that Google will select a page for its index. Google's [indexing decisions](../how-google-search-works/indexing/) include document processing and duplicate selection.

## Canonicalization: Align Duplicate URLs

Google selects a **canonical URL** to represent duplicate or very similar pages. Publishers can indicate a preferred URL through canonical annotations, redirects, sitemap inclusion, and consistent internal links. Google may choose a different URL.[^canonical]

First determine whether the resources are genuinely duplicates. This is an [Information Architecture](../seo-fundamentals/information-architecture/) decision.

For example, a tracking URL such as `/guide?campaign=email` might show the same content as `/guide`. A `rel="canonical"` link in the duplicate page's `<head>` can point to the preferred URL:[^canonical-signals]

```html
<link rel="canonical" href="https://example.com/guide">
```

With this annotation, both URLs remain usable. Use a redirect when visitors should be sent to the replacement URL.[^canonical-signals][^redirects]

Keep these signals aligned. A sitemap, canonical tag, and internal links that favor different URLs send conflicting signals. Google describes redirects and canonical annotations as strong canonical signals, while sitemap inclusion is a weaker signal.[^canonical-signals]

Compare the publisher-declared canonical with Google's selected canonical in Search Console to see how Google interpreted the implementation.[^inspection]

## Redirects and Status Codes: Return the Right Response

HTTP status codes tell clients how a request was handled. Choose a response code that matches the content returned and what should happen to the URL over time.

| Situation | Response and search implications |
| --- | --- |
| A working content page | `200` makes the returned content available for processing. |
| A permanent move | `301` or `308` directs visitors to the replacement and signals a permanent URL change. |
| A temporary move | `302` or `307` communicates a temporary destination. |
| A removed page with no suitable replacement | `404` or `410` communicates that the resource is unavailable. |
| A temporary service failure | A suitable `5xx` response reports the failure. Persistent server errors can slow crawling and eventually affect index retention. |

Google's documentation describes these response behaviors separately from its indexing and ranking decisions.[^http][^redirects]

A **soft 404** occurs when a response indicates success even though the content looks like an error or missing page. Check the status codes returned by error templates and application routes, including URLs that exist only after JavaScript runs.[^http]

For a moved page, redirect directly to the relevant destination. Avoid loops and unnecessary chains. Sending every removed URL to an unrelated homepage can lead to soft-404 treatment.[^moves]

## JavaScript SEO: Verify the Rendered Page

Google can execute JavaScript with a Chromium-based renderer. Rendering requires accessible scripts, successful requests, and a resulting page that exposes the intended content. When text, links, titles, or canonical annotations are missing, compare the initial HTML response with the rendered HTML.[^javascript]

Server-side rendering and prerendering can make content available in the initial response. Client-side rendering can also work. Whichever approach you use, validate its output, including direct visits to deeper URLs. Choosing a framework alone does not guarantee search visibility.[^javascript]

Google's mobile-first indexing uses the mobile version of a page's content. Keep essential text, metadata, and structured data equivalent across mobile and desktop versions. Google can miss content that loads only after a click, swipe, or typed input.[^mobile]

Test pages in a fresh session as well as in a developer's logged-in browser. A page that works while logged in can still fail for a fresh visitor or crawler. Google's engineering guidance also describes fetch-size limits and stateless rendering as constraints on what its systems can process.[^fetching]

## Structured Data: Describe the Visible Content

Structured data provides an explicit, machine-readable description of page content. Google supports JSON-LD, Microdata, and RDFa, and generally recommends JSON-LD for maintainability. Supported markup can make a page eligible for **rich results**, which are enhanced search appearances.[^structured-data]

Use the applicable feature documentation to choose types and properties. Keep the markup accurate, consistent with visible content, and available in the rendered page. Along with valid syntax, it must satisfy content, quality, and feature-specific requirements.[^structured-policies]

Validate with the Rich Results Test, then check the relevant Search Console reports after deployment. Google chooses which eligible results to display. Correct markup does not guarantee a particular rich result.[^structured-policies]

General markup implementation falls within Technical SEO. Product-specific applications connect to [Ecommerce SEO](../ecommerce-seo/), and location-specific business applications connect to [Local SEO](../local-seo/).

## Web Performance: Improve the Page Experience

Web performance covers how pages load, respond to interactions, and maintain layout stability. The current Core Web Vitals are:[^vitals]

| Metric | Experience measured | Good threshold |
| --- | --- | --- |
| **Largest Contentful Paint (LCP)** | When the largest visible content element renders | At most 2.5 seconds |
| **Interaction to Next Paint (INP)** | Responsiveness to user interactions | At most 200 milliseconds |
| **Cumulative Layout Shift (CLS)** | Unexpected visual movement | At most 0.1 |

Assess these thresholds at the 75th percentile of real-world page visits, with mobile and desktop evaluated separately. **Field data** reflects actual visits, while **lab tests** use controlled conditions to help diagnose problems. Use both to investigate slow resources, excessive JavaScript work, or unstable layouts.[^vitals]

Google says its ranking systems use Core Web Vitals. Its guidance also states that there is no single page-experience ranking signal and that good scores do not guarantee top rankings. Treat performance work as part of the broader SEO program, with the experience people receive as its focus.[^page-experience]

## Technical SEO Audits: Trace Symptoms to Causes

An audit should connect each observed problem to the implementation causing it, the affected URLs, and a fix you can test. Start with important page types. Compare what the site actually returns with the intended behavior: which pages should be accessible and indexed, which URLs should be canonical, and what content should be visible.

| Observation | First checks |
| --- | --- |
| Important pages are undiscovered or rarely fetched | Internal links, sitemap discovery, crawler access, server availability, and expanding URL patterns. |
| A public page is excluded | HTTP response, robots meta tags, response headers, rendered content, and canonical selection. |
| Google selects an unexpected URL | Duplicate content, canonical annotations, redirects, sitemaps, and internal-link consistency. |
| Content is missing after rendering | Script and data requests, interaction-dependent loading, mobile output, and fresh-session behavior. |
| Expected rich results are absent | Supported feature requirements, markup validity, content consistency, and Search Console reports. |
| Pages perform poorly for users | Field metrics, affected templates and devices, then lab diagnostics. |

These checks connect symptoms to the mechanisms covered above. Because each symptom can have several causes, save a reproducible example before changing a shared template or server rule.

Search Console's **URL Inspection** shows Google's indexed information separately from a live test of the current page. Use the live test to check a deployed fix. Verify reprocessing and canonical selection separately because a live test cannot establish that Google has already completed them.[^inspection]

Use crawler output to find recurring implementation patterns, server logs to examine requests, and rendering tests to inspect the content delivered.

Prioritize issues by the resources affected and their consequences. An accidental section-wide `noindex` has a different impact from a single broken link on an obsolete page. The audit provides evidence for the broader priorities set in [SEO Strategy](../seo-strategy/).

## Site Migrations: Coordinate Technical Changes

Moving to a new domain, changing URLs, switching platforms, or changing how pages render can affect several systems at once. Before moving URLs, map old resources to relevant new destinations. At launch, keep permanent redirects, canonical annotations, internal links, and sitemaps aligned. Remove any development-only indexing blocks.[^moves]

After deployment, check representative URLs, retest shared templates and important user journeys, and monitor crawling and indexing as Google processes the change. Confirm the intended behavior before treating the migration as operationally complete, even when the new site is already reachable.

## Myths

### Blocking a URL in robots.txt keeps it out of Google

**Crawl blocking and index exclusion are separate controls.** A blocked URL can still be known through links and appear without its content being fetched. Google must be able to fetch a page to receive a page-level `noindex` directive.[^robots-engineer]

Choose the intended indexing state first. [Crawlability](./crawlability/#keep-crawl-blocking-separate-from-indexing-controls) and [Indexability](./indexability/#keep-crawl-blocking-separate-from-index-exclusion) explain how to avoid blocking access to the very directive Google needs to process.

### Submitting a sitemap gets pages indexed

A sitemap gives Google a source for discovering URLs. Submitting one does not guarantee that Google will crawl or index those URLs.[^sitemaps]

When Search Console reports **Discovered - currently not indexed**, Google already knows the URL exists and has not crawled it yet. When it reports **Crawled - currently not indexed**, Google has fetched the URL and has not indexed it. Rebuilding or repeatedly resubmitting the sitemap does not force either URL into the index.[^page-indexing]

Clicking **Request Indexing** also provides no inclusion guarantee, as John Mueller explained in Google's office hours.[^index-request] [Indexability](./indexability/#indexing-requests-do-not-override-eligibility-or-selection) separates a processing request from eligibility and selection.

### Structured data improves organic rankings

Google states that structured data by itself is not a generic ranking factor. Its documented Search uses include helping Google understand page information and making eligible pages available for supported Search experiences such as rich results.[^structured-ranking][^structured-data]

Those experiences can change result presentation and click behavior. Google treats structured-data eligibility separately from ordinary web ranking.[^structured-policies]

**Valid markup also does not guarantee a rich result.** Martin Splitt's structured-data explanation distinguishes successful testing and previews from actual display.[^rich-result-engineer] Follow the [full eligibility and validation workflow](./structured-data/#meet-the-full-eligibility-requirements), then observe the result that Search actually serves.

### Improving Core Web Vitals is a reliable ranking-growth strategy

Google uses Core Web Vitals in its ranking systems.[^page-experience] Google's public guidance supplies no expected ranking lift and says pursuing perfect scores solely for SEO can be a poor use of time. Relevance remains the stronger consideration when a page provides the best information for a query.[^page-experience]

Treat ranking lift as a possible secondary outcome. Use [Web Performance](./web-performance/) work to improve real-user loading, responsiveness, stability, and business outcomes, then measure Search performance separately.

**A perfect Lighthouse performance score, including the lab score shown in PageSpeed Insights, is a different measurement from real-user Core Web Vitals.** Google's Volt schema represents aggregated 75th-percentile field metrics.[^volt-field] Use [lab tests](./web-performance/#use-lab-data-to-reproduce-and-diagnose) to reproduce and diagnose performance problems; the schema supplies no perfect-score requirement or expected ranking lift.

## How Technical SEO Connects to Other Disciplines

[How Google Search Works](../how-google-search-works/) explains Google's internal search mechanisms. Technical SEO is responsible for the website behavior those systems encounter. [On-Page SEO](../on-page-seo/) and [SEO Content](../seo-content/) determine how a resource expresses and satisfies its subject. Technical implementation makes that content accessible and delivers it correctly.

Specialized disciplines use the same controls in their own contexts. [International SEO](../international-seo/) handles language and regional targeting, including hreflang. [Ecommerce SEO](../ecommerce-seo/) applies the controls to catalogs, categories, and facets. [SEO Analytics & Measurement](../seo-analytics/) evaluates the resulting search performance.

## Evidence

Google's technical documentation and public implementations establish the behaviors covered here. Court-released engineer evidence describes crawled content in the search index. Content Warehouse records duplicate and indexing-related structures. Together, these sources corroborate the distinction between delivered content, stored representations, and later search decisions.[^court][^internal]

Google's sitemap-scheduler patent describes how publisher-provided URL information can be used in crawl scheduling. The patent supports the mechanism behind sitemap-assisted discovery. It does not establish the exact current scheduler or promise indexing.[^patent]

This page's seven-part organization and audit workflow are a practical synthesis. Internal fields and patent descriptions document structures and designs. Claims about current behavior rely on the applicable technical documentation.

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
[^page-indexing]: [Google Search Console: Page indexing report](https://support.google.com/webmasters/answer/7440203).
[^http]: [Google: How HTTP status codes affect crawling and downstream processing](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
[^redirects]: [Google: Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects).
[^moves]: [Google: Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
[^javascript]: [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics).
[^mobile]: [Google: Mobile-first indexing best practices](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing).
[^fetching]: [Gary Illyes: Inside Googlebot, crawling, fetching, and processing bytes](https://developers.google.com/search/blog/2026/03/crawler-blog-post).
[^structured-data]: [Google: Introduction to structured data markup](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).
[^structured-ranking]: [Google: Rich Results and Search Console FAQ, structured data and rankings](https://developers.google.com/search/blog/2020/08/rich-results-search-console).
[^structured-policies]: [Google: General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).
[^vitals]: [Philip Walton: Web Vitals](https://web.dev/articles/vitals).
[^page-experience]: [Google: Understanding page experience](https://developers.google.com/search/docs/appearance/page-experience).
[^court]: [DOJ PXR0356: February 2025 interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), page 3, Search Index.
[^internal]: [Content Warehouse: CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) and [IndexingDocjoinerDataVersion](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerDataVersion.html).
[^patent]: [Google patent US7769742B1: Web crawler scheduler that utilizes sitemaps from websites](https://patents.google.com/patent/US7769742B1/en).
[^robots-engineer]: Gary Illyes, [A note on unsupported rules in robots.txt](https://developers.google.com/search/blog/2019/07/a-note-on-unsupported-rules-in-robotstxt), July 2, 2019. Direct Search-engineer explanation of crawler access, URL indexing, and supported exclusion controls.
[^index-request]: John Mueller, [Google Webmaster Central office hours](https://www.youtube.com/watch?v=QPh3T7oemxM&t=358s), July 21, 2020, around 5:58. An indexing request does not make inclusion automatic.
[^rich-result-engineer]: Martin Splitt, [Structured Data: SEO Mythbusting](https://www.youtube.com/watch?v=Je6G4IUYcGI&t=149s), May 29, 2019, around 2:29–2:52. Testing and preview are distinct from guaranteed Search display.
[^volt-field]: Content Warehouse, [IndexingMobileVoltCoreWebVitals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingMobileVoltCoreWebVitals.html). Field-data representation; no current ranking weight or publisher lab-score target is disclosed.
