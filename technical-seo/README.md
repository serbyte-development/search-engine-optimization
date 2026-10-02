# Technical SEO

**Fix the technical failure that prevents the intended resource from being discovered, processed, or represented correctly.** An accidental `noindex`, inaccessible main content, or wrong canonical can remove a valuable page from normal competition. Once those conditions work, another audit-score improvement may be less useful than addressing relevance or quality.

Delivered content, stored document representations, and later search decisions are distinct. Court evidence and internal document structures corroborate those stages.[^court][^internal] Technical diagnosis should identify which one failed.

## Start With the Observed Failure

| Symptom | First checks | Detailed guide |
| --- | --- | --- |
| Important URLs are undiscovered or rarely fetched | Internal links, discovery sources, robots, server behavior, expanding URL patterns | [Crawlability](./crawlability/) |
| Public pages are excluded | Status, directives, rendered content, and selected canonical | [Indexability](./indexability/) |
| Google selects another URL | Duplicate identity and conflicting representative signals | [Canonicalization](./canonicalization/) |
| Old links reach errors or irrelevant pages | Redirect mapping, chains, final content, and status | [Redirects & Status Codes](./redirects-and-status-codes/) |
| Important content or links disappear after rendering | Script/data failures, interaction requirements, fresh-session and mobile output | [JavaScript SEO](./javascript-seo/) |
| Expected rich results are absent | Supported feature, accurate content, markup, and eligibility | [Structured Data](./structured-data/) |
| Users experience slow or unstable pages | Field metrics by template/device, followed by lab diagnosis | [Web Performance](./web-performance/) |

A pattern across thousands of URLs often points to a shared rule or template. Capture a reproducible example and the affected population before changing the system.

## Make Valuable Resources Reachable

Use real links to expose important resources. Sitemaps provide another discovery route, but they do not force crawling or indexing.[^sitemaps]

Inspect the URL space the site generates. Gary Illyes identifies faceted navigation as a frequent source of overcrawling because combinations can become effectively unbounded.[^facets] Sorting, filters, calendars, and parameters need deliberate behavior.

Crawl-budget analysis is most useful when logs and resource discovery show a real constraint. Do not diagnose every indexing delay as a request-volume problem.

Robots rules control fetching. Google's open-source parser provides direct implementation evidence for matching those rules.[^parser] Check the resources needed to render the page as well as the page URL itself.

## Keep Crawl Blocking and Index Exclusion Distinct

**Google must fetch a page to read its page-level `noindex`.** A robots block can prevent that and still leave a known URL eligible to appear based on outside information.[^robots-engineer]

For a public page intended to leave Search, allow the directive to be fetched and processed. For private content, use access protection; an indexing directive does not prevent people from opening the URL.

For pages intended to compete, inspect HTTP responses, robot headers, meta directives, and actual rendered content. A shared staging `noindex` accidentally deployed to production deserves immediate attention on valuable resources.

## Align the Intended Canonical

First decide which URLs represent duplicate or very similar resources. Then align canonical annotations, redirects where appropriate, internal links, and sitemap references with the intended representative.[^canonical-signals]

A tracking URL can remain usable while declaring the clean resource as preferred:

```html
<link rel="canonical" href="https://example.com/guide">
```

A canonical declaration expresses preference; a redirect changes the route a visitor takes. Compare the declared canonical with Google's selected canonical in URL Inspection.[^inspection] The [canonicalization guide](./canonicalization/) illustrates this distinction.

## Return the Response That Matches the Resource

| State | Typical response |
| --- | --- |
| Working content | `200` |
| Permanent move to a suitable replacement | `301` or `308` |
| Temporary move | `302` or `307` |
| Removed with no suitable replacement | `404` or `410` |
| Temporary server failure | Appropriate `5xx` |

A successful response containing only an error message can be treated as a soft 404.[^http] Inspect the content and final destination, not just the first status code.

Redirect to a resource that preserves the original task. Sending every retired URL to the homepage abandons context and can produce soft-404 treatment.[^moves] [Product lifecycle](../ecommerce-seo/product-lifecycle-and-availability/) and [migration planning](../seo-strategy/seo-migrations-and-change-management/) help choose the intended outcome.

## Verify What Rendering Delivers

Compare initial HTML with rendered output when content, links, titles, or canonicals disappear. Test direct visits to deep URLs and fresh sessions; a developer's logged-in browser can hide missing data or access dependencies.

Google's rendering system has stateless behavior and fetching constraints described by its engineers.[^fetching] Content requiring a click, swipe, or typed input needs particular scrutiny. The implementation must expose the intended information when the relevant system processes the page.

Server rendering, prerendering, and client rendering are architecture choices. Judge the resulting accessible content and links instead of assuming a framework guarantees visibility.

## Treat Markup as Accurate Representation

Structured data describes the actual resource and supports eligibility for specific search appearances. Choose the applicable feature, supply accurate properties, validate the delivered markup, and inspect Search observations.[^structured-data]

A successful test or preview does not guarantee display, as Martin Splitt explains.[^rich-result-engineer] When a rich result is missing, inspect the full eligibility conditions before adding more schema types.

Product and location markup should agree with the visible offer or business information. [Ecommerce SEO](../ecommerce-seo/) and [Local SEO](../local-seo/) provide that underlying entity context.

## Fix Real Performance Problems

