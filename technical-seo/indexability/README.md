# Indexability

Indexability describes whether a resource is technically eligible to appear in search and whether the publisher allows it to be indexed. A crawlable page can still be excluded from the index. A page can also meet every technical requirement and remain unindexed because Google makes additional indexing decisions.[^requirements]

The publisher's job is to make the intended state unambiguous. Pages intended for Search should be accessible, return usable content, and carry no exclusion directive. Public pages intended for exclusion should expose a supported `noindex` rule. Private pages should use real access protection.

## Meet the Technical Eligibility Requirements

Google currently lists three minimum technical requirements for ordinary Search eligibility:[^requirements]

| Requirement | What to verify |
| --- | --- |
| **Googlebot can access the page** | The URL and required resources are not unintentionally blocked from crawling. |
| **The server returns a successful `200` response** | The response represents a working page rather than a redirect, client error, or server error. |
| **The page has indexable content** | Google receives a supported content type and usable content it can process. |

Meeting all three makes a resource eligible for consideration; Google still decides whether to index it.[^requirements]

Google can index HTML and many other text, document, image, video, and structured formats. The response `Content-Type` and the content Google receives help determine how the resource is processed.[^file-types]

Detailed crawler access belongs to [Crawlability](../crawlability/). Detailed response behavior belongs to [Redirects and Status Codes](../redirects-and-status-codes/). Google's later processing and selection decisions belong to [How Google Search Works: Indexing](../../how-google-search-works/indexing/).

## Use `noindex` to Exclude a Public Page

For an HTML page that should remain accessible to visitors while staying out of Google Search, place a supported `noindex` rule in the document's `<head>`:[^noindex]

```html
<meta name="robots" content="noindex">
```

Google drops the page from Search after Googlebot crawls the resource and processes the directive. A Google-specific rule can target Googlebot instead of all search crawlers that support `noindex`.[^noindex]

