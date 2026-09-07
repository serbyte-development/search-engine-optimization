# Redirects and Status Codes

Redirects and HTTP status codes tell clients what happened when they requested a URL and what should happen next. For Technical SEO, the response should match the resource's actual state: a working page should return success, a moved resource should redirect, a removed resource should return an unavailable response, and a temporary server failure should report a server error.

That response becomes input to crawling, indexing, and canonicalization. Google documents different downstream behavior for successful responses, permanent and temporary redirects, client errors, and server errors.[^http]

## Return a Status That Matches the Resource State

Use the response family that describes what the server actually did:

| Resource state | Typical response | Search behavior |
| --- | --- | --- |
| Working page with content | `200` | Google can pass the received content to downstream processing. Indexing is not guaranteed. |
| Permanently moved | `301` or `308` | Google follows the redirect and treats the target as a strong processing/canonical signal. |
| Temporarily moved | `302`, `303`, or `307` | Google follows the redirect without using it as the same strong canonical signal as a permanent move. |
| Removed with no replacement | `404` or `410` | Google does not index the returned content and removes an already indexed URL over time. |
| Temporarily overloaded or unavailable | `500`, `502`, `503`, or `429` | Google slows crawling; persistent server errors can eventually remove affected URLs from the index. |

Google treats most `4xx` responses, except `429`, as content that does not exist. `429` is treated like a server-overload response. A `2xx` response only makes received content available for processing.[^http]

`304 Not Modified` is a special `3xx` response that is not a URL redirect. It tells Google's crawler that the content is unchanged from the previous crawl.[^http]

## Use Permanent Redirects for Permanent Moves