Measure the experience real visitors receive, then use lab tools to reproduce the cause.

| Core Web Vital | Good threshold at the 75th percentile |
| --- | --- |
| Largest Contentful Paint | 2.5 seconds or less |
| Interaction to Next Paint | 200 milliseconds or less |
| Cumulative Layout Shift | 0.1 or less |

Assess mobile and desktop separately.[^vitals] Field measurements and a controlled Lighthouse run answer different questions. Internal Volt structures also represent aggregated 75th-percentile field data.[^volt-field]

Prioritize slow loading, excessive main-thread work, and unstable layouts where they harm important journeys. Measure the Search outcome separately from the user-experience improvement; no fixed ranking uplift follows from crossing a score threshold.

## Verify Deployment and Reprocessing Separately

URL Inspection's live test shows current fetchable behavior; its indexed view reflects Google's stored information.[^inspection] A live fix is not proof that reprocessing or canonical selection is complete.

Use crawler output for recurring patterns, logs for actual requests, and rendering checks for delivered content. Then observe the relevant indexed state and page/query population.

For migrations, align old-to-new destinations, content, internal links, canonical intent, and discovery sources. Confirm critical customer routes in production as part of [change management](../seo-strategy/seo-migrations-and-change-management/).

## Myths

### Blocking a URL in robots.txt keeps it out of Google

Crawl blocking and index exclusion are separate. A blocked URL can remain known through links, and blocking can hide the very directive needed to exclude it.[^robots-engineer] See the [indexability example](./indexability/#keep-crawl-blocking-separate-from-index-exclusion).

### Submitting a sitemap gets pages indexed

A sitemap supplies discovery information. “Discovered, currently not indexed” and “Crawled, currently not indexed” describe different observed stages.[^page-indexing] Repeated submission does not override either decision. An indexing request also provides no inclusion guarantee.[^index-request]

### Structured data improves organic rankings

Structured data is not a generic ranking boost. Its supported uses include explicit representation and eligibility for particular result features.[^structured-ranking] Valid syntax does not guarantee display.[^rich-result-engineer] Follow the [full validation path](./structured-data/#meet-the-full-eligibility-requirements).

### Improving Core Web Vitals is a reliable ranking-growth strategy

Performance can matter to Search, but an excellent score does not establish relevance or a predictable ranking gain.[^page-experience] Improve real user experience and evaluate search effects separately.

A perfect Lighthouse performance score, including the lab score inside PageSpeed Insights, is not the same measurement as real-user Core Web Vitals. Use [lab tests](./web-performance/#use-lab-data-to-reproduce-and-diagnose) to diagnose causes and field data to assess the observed experience.

[^court]: [DOJ PXR0356: February 2025 interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), page 3, Search Index.
[^internal]: [Content Warehouse: CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) and [IndexingDocjoinerDataVersion](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingDocjoinerDataVersion.html).
[^sitemaps]: [Google: Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).
[^facets]: [Gary Illyes: Crawling December, faceted navigation](https://developers.google.com/search/blog/2024/12/crawling-december-faceted-nav).
[^parser]: [Google's robots.txt parser and matcher](https://github.com/google/robotstxt).
[^robots-engineer]: Gary Illyes, [A note on unsupported rules in robots.txt](https://developers.google.com/search/blog/2019/07/a-note-on-unsupported-rules-in-robotstxt), July 2, 2019. Direct Search-engineer explanation of crawler access, URL indexing, and supported exclusion controls.
[^canonical-signals]: [Google: Specify a canonical URL](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).
[^inspection]: [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289).
[^http]: [Google: How HTTP status codes affect crawling and downstream processing](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
[^moves]: [Google: Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
[^fetching]: [Gary Illyes: Inside Googlebot, crawling, fetching, and processing bytes](https://developers.google.com/search/blog/2026/03/crawler-blog-post).
[^structured-data]: [Google: Introduction to structured data markup](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).
[^rich-result-engineer]: Martin Splitt, [Structured Data: SEO Mythbusting](https://www.youtube.com/watch?v=Je6G4IUYcGI&t=149s), May 29, 2019, around 2:29–2:52. Testing and preview are distinct from guaranteed Search display.
[^vitals]: [Philip Walton: Web Vitals](https://web.dev/articles/vitals).
[^volt-field]: Content Warehouse, [IndexingMobileVoltCoreWebVitals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingMobileVoltCoreWebVitals.html). Field-data representation; no current ranking weight or publisher lab-score target is disclosed.
[^page-indexing]: [Google Search Console: Page indexing report](https://support.google.com/webmasters/answer/7440203).
[^index-request]: John Mueller, [Google Webmaster Central office hours](https://www.youtube.com/watch?v=QPh3T7oemxM&t=358s), July 21, 2020, around 5:58. An indexing request does not make inclusion automatic.
[^structured-ranking]: [Google: Rich Results and Search Console FAQ, structured data and rankings](https://developers.google.com/search/blog/2020/08/rich-results-search-console).
[^page-experience]: John Mueller, [Google SEO office hours, November 2022](https://developers.google.com/search/help/office-hours/2022/november#could-the-use-of-http3-improve-seo-because-it-improves-performance), HTTP/3 and performance answer. Direct Search commentary identifying Core Web Vitals as page-experience ranking metrics; no effect-size estimate.