For non-HTML resources or server-managed rules, send the directive as an HTTP response header:[^robots-meta]

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
X-Robots-Tag: noindex
```

The robots meta tag and `X-Robots-Tag` have the same `noindex` effect when Google can access and process the resource. `X-Robots-Tag` is especially useful for files such as PDFs that have no HTML `<head>`.[^noindex][^robots-meta]

Google's default `all` rule places no indexing or serving restrictions. Explicitly allowing indexing only removes a publisher restriction; Google still decides whether to include the resource.[^robots-meta][^requirements]

## Keep Crawl Blocking Separate from Index Exclusion

> [!IMPORTANT]
> Google must fetch a resource before it can read a `noindex` rule. If `robots.txt` blocks the URL, Google may never see the directive. The blocked URL can still appear in Search based on information from elsewhere, such as links to the URL.[^noindex][^robots]

![A blocked URL keeps its noindex directive unseen; allowing a fetch lets Google read and process the exclusion](../../z-assets/images/crawl-access-and-noindex.svg)

The diagram follows a public page with `noindex`. Allowing access makes the directive readable when Google fetches the page; it does not schedule an immediate crawl.

| Goal | Appropriate control |
| --- | --- |
| Reduce or prevent crawler requests to a URL path | `robots.txt` crawl rules |
| Keep an accessible public resource out of Google Search | `noindex` while allowing Googlebot to fetch it |
| Keep confidential material unavailable to unauthenticated visitors | Authentication or another access restriction |
| Permanently remove a resource that no longer exists | An appropriate unavailable HTTP response; see Redirects and Status Codes |

`noindex` inside `robots.txt` is not supported by Google. Google's Search team retired the old unsupported behavior and recommends supported indexing controls instead.[^noindex][^unsupported-robots]

[Crawlability](../crawlability/) covers `robots.txt` syntax, discovery, and crawler access in depth.

## Protect Private Content with Access Control

An indexing directive does not secure a resource. Anyone who can reach a public `noindex` URL can still load the content.

Use authentication or another server-side access restriction for private account pages, confidential files, internal tools, and similar material. Google's removal guidance lists password protection as a permanent way to keep content from appearing in Search while also restricting access.[^removals]

For content that has already appeared in Search and needs urgent suppression, Search Console's Removals tool can temporarily hide a result while the permanent control is implemented. Google describes these removals as temporary, lasting about six months.[^removals]

## Check the Version Google Actually Indexes

Google uses the mobile version of a page for indexing. Sites that serve different mobile and desktop output should keep robots meta directives equivalent across both versions. A mobile-only `noindex` can cause a page intended for Search to disappear from the index.[^mobile]

Rendering can also change the directives or content Google receives. When JavaScript controls metadata or page content, compare the initial response with the rendered page. [JavaScript SEO](../javascript-seo/) owns those rendering mechanics.

For shared templates and CMS settings, test representative pages after deployments. Common accidental exclusion patterns include:

- a staging `noindex` rule shipped to production
- an `X-Robots-Tag: noindex` added at the server or CDN layer
- a mobile template with different robots directives
- a framework or rendering path that changes the search-visible content or metadata
- a rule applied to an entire directory when only a subset should be excluded

## Diagnose the Reason a URL Is Not Indexed

Start with the specific state Google reports instead of treating every absent URL as the same problem.

Search Console's **URL Inspection** separates Google's stored information about an indexed URL from a live test of the current page. A successful live test shows that the current page can pass the tested conditions. It does not prove that Google has processed that version, indexed it, or selected it as canonical.[^inspection]

The **Page Indexing** report groups site-wide reasons for indexed and non-indexed URLs. Google explicitly notes that a non-indexed URL can be correct, such as an intentional `noindex`, a duplicate, or a removed page.[^page-indexing]

Use the reported state to route the problem to the right system:

| Observed state | First place to investigate |
| --- | --- |
| Google has not discovered or fetched the URL | Internal discovery, sitemap exposure, crawler access, and [Crawlability](../crawlability/) |
| `noindex` is detected unexpectedly | Page HTML, response headers, CMS settings, mobile output, and shared templates |
| Fetch returns a redirect, `4xx`, `5xx`, or another unintended response | [Redirects and Status Codes](../redirects-and-status-codes/) |
| Search-visible content or metadata differs after rendering | [JavaScript SEO](../javascript-seo/) |
| Google reports a duplicate or selects another canonical | [Canonicalization](../canonicalization/) |
| **Crawled - currently not indexed** after publisher controls are correct | Google's [indexing decisions](../../how-google-search-works/indexing/), then content/relevance investigation where appropriate |

Google defines **Crawled - currently not indexed** as a page it crawled but did not index; it may or may not be indexed later, and Google says another crawl submission is unnecessary for that status.[^page-indexing]

This boundary matters. Fixing a real access, response, directive, rendering, or duplicate problem can restore technical eligibility. There is no publisher directive that forces Google to select an otherwise eligible page for its index.

## Indexing Requests Do Not Override Eligibility or Selection

URL Inspection can request indexing for an individual eligible page. Google states that a successful request does not guarantee inclusion.[^inspection]

The **Indexing API** is specialized. Google currently permits it only for pages containing `JobPosting` or `BroadcastEvent` embedded in a `VideoObject`. It is not a general-purpose API for submitting ordinary web pages.[^indexing-api]

For ordinary pages, keep discovery paths, sitemaps, access, responses, directives, rendering, and canonical signals correct. Google then decides when to crawl and whether to index the resource.

## Interpret Indexing Ratios in Context

The Page Indexing report includes intentionally excluded URLs, duplicates, redirects, errors, and pages Google has not selected. A high count of non-indexed URLs does not establish one technical problem.[^page-indexing]

Google engineer Gary Illyes has also said that having many intentionally `noindex` pages does not by itself cause unintended crawling or indexing effects. Diagnose whether the specific URLs have the intended state instead of targeting an arbitrary indexed-to-unindexed ratio.[^office-hours]

## Verify Changes After Deployment

After changing indexing controls:

1. Fetch representative URLs without a logged-in session.
2. Check the HTTP status and response headers.
3. Inspect the raw and rendered robots directives where JavaScript is involved.
4. Use URL Inspection's live test to confirm the deployed state.
5. Allow Google to recrawl and process the URL.
6. Recheck the indexed state separately.

If a `noindex` page still appears in Search immediately after the change, Google may not have recrawled it yet. Google's `noindex` documentation recommends checking the current rule and allowing or requesting recrawling so the directive can be processed.[^noindex]

## Evidence and Interpretation

Google's current technical documentation establishes the publisher controls and Search Console behaviors on this page. Independent implementation data and practitioner diagnostics corroborate the distinction between crawl permission and index directives.[^http-archive][^stox]

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse's `WWWDocInfo` separately records robots blocking, observed `noindex`, crawl time, and other serving directives. `CompositeDoc` separately records duplicate and forwarding relationships. These internal structures support treating crawling, directives, and duplicate handling as distinct states without revealing current decision weights.[^internal]

Court-released engineer evidence describes crawled titles and bodies as stored Search-index content and distinguishes them from later query-time information. Google's Percolator research separately documents large-scale processing used to create the Google web search index. Together they support keeping publisher eligibility separate from Google's internal index construction and later Search decisions.[^court][^percolator]

Google's representative-document patent describes duplicate processing and representative selection in a crawler/index architecture. It supports the boundary with Canonicalization and Google Indexing; patent publication does not establish the exact current production mechanism.[^patent]

</details>

[^requirements]: [Google Search technical requirements](https://developers.google.com/search/docs/essentials/technical).
[^file-types]: [Google: File types indexable by Google](https://developers.google.com/search/docs/crawling-indexing/indexable-file-types).
[^noindex]: [Google: Block Search indexing with noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing).
[^robots-meta]: [Google: Robots meta tag and X-Robots-Tag specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).
[^robots]: [Google: Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro).
[^unsupported-robots]: [Gary Illyes: A note on unsupported rules in robots.txt](https://developers.google.com/search/blog/2019/07/a-note-on-unsupported-rules-in-robotstxt).
[^removals]: [Google: Remove a page hosted on your site from Google](https://developers.google.com/search/docs/crawling-indexing/remove-information).
[^mobile]: [Google: Mobile-first indexing best practices](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing).
[^inspection]: [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289).
[^page-indexing]: [Google Search Console: Page indexing report](https://support.google.com/webmasters/answer/7440203).
[^indexing-api]: [Google: How to use the Indexing API](https://developers.google.com/search/apis/indexing-api/v3/using-api).
[^office-hours]: [Google SEO Office Hours, November 2022](https://developers.google.com/search/blog/2022/11/november-office-hours).
[^http-archive]: [HTTP Archive: 2025 Web Almanac SEO chapter](https://almanac.httparchive.org/en/2025/seo).
[^stox]: [Patrick Stox: Indexed, though blocked by robots.txt](https://ahrefs.com/blog/indexed-though-blocked-by-robots-txt/).
[^internal]: [Content Warehouse: WWWDocInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.WWWDocInfo.html) and [CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html).
[^court]: [DOJ PXR0356: February 2025 interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), printed page 3, Search Index.
[^percolator]: [Google Research: Large-scale Incremental Processing Using Distributed Transactions and Notifications](https://research.google/pubs/large-scale-incremental-processing-using-distributed-transactions-and-notifications/).
[^patent]: [Google patent US7984054B2: Representative document selection for duplicate documents](https://patents.google.com/patent/US7984054B2/en).
