# International Architecture & Hreflang

International architecture maps content entities to their language and market versions. Hreflang expresses which published URLs are localized alternatives.

**Build the locale-resource map before generating annotations.** Protocol validity matters only after the site has identified which published resources are true localized alternatives.

## Choose a Maintainable URL Structure

Country domains, subdomains, and subdirectories impose different ownership, deployment, brand, measurement, and maintenance requirements. Choose from those constraints and the resource model. The evidence here establishes no universal ranking hierarchy among the formats.

Keep each intended locale resource directly addressable. Define how a URL behaves when the visitor's location, saved preference, and selected market differ. A locale suggestion should not trap the user in a redirect loop or make another version unreachable.

[Information Architecture](../../seo-fundamentals/information-architecture/) owns the general hierarchy and resource graph. [Technical SEO](../../technical-seo/) owns routing, crawl access, redirects, canonicals, and delivered markup.

## Maintain a Locale-Resource Registry

For each cross-market entity, record its localized URLs and lifecycle state:

| Entity | Generic English | UK English | French | State notes |
| --- | --- | --- | --- | --- |
| Product family A | Live URL | Live URL | Unavailable | Product not sold in the French market |
| Installation guide A | Live URL | Shared English resource | Live URL | Equivalent instructions with localized units |
| Returns policy | Live URL | Live URL | Live URL | Market-specific terms |

These URLs illustrate one possible arrangement of locale resources. Record language, script where relevant, market, canonical intent, alternate-set membership, fallback, owner, and validation date alongside the URLs.

A related resource can serve a useful fallback task without being a localized equivalent. Leave a missing equivalent absent from the alternate set.

## Generate the Supported Relationship

Google accepts hreflang through HTML links, HTTP `Link` headers, or XML sitemaps and treats these as equivalent methods. **Each participating version should list itself and the relevant reciprocal alternates using fully qualified URLs.** A language is required; a region is optional. For example, `en-GB` identifies English for the UK, while `en` has no region restriction.[^protocol]

![English and French guides each declare themselves and the other guide, creating reciprocal hreflang relationships with self-references](../../z-assets/images/hreflang-reciprocal-alternates.svg)

Both pages declare the relationship. The two-language illustration keeps canonical preference separate; a deliberate `x-default` fallback can extend the set.

For a hypothetical guide with generic English, French, and a selector fallback, each participating HTML page can include:

```html
<link rel="alternate" hreflang="en" href="https://example.com/en/guide/">
<link rel="alternate" hreflang="fr" href="https://example.com/fr/guide/">
<link rel="alternate" hreflang="x-default" href="https://example.com/choose/guide/">
```

Place HTML annotations in a valid `<head>`. Choose the delivery method your system can generate and validate reliably; parallel implementations create additional states to reconcile.

Check the exact supported codes and syntax when implementing. The contract was checked October 2, 2026.[^protocol]

## Keep Language Detection and Localization Separate

**Hreflang declares alternate relationships; page language is detected separately.** Google states that its algorithms detect page language independently of hreflang and HTML `lang`.[^protocol] The visible resource must fulfill its locale promise. [International Markets & Localization](../international-markets-and-localization/) covers that production decision.

Internal Content Warehouse documentation describes localized alternates used during serving to select URLs according to language and regional preferences.[^alternate] It supports the existence of alternate relationships without proving that every submitted annotation is accepted or revealing a ranking multiplier.

## Use a Useful Fallback

Gary Illyes describes `x-default` as a fallback for unsupported language or region combinations, including a selector or suitable default version.[^x-default]

`x-default` is optional. Use it for a deliberate fallback; it does not inherently mean English or the homepage.[^protocol]

Choose a destination that helps the user continue the task. A guide-specific selector can preserve context; a broad country selector may require the user to find the content again. Make that tradeoff deliberately.

Illyes also says hreflang URLs may be used for discovery.[^x-default] Treat discovery as possible behavior; crawling, indexing, and inclusion remain separate outcomes.

## Handle Partial Localization Honestly

Sites can localize only part of their content. **Valid partial sets are allowed: maintained reciprocal relationships can be processed without forcing every locale into one complete all-to-all graph.**[^protocol]

Generate relationships from actual equivalent resources. Track planned and retired versions outside the live set. Update the selector separately when a useful related destination exists but no equivalent is available.

Aleyda Solis's 2020 implementation workflow is useful historical evidence for mapping URLs, checking technical readiness, validating output, and monitoring changes.[^workflow] Its tooling references are historical; current implementation truth comes from the 2026 protocol contract.

## Align Canonical and Alternate Intent

Canonicalization identifies a representative within duplicate or very similar content. Hreflang identifies localized alternatives. **Google's internal document model represents localized alternate serving within duplicate clusters.**[^alternate]

Record whether each locale version is intended as a distinct resource or an equivalent regional variation. Hreflang supplies no all-self-canonical rule. Have [Canonicalization](../../technical-seo/canonicalization/) implement the representative relationship that matches the intended resource identities and inspect Google's selected canonical where needed.

Redirects, crawl access, canonicalization, and hreflang remain separate parts of the delivered resource state.

## Validate the Graph and Delivered Pages

Check representative sets and the entire generated relationship map where feasible:

1. Each live URL reaches the intended locale resource.
2. The content and offer match the declared audience.
3. Codes, fully qualified URLs, self-references, and reciprocal links are valid.
4. The selected implementation appears correctly in the delivered response or sitemap.
5. Crawl, indexing, redirect, and canonical states match the resource decision.
6. Missing, moved, and retired resources do not remain in stale sets.
7. Locale selectors preserve useful context and explicit user choice.

Separate implementation checks from Search observations. A valid fetched tag shows what the site serves now; it does not prove when Search processed it or how a particular result was selected.

## Recheck Relationships After Changes

Regenerate and validate the registry when a locale launches, a URL moves, a product leaves a market, or content is consolidated. Include alternate sets and selectors in [migration change control](../../seo-strategy/seo-migrations-and-change-management/).

Use [Search Performance Measurement](../../seo-analytics/search-performance-measurement/) to inspect page, query, and country patterns. An unexpected regional URL is a diagnostic signal; it does not isolate hreflang as the cause without checking the wider resource and technical state.

[^protocol]: Google, [Localized-version annotation contract](https://developers.google.com/search/docs/specialty/international/localized-versions), checked October 2, 2026. Used only for exact public hreflang syntax and processing rules.
[^alternate]: Content Warehouse, [CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html), `localizedAlternateName`. Internal representation and serving relationship; current selection weights are not disclosed.
[^x-default]: Gary Illyes, [How x-default can help you](https://developers.google.com/search/blog/2023/05/x-default), May 8, 2023. Fallback and possible URL discovery.
[^workflow]: Aleyda Solis, [Avoiding hreflang issues through an implementation process](https://www.aleydasolis.com/en/search-engine-optimization/avoiding-hreflang-issues-by-following-a-6-steps-implementation-process/), August 20, 2020. Historical practitioner mapping and validation workflow; current implementation relies on the 2026 protocol contract.