When a resource has permanently moved and the old URL should no longer remain a destination, use a server-side permanent redirect when possible. Google documents `301` and `308` as permanent redirects and uses them as strong signals that the redirect target should be processed and shown as the canonical destination.[^redirects][^http]

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-url
```

Use permanent redirects for cases such as:

- a page moving to a new URL
- HTTP to HTTPS consolidation
- hostname changes
- domain migrations
- merged or consolidated resources where a relevant replacement exists

The redirect destination should represent the old resource closely enough to be useful to the visitor. Redirecting unrelated removed URLs to a homepage or another irrelevant page can be treated as a soft 404.[^moves]

[Canonicalization](../canonicalization/) covers how permanent redirects participate in preferred-URL signaling. This page owns the HTTP behavior and lifecycle decision.

## Use Temporary Redirects When the Source Should Remain the Main URL

Use a temporary redirect when the alternate destination is genuinely temporary and the original URL should remain the durable resource.

Google treats `302`, `303`, and `307` as temporary redirect responses. Googlebot follows them, but the indexing pipeline does not use them as the same strong canonical signal as a permanent redirect.[^redirects][^http]

Typical temporary cases include maintenance routing, short-lived promotions, experiments, or other situations where the original URL will resume normal service.

The HTTP standards distinguish `301` from `308` and `302` from `307` partly through method-preservation semantics. Google Search currently treats `301` and `308` equivalently for redirect permanence, and `302` and `307` equivalently as temporary redirects.[^http]

Choose the response that accurately describes the application behavior. Do not select a temporary status merely because it feels safer for SEO.

## Prefer Server-Side Redirects

Google recommends server-side redirects when they are technically possible because they can be interpreted before rendering.[^redirects]

Google can also interpret:

- instant `meta refresh` and HTTP refresh as permanent redirects
- delayed refresh redirects as temporary redirects
- JavaScript `location` redirects after rendering

JavaScript redirects depend on Web Rendering Service execution. If rendering fails, Google may never observe the redirect. Use them when the platform cannot provide a server-side or supported refresh redirect.[^redirects]

[JavaScript SEO](../#javascript-seo-verify-the-rendered-page) covers rendering behavior beyond the redirect itself.

## Redirect Directly to the Final Destination

A redirect chain occurs when one redirect points to another redirect before reaching the final content URL.

```text
/old-a -> /old-b -> /old-c -> /final
```

Googlebot generally follows up to 10 redirect hops for ordinary web content, but Google's site-move guidance recommends redirecting directly to the final destination. When a chain cannot be avoided, Google recommends keeping it low, ideally no more than three hops and fewer than five.[^http][^moves]

Long chains add latency for users and crawlers. They also create more places for a bad target, loop, expired rule, or server failure to interrupt the path.

A redirect loop never reaches a final resource:

```text
/a -> /b -> /a
```

Search Console reports redirect errors for chains that are too long, loops, invalid destinations, empty destinations, or redirect paths that exceed URL limits.[^page-indexing]

## Return `404` or `410` When a Resource Is Gone

If a URL no longer has a useful replacement, return a genuine unavailable response instead of manufacturing a redirect.

Google currently treats `404 Not Found` and `410 Gone` the same way for Search: the content is not used, and an already indexed URL is removed over time.[^http][^404]

A custom 404 page can still help visitors find relevant navigation or search options. The HTTP response should remain `404` when the requested resource does not exist.

Many 404s are normal. Google says 404 errors do not inherently harm a site's indexing or ranking, and there is no need to redirect every nonexistent or mistyped URL.[^404]

Redirect when a meaningful replacement exists. Return `404` or `410` when it does not.

## Avoid Soft 404s

A **soft 404** occurs when the response technically indicates success or a redirect, but the returned experience looks like missing or irrelevant content to Google.

Common patterns include:

- an error template returning `200 OK`
- an empty or near-empty page returning `200`
- many deleted URLs redirecting to an unrelated homepage
- redirects to destinations that do not satisfy the old resource's purpose

Google may classify these responses as soft 404s instead of treating them as working pages or meaningful moves.[^http][^page-indexing][^moves]

Fix the underlying mismatch. Return a real unavailable status for a missing resource, redirect to a relevant replacement when one exists, or restore useful content when the page is supposed to remain live.

## Use `5xx` and `429` for Temporary Server Failure

Server errors communicate that the resource may still exist but cannot currently be served successfully.

Google treats `5xx` and `429 Too Many Requests` as server errors. These responses cause crawling to slow temporarily. Already indexed URLs can remain indexed during a temporary outage, but URLs that persistently return server errors may eventually be removed.[^http]

Google Search engineer Gary Illyes specifically advises against using `403` or `404` responses to throttle Googlebot. When crawl rate must be reduced because the server is overloaded, `500`, `503`, or `429` are appropriate temporary signals.[^rate-limit]

Use `503 Service Unavailable` for genuine temporary unavailability rather than returning a `200` error page. Restore a successful response once the service is healthy so crawling can recover.[^http]

## Treat Site Migrations as a Coordinated Redirect Workflow

A site migration combines redirects with canonicalization, internal links, sitemaps, crawl access, server capacity, and monitoring. Redirects are the URL-lifecycle layer inside that broader workflow.

Before launch, map old URLs to relevant new destinations. Then:[^moves]

1. activate server-side permanent redirects
2. point each old URL as directly as possible to its final new destination
3. update canonicals, internal links, and sitemaps to the new URL set
4. remove temporary `noindex` or crawl blocks used during staging
5. test representative mappings and monitor errors

For domain or subdomain moves, Google's Change of Address tool can supplement the technical implementation. It is not required for path-only moves, HTTP-to-HTTPS changes, or switching between `www` and non-`www` on the same domain.[^moves]

Google recommends keeping migration redirects for as long as possible, generally at least one year, so its systems can recrawl old URLs and transfer signals. Keeping useful redirects indefinitely can also help visitors following old links.[^moves]

## Diagnose Response Problems from the First Failing Hop

Start with the requested URL and inspect each response until the final destination or failure.

| Observation | First checks |
| --- | --- |
| Intended page returns `200` with an error message | Application routing, error template, upstream API response, and soft-404 behavior |
| Permanent move returns `302` | Whether the move is actually temporary and whether the server rule uses the intended code |
| Redirect ends on `404` or `5xx` | Destination mapping, deployment state, host configuration, and downstream redirects |
| Redirect loop | Competing application, CDN, HTTPS, hostname, or CMS rules |
| Long redirect chain | Legacy rules, repeated migrations, protocol/hostname hops, and old intermediate URLs |
| Unexpected `5xx` or `429` | Server capacity, origin/CDN health, rate limits, and deployment errors |
| Removed URL returns `200` | Error-handling route and status code emitted by the application |

Search Console's Page Indexing report distinguishes server errors, redirect errors, 404s, and soft 404s. URL Inspection can help compare Google's stored state with the current live response for a specific URL.[^page-indexing][^inspection]

For request-level evidence, use server and CDN logs alongside a crawler or HTTP client that records every hop and status. Check that your monitoring includes cached responses as well as origin requests.

## Verify the Result After a Change

After changing redirects or response behavior:

1. request representative URLs without a logged-in session
2. record every status code and `Location` header in the path
3. confirm the final destination returns the intended content and successful response
4. check that internal links and sitemaps no longer depend on unnecessary redirects
5. test deleted URLs for genuine `404` or `410` responses
6. monitor Search Console and logs as Google recrawls the affected URLs

For migrations, also monitor old and new URL sets, server capacity, crawl errors, and Search visibility while Google's systems process the move.[^moves]

## Evidence and Interpretation

Current Google crawling and Search documentation establishes the response behavior and redirect guidance on this page. Historical internal and patent evidence independently shows that Google's crawling/indexing systems represent redirect events, redirect chains, and permanent-versus-temporary redirect relationships, but it does not establish the current production formula or signal weights.[^internal][^patent]

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse documents redirect events that can originate from HTTP, scripts, refresh headers, and other client navigations. It also contains redirect-chain and raw-redirect structures. These internal schemas establish that redirects are represented explicitly across fetching/rendering/indexing systems without proving current ranking effects.[^internal]

Google's historical duplicate-document patent distinguishes permanent redirects from temporary redirects inside a crawler/index architecture. It documents permanent redirect information being stored and used differently from temporary redirects. The patent is historical mechanism evidence; current Google documentation governs publisher recommendations.[^patent]

Google-authored web-crawling research treats HTTP fetching, failures, redirects, and duplicate handling as core crawler concerns. It provides system context rather than a current publisher status-code contract.[^research]

</details>

[^http]: [Google: How HTTP status codes affect Google's crawlers](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes).
[^redirects]: [Google: Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects).
[^moves]: [Google: Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
[^404]: [Google Search Console: 404 errors](https://support.google.com/webmasters/answer/2445990).
[^page-indexing]: [Google Search Console: Page indexing report](https://support.google.com/webmasters/answer/7440203).
[^inspection]: [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289).
[^rate-limit]: [Gary Illyes: Don't use 403s or 404s for rate limiting](https://developers.google.com/search/blog/2023/02/dont-404-my-yum).
[^internal]: [Google Content Warehouse API reference](https://google-api-content-warehouse.hexdocs.pm/0.2.0/api-reference.html), including `HtmlrenderWebkitHeadlessProtoRedirectEvent`, `IndexingConverterRawRedirectInfo`, and `IndexingConverterRedirectChain`.
[^patent]: [Google patent US7627613B1: Duplicate document detection in a web crawler system](https://patents.google.com/patent/US7627613B1/en).
[^research]: [Google Research: Web Crawling](https://research.google/pubs/web-crawling/).

