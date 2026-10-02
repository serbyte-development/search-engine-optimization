# International Architecture & Hreflang

**Hreflang describes equivalent localized URLs and their intended language or region relationship. It does not supply the relevance the page lacks.** Google's internal document model represents localized alternate URLs used during serving according to regional and language preferences.[^alternate]

When a regional page performs poorly, separate two questions: is the resource competitive for that market, and is Google selecting the intended version? Hreflang addresses the relationship between versions. [Market research and localization](../international-markets-and-localization/) address what each version needs to say and do.

## Connect Equivalent Resources

Map each content or product entity to its live localized versions. A guide and its French equivalent can share an alternate set. A general French category is not automatically the alternate of an unavailable English product.

Country domains, subdomains, and subdirectories create different deployment, brand, and maintenance constraints. Choose a structure the business can operate reliably; the evidence here does not establish a universal ranking winner.

Keep each intended resource directly addressable and preserve explicit language and market choice. Inferred location should not make another version unreachable.

## Make the Relationship Reciprocal

Google accepts hreflang through HTML links, HTTP `Link` headers, or XML sitemaps. Each participating page should declare itself and the relevant reciprocal alternatives using fully qualified URLs.[^protocol]

![English and French guides declare themselves and each other through reciprocal hreflang relationships](../../z-assets/images/hreflang-reciprocal-alternates.svg)

For a hypothetical guide available in English and French, each participating version can include:

```html
<link rel="alternate" hreflang="en" href="https://example.com/en/guide/">
<link rel="alternate" hreflang="fr" href="https://example.com/fr/guide/">
<link rel="alternate" hreflang="x-default" href="https://example.com/choose/guide/">
```

The final line is optional and identifies a deliberate fallback. The participating selector should carry the corresponding annotations too. Place HTML annotations in a valid `<head>`; use one delivery method the system can generate and validate reliably.

A language is required and a region is optional: `en` is language-wide, while `en-GB` specifies English for the UK. Check supported codes rather than deriving them from marketing labels.[^protocol]

## Keep Language, Canonical, and Alternate Signals Distinct

Google detects page language independently of hreflang and HTML `lang`.[^protocol] The visible content must therefore fulfill the locale promise.

Canonicalization chooses a representative among duplicate or very similar resources. Hreflang expresses localized alternatives. Internal documentation places localized alternate serving within the broader document/duplicate model, but does not expose current selection weights.[^alternate]

If an intended regional page disappears, inspect Google's selected canonical alongside the declared relationships. Do not assume adding more tags will restore a page that has been consolidated unexpectedly. Align [canonical intent](../../technical-seo/canonicalization/), internal links, redirects, and the actual resource differences.

Same-language regional duplicates may deliberately share a canonical. Preserve the separate resource identity of distinct language versions, choose a same-language representative where possible, and verify both canonical selection and the localized URL served.[^protocol]

## Handle Partial Localization and Fallbacks

You can maintain valid reciprocal relationships without every locale having every page. The protocol allows partial sets; a missing translation does not require an unrelated replacement in the set.[^protocol]

Use `x-default` when a fallback is useful, such as a context-preserving selector or suitable default version. It does not inherently mean English or the homepage.[^x-default]

For a guide, a selector that retains the guide context saves the user from searching again. If no equivalent exists, explain the available alternative through navigation without pretending it is the same resource.

## Diagnose the Wrong Version

| Check | Failure it can reveal |
| --- | --- |
| Intended page's response, crawl access, and index state | The desired alternative cannot be processed or compete |
| Content, offer, and terminology | The target version does not fit the search task |
| Declared and Google-selected canonical | The intended resource was consolidated |
| Self and reciprocal hreflang links | The relationship is incomplete or points to the wrong entity |
| Delivered HTML, headers, or sitemap | The generated annotations do not match the intended map |
| Redirects and locale selector | Users or crawlers reach another resource |
| Page/query/country observations | The selection problem affects a particular market or query class |

A valid tag in a fetched response shows what the site serves now. It does not prove when Google processed it or why a particular result appeared. Use [Search Performance Measurement](../../seo-analytics/search-performance-measurement/) to observe the affected population.

## Recheck Relationships When Resources Change

Include alternate sets and selectors in locale launches, migrations, product retirements, and consolidations. Remove stale members and update reciprocal references when a URL moves.

Keep the mapping compact: entity, live URL, language/market, intended canonical, alternates, and fallback. Its purpose is to generate and check the relationships accurately. The public page's usefulness still comes from the localized resource itself.

[^alternate]: Content Warehouse, [CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html), `localizedAlternateName`. Internal representation and serving relationship; current selection weights are not disclosed.
[^protocol]: Google, [Localized-version annotation contract](https://developers.google.com/search/docs/specialty/international/localized-versions), checked October 2, 2026. Used only for exact public hreflang syntax and processing rules.
[^x-default]: Gary Illyes, [How x-default can help you](https://developers.google.com/search/blog/2023/05/x-default), May 8, 2023. Fallback and possible URL discovery.
