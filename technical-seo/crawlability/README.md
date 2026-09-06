# Crawlability

Crawlability is a search engine's ability to discover a URL and fetch its content. Internal links, sitemaps, crawler permissions, and server behavior all affect that access.

The goal is to keep important pages reachable while limiting unnecessary URL variations that consume crawling resources. Google still chooses which URLs to fetch and when. Fetching gives Google's systems content to process; indexing and ranking require further decisions.[^budget]

## Give Important Pages a Discovery Path

Link to important pages from relevant, accessible pages on the site. Google can reliably extract destinations from an HTML `<a>` element with an `href` containing a usable URL:[^links]

```html
<a href="/guides/installation/">Installation guide</a>
```

A button or scripted click handler can work for visitors without exposing a link Google can reliably follow. JavaScript-generated links are usable when the rendered page contains suitable anchor markup. When navigation depends on a framework, check the resulting HTML.[^links]

An **orphan page** has no incoming internal links. It may still be discovered through a sitemap or an external link. Visitors cannot reach it through the site's internal link network.

Compare the pages your content management system publishes with the URLs found by a link-following crawl. Investigate important pages missing from that crawl before assuming Google needs more crawling capacity.

[Information Architecture](../../seo-fundamentals/information-architecture/) determines which resources belong together. Crawlability turns those relationships into working discovery paths.

## Use Sitemaps to Expose Your Preferred URLs

A sitemap gives search engines another way to discover URLs. It is especially useful when a site has many pages or few links from other sites. Submitting one provides a discovery hint and does not guarantee crawling or indexing.[^sitemap-overview]

For a typical sitemap of public content, include the preferred URLs you want in search results. Use absolute URLs and keep the list aligned with the site's current content. Reference the sitemap in `robots.txt` or submit it through Search Console.[^sitemap-build]

An XML sitemap can report significant page updates through `<lastmod>`. Base that date on meaningful page changes. Google uses it when it is consistently accurate and verifiable. Updating every date each time the sitemap is generated breaks the connection between those dates and actual page changes. Google ignores the sitemap's `<priority>` and `<changefreq>` values.[^sitemap-build]

## Decide Which URLs Crawlers May Fetch

`robots.txt` publishes rules for crawler access. Place it at `/robots.txt` on the relevant site. Its rules apply to that protocol, host, and port, so a rule on one subdomain does not automatically govern another.[^robots-spec]

A site that deliberately excludes its internal search routes from crawling could use:

```text
User-agent: *
Disallow: /internal-search/

Sitemap: https://example.com/sitemap.xml
```

For crawlers following this group, the example blocks fetching URLs whose paths begin with `/internal-search/`. Other paths remain available unless another applicable rule restricts them.

Google chooses the most specific matching user-agent group. A Googlebot-specific group does not inherit the wildcard group's rules. Test actual URLs before deploying a rule across a site.[^robots-spec]

Check the HTTP response for `robots.txt` as well as the file's contents. Google treats a `404` response as having no crawl restrictions. Server errors can temporarily stop crawling. Google caches the file, so an updated rule may take time to reach its crawlers.[^robots-spec]

Google's released robots parser can test parsing and URL matching. The library does not reproduce all crawler behavior.[^parser]

### Keep Crawl Blocking Separate from Indexing Controls

A `robots.txt` block prevents Google from fetching the page's content. The URL can still appear in search results based on information from links elsewhere.[^robots-intro]

To exclude a public page from Google's index, use a supported `noindex` robots meta tag or response header and allow Google to fetch the page. **Blocking the URL can prevent Google from seeing its `noindex` rule.** Keep the rule accessible so Google can process it on subsequent crawls.[^noindex]

Protect private pages with authentication or another genuine access restriction. Robots rules are publicly visible and depend on crawlers honoring them, so they provide no access security.[^robots-intro]

