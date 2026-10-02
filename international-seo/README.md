# International SEO

International SEO connects language and market needs to useful localized resources. It decides which versions should exist, what each must change, how equivalent versions relate, and how to maintain them as the business evolves.

**A language, a country, a commercial market, and a URL are different dimensions.** English can serve several markets; one market can need several languages. Treating those dimensions as interchangeable creates unsuitable pages and confusing targeting.

## Two International Workflows

| Area | Reader job |
| --- | --- |
| [International Markets & Localization](./international-markets-and-localization/) | Decide which audiences to serve and what their resources must contain. |
| [International Architecture & Hreflang](./international-architecture-and-hreflang/) | Map localized resources to URLs and maintain their alternate relationships. |

[Keyword Research](../keyword-research/) supplies market-specific demand and intent research. [SEO Content](../seo-content/) owns production quality. [Technical SEO](../technical-seo/) implements crawl, canonical, redirect, and annotation behavior after the resource decisions are clear.

## Start With the Market's Actual Task

Establish whether the organization can serve the target audience: products or services, fulfillment, support, prices, policies, and relevant expertise. Then research how that audience searches and what a useful resource must resolve.

Translation expresses meaning in another language. Localization adapts the resource to the audience's task and market conditions. A translated product page still fails if the product cannot be delivered or its purchase terms describe another market.

Use a distinct locale resource when those differences justify one. A language-wide resource can be sufficient when the audience's needs and the offer remain shared across countries.

## Expect Multilingual Search Behavior

Google's Search team explains that result language can differ from a user's browser, device, Search display setting, or query language.[^multilingual] Country alone therefore cannot identify the language a user needs.

The Search Quality Rater Guidelines also distinguish task locale and user location, recognizing that expectations can vary by language and region.[^raters] This is an evaluation framework, not an algorithmic weighting formula.

Research in multilingual answer retrieval studies how relevant material can be retrieved across languages.[^lareqa] It supports a richer model than sealed language silos, without establishing how a current public Search feature ranks a particular page.

Research each market's queries and results. Preserve explicit user choice when language or region is inferred.

## Map Resources Before Adding Hreflang

Give each content entity a stable identity and record its valid locale versions. Some versions will be full equivalents; others may be unavailable, planned, or intentionally absent.

Hreflang describes localized alternatives. It cannot supply missing translation, market accuracy, or a useful destination. Do not map every missing page to a locale homepage just to fill the table.

An internal Google document schema independently represents webmaster-provided localized alternates used during serving according to regional and language preferences.[^alternate] This corroborates the relationship model while leaving current acceptance and selection behavior partly undisclosed.

[International Architecture & Hreflang](./international-architecture-and-hreflang/) covers the operational contract and validation process.

## Make Locale Choice Usable

Let users reach and select the relevant resource directly. Preserve the current task when an equivalent locale version exists; explain the available alternatives when it does not.

Gary Illyes describes `x-default` as a fallback for unsupported language or region combinations, including a selector page.[^x-default] A useful selector is a legitimate resource, but it does not replace the actual localized pages.

Use inferred locale to make a helpful recommendation. Avoid a routing loop that repeatedly overrides the user's explicit choice or prevents access to another version.

## Govern Changes Across Locales

Assign ownership for source changes, translation, market facts, URLs, and alternate sets. A source page can change while its localized versions remain stale; a product can leave one market while staying available elsewhere.

Maintain a locale-resource registry with the entity, URL, language, market, lifecycle state, owner, alternate set, and last validation. Update user navigation and technical annotations when resources launch, move, merge, or retire.

[SEO Migrations & Change Management](../seo-strategy/seo-migrations-and-change-management/) provides the broader release and recovery process.

## Measure Locale Resources and Observed Markets Separately

Join page-level search data to the locale registry, then inspect country, query, device, and outcomes. Search Console's API exposes country and page dimensions but no general user-language dimension.[^search-api]

A French URL receiving visits from Canada may be serving its intended audience or exposing a market mismatch. Determine which by checking the query, offer, and customer's task.

Use [SEO Analytics & Measurement](../seo-analytics/) for counting rules and causal claims. International reporting should show whether the right audience reaches an accurate resource and can complete a useful outcome.

[^multilingual]: Sunny Nahar, Ali Tawfiq, and Danny Sullivan, [How Google Search handles multilingual searches](https://developers.google.com/search/blog/2023/09/multilingual-searches), September 8, 2023. Direct Search-team explanation; no current ranking weights.
[^raters]: Google, [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), 2025 edition, §12.3, checked October 2, 2026. Locale and user-location evaluation concepts.
[^lareqa]: Google Research, [LAReQA: Language-Agnostic Answer Retrieval from a Multilingual Pool](https://research.google/pubs/lareqa-language-agnostic-answer-retrieval-from-a-multilingual-pool/), EMNLP, 2020. Research benchmark, not proof of a deployed web-ranking formula.
[^alternate]: Content Warehouse, [CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html), `localizedAlternateName`. Internal schema evidence of localized alternate serving; current selection weights are not provided.
[^x-default]: Gary Illyes, [How x-default can help you](https://developers.google.com/search/blog/2023/05/x-default), May 8, 2023. Fallback and potential URL-discovery behavior.
[^search-api]: Google Search Console API, [Search Analytics: query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query), checked October 2, 2026. Reporting dimensions and extraction contract.
