# International SEO

**A technically valid international site can still target the wrong vocabulary, offer, and search task.** Fix those mismatches before treating hreflang as the solution to weak performance.

In one controlled ecommerce test, SearchPilot reported an approximate 24% increase in organic traffic after replacing UK clothing terms with US equivalents on US product pages.[^localization-test] The outcome could include ranking and click-through effects; it is not a benchmark for every market. Its useful lesson is direct: shared language does not guarantee shared search vocabulary.

## Decide What Must Change for the Market

| Difference | SEO decision |
| --- | --- |
| Searchers use different terminology | Research local queries and rewrite the relevant language |
| The same words imply a different task | Adapt the resource to the target results and intent |
| Products, prices, delivery, or support differ | Give the audience an accurate market-specific offer |
| The need and offer are genuinely shared | Consider a language-wide resource |
| Only part of the catalog or content is available | Publish the useful subset and map actual equivalents |

Google's disclosed Topicality systems include document terms and semantic matching, making target-market relevance a substantive ranking issue.[^kim] The Search team also explains that result language can differ from device, browser, query, and display-language settings.[^multilingual] Country, language, and user need should therefore remain separate research dimensions.

[International Markets & Localization](./international-markets-and-localization/) covers the content and commercial decisions.

## Use Hreflang to Connect Real Alternatives

**Hreflang cannot make an irrelevant translation useful.** It describes localized alternatives after the resources exist. Internal Google documentation represents localized alternate URLs used during serving according to language and regional preferences.[^alternate]

Create the appropriate resource, make it accessible, and then connect its equivalents. A French product page and an English version of that product can be alternatives. A French category suggested because the product is unavailable may be useful while serving a different task.

[International Architecture & Hreflang](./international-architecture-and-hreflang/) explains reciprocal relationships, partial sets, fallback behavior, and canonical interactions.

## Diagnose the Wrong Regional URL

When the wrong version appears, check more than the tags:

1. Is the intended version accessible and indexed?
2. Does its content and offer fit the target query and market?
3. Has canonical selection consolidated it unexpectedly?
4. Are the correct equivalents connected reciprocally?
5. Do navigation and locale choice let users reach the intended version directly?

An unexpected URL is evidence of a selection problem, not proof that hreflang alone failed.

## Keep Locale Choice and Fulfillment Working

Preserve explicit user choice. A visitor's country does not establish their language or the market they are researching. Suggest an appropriate version without making the others unreachable.

When switching locales, keep the same task where an equivalent exists. If it does not, explain the available alternative. `x-default` can identify a deliberate fallback, such as a selector; it is optional and does not inherently mean the homepage.[^x-default]

Test the whole journey, including forms, checkout, confirmation, and support. A localized landing page that hands the customer into the wrong market's purchase flow has not completed the work.

## Measure the Market and the Resource Separately

Join Search performance to each page's intended language and market, then inspect query, country, device, and business outcome. Search Console provides country and page dimensions, but no general user-language dimension.[^search-api]

A French page receiving Canadian traffic may be correct. Decide from the query, offering, and task. Compare market launches against their actual demand, catalog coverage, and operating capacity rather than expecting each translation to repeat the source market's traffic.

[^localization-test]: SearchPilot, [SEO impact of localization: swapping UK and US English](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-localising-product-content-for-us-site), March 23, 2021. One controlled ecommerce product-page test; approximate 24% organic-traffic uplift. Traffic can reflect ranking and/or CTR; page count, duration, and estimate interval undisclosed.
[^kim]: US DOJ, [PXR0356: Hyung-Jin Kim interview notes](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025, p. 1. Anchors, Body, and Clicks in query-dependent Topicality, alongside learned semantic systems.
[^multilingual]: Sunny Nahar, Ali Tawfiq, and Danny Sullivan, [How Google Search handles multilingual searches](https://developers.google.com/search/blog/2023/09/multilingual-searches), September 8, 2023. Direct Search-team explanation; no current ranking weights.
[^alternate]: Content Warehouse, [CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html), `localizedAlternateName`. Internal schema evidence of localized alternate serving; current selection weights are not provided.
[^x-default]: Gary Illyes, [How x-default can help you](https://developers.google.com/search/blog/2023/05/x-default), May 8, 2023. Fallback and potential URL-discovery behavior.
[^search-api]: Google Search Console API, [Search Analytics: query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query), checked October 2, 2026. Reporting dimensions and extraction contract.