[Indexability](../#indexability-control-which-content-can-enter-search) covers inclusion and exclusion from search. Choose crawl rules based on whether fetching should be allowed.

## Keep Pages and Supporting Resources Reachable

A crawler needs working network access and a response it can process. Check for DNS (domain name system) problems, connection failures, and timeouts, then inspect the HTTP response. Persistent server errors and rate limiting can reduce crawling. Inspect successful responses too: an error page returned with `200` can be treated as a **soft 404**.[^http]

Test public pages without a logged-in browser session. When a page works for visitors but crawler requests fail, review firewall, content delivery network (CDN), and bot-management rules. Check the status code and confirm that the response contains the intended content.

Resources needed to render the page must also be accessible. Google does not execute JavaScript files blocked by `robots.txt`. A reachable HTML document may still depend on unavailable scripts or data. Compare the initial response with rendered output and inspect failed resource requests.[^javascript]

For detailed response behavior, see [Redirects and Status Codes](../#redirects-and-status-codes-return-the-right-response). [JavaScript SEO](../#javascript-seo-verify-the-rendered-page) covers content and links that depend on rendering.

## Stop URL Patterns from Growing Without Limit

A site can expose far more URLs than it has useful pages. Filters, sort orders, calendars, and session parameters can keep generating URLs for overlapping or empty content. **Faceted navigation** lets visitors combine filters, such as size and color. Those combinations can create a very large set of crawlable URLs.[^facets-engineer]

Consider a catalog with these routes:

| URL pattern | Decision to make |
| --- | --- |
| `/shoes/` | Keep the main collection discoverable and accessible. |
| `/shoes/?color=blue` | Decide whether this filtered collection deserves its own search landing page. |
| `/shoes/?color=blue&sort=price&session=abc` | Examine whether sorting and session state are producing unnecessary variants. |

Decide which filters deserve search landing pages before applying broad parameter blocks. A filter can represent a useful resource. Keep the combinations the site intentionally publishes discoverable and accessible, then control variants that add no useful search destination.

Use consistent URL construction for filters intended to be crawled. Avoid duplicate filter combinations and endless pagination. Google recommends a real `404` for empty or nonsensical filter combinations and nonexistent pagination URLs.[^facets]

A canonical annotation can help consolidate duplicate variants and may reduce crawling of those variants over time. It does not prevent Google from fetching those URLs. A `noindex` rule requires a fetch before it can be processed, so it does not prevent the initial crawling cost.[^facets][^noindex]

For catalog-specific choices, see [Ecommerce SEO](../../ecommerce-seo/). For decisions about duplicate resources, see [canonicalization](../#canonicalization-align-duplicate-urls).

## Understand When Crawl Budget Matters

Google describes crawl budget through two interacting constraints: **crawl capacity**, the load the site can support, and **crawl demand**, how much its systems want to fetch. Fast, reliable responses help capacity. Popularity and the need to revisit updated pages affect demand.[^budget-engineer]

Current Google documentation describes capacity as shared across its crawlers, while demand differs by crawler. Adding server capacity alone cannot create demand. Blocking one set of URLs does not guarantee that Google will immediately use the saved capacity for another set.[^budget]

Investigate crawl budget when important pages remain unfetched, updates are picked up too slowly, or large volumes of unnecessary URLs compete for resources. Large and rapidly changing sites are the main candidates. Patrick Stox's practitioner guidance also starts with observable crawling problems and anomalies in Crawl Stats.[^budget][^stox]

An increase in requests shows a change in crawling activity. Google explicitly distinguishes crawl rate from ranking signals. Judge results by whether the intended pages are fetched successfully and important updates are picked up.[^budget-engineer]

## Diagnose Crawlability with Evidence

Start with an affected URL and the failure you need to explain. Then check whether the same problem affects other URLs with the same template, directory, or parameter pattern.

| Evidence | What it helps establish | Limit |
| --- | --- | --- |
| **A site crawl** | Whether that crawler can follow the site's links and which responses it encounters. | Results depend on its starting URLs, rendering, permissions, and settings. |
| **Server and CDN logs** | Requests recorded at each serving layer, including destinations, times, and responses. | Verify crawler identity and check which requests the logging setup captures. |
| **Search Console Crawl Stats** | Google's reported request activity, response patterns, and host problems. | Aggregate activity does not explain every individual URL's outcome. |
| **URL Inspection** | Google's stored information about one URL and a separate test of its current availability. | A live test does not prove Google has indexed the current version. |

Use these sources together to combine request-level investigation with Google's reporting tools.[^stox][^crawl-stats][^inspection]

A live URL Inspection test can check current access and rendering. It does not check for a sitemap entry or referring page, and it cannot predict Google's canonical choice. Use the indexed report and subsequent crawl evidence to check what Google has actually processed.[^inspection]

Before counting requests as Googlebot traffic, verify their identity. A user-agent string alone is insufficient. Google documents verification through its published crawler IP ranges or reverse DNS followed by a matching forward lookup. Distinguish automatic crawls from user-triggered inspection requests.[^verify]

Group verified requests in the logs by URL pattern and response status. Compare important content with filtered variants, redirects, and errors. Check whether the logs include CDN cache hits before assuming the origin server's records capture all requests. Record the observation window and deployment time so later comparisons remain meaningful.

Use these observations to choose the next step:

- **An important page is missing from a link-following crawl:** inspect its incoming links and rendered navigation, then compare the content inventory and sitemap.
- **Requests fail or slow across a section:** inspect shared server rules, crawl restrictions, redirects, and resource dependencies.
- **Google has fetched the intended content but it remains absent from search:** continue with [indexing](../../how-google-search-works/indexing/), directives, and canonical selection.

## Verify the Result After a Change

Retest representative allowed and excluded URLs after changing links, templates, server rules, or `robots.txt`. Include important pages near the boundary of a new rule and the resources they need to render.

Then review subsequent requests. A successful fix should produce the intended access behavior without cutting off useful content. After cleaning up URL patterns, compare them across equivalent observation windows. For delayed updates, check when the changed pages are fetched again. Confirm indexing separately.

[Google Crawling](../../how-google-search-works/crawling/) explains the search engine's discovery and scheduling mechanisms. The publisher's responsibility is to expose a coherent set of URLs, provide reliable access, and verify what crawlers encounter.

## Evidence and Interpretation

The implementation guidance follows Google's documented controls and reporting behavior. The diagnostic workflow is a practical synthesis.

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse's `WWWDocInfo` documents separate fields for robots blocking, an observed `noindex` rule, and crawl time. These fields support treating access, indexing directives, and observed fetching as distinct states. They do not disclose current scheduling weights.[^internal]

Google's sitemap-scheduler patent describes URL discovery and scheduling using publisher-supplied information. Its proposed mechanisms provide historical design evidence. Current sitemap guidance specifies which fields Google says it uses today.[^patent]

Court-released testimony describes user data as a possible input to a search engine's crawl priorities. That evidence does not identify Google's current scheduler or a publisher-controlled way to force recrawling.[^court]

</details>

[^links]: [Google: Link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).
[^sitemap-overview]: [Google: Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).
[^sitemap-build]: [Google: Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
[^robots-spec]: [Google: How Google interprets the robots.txt specification](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec).
[^parser]: [Google's robots.txt parser and matcher](https://github.com/google/robotstxt).
[^robots-intro]: [Google: Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro).
[^noindex]: [Google: Block Search indexing with noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing).
[^http]: [Google: How HTTP status codes affect crawling and downstream processing](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
[^javascript]: [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics).
[^facets-engineer]: [Gary Illyes: Crawling December, faceted navigation](https://developers.google.com/search/blog/2024/12/crawling-december-faceted-nav).
[^facets]: [Google: Managing crawling of faceted navigation URLs](https://developers.google.com/crawling/docs/faceted-navigation).
[^budget-engineer]: [Gary Illyes: What crawl budget means for Googlebot](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot).
[^budget]: [Google: Optimize your crawl budget](https://developers.google.com/crawling/docs/crawl-budget).
[^stox]: [Patrick Stox: When should you worry about crawl budget?](https://ahrefs.com/blog/crawl-budget/).
[^crawl-stats]: [Google Search Console: Crawl Stats report](https://support.google.com/webmasters/answer/9679690).
[^inspection]: [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289).
[^verify]: [Google: Verify requests from Google crawlers and fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests).
[^internal]: [Content Warehouse: WWWDocInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.WWWDocInfo.html), especially `isRoboted`, `seenNoindex`, and `crawlTime`.
[^patent]: [Google patent US7769742B1: Web crawler scheduler that utilizes sitemaps from websites](https://patents.google.com/patent/US7769742B1/en).
[^court]: [DOJ closing presentation, Scale and Quality, slide B-55](https://www.justice.gov/d9/2024-05/421633.pdf#page=55), reproducing Giannandrea testimony at 2207:7-9.
