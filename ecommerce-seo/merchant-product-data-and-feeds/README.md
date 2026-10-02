# Merchant Product Data & Feeds

Merchant product data describes the catalog to external commerce systems. A reliable integration preserves product identity, represents the actual offer, and verifies what the receiving system processed.

**A successful submission is not proof of a healthy product record.** Merchant API separates the submitted `ProductInput` from the processed, read-only `Product`. The processed product can combine primary inputs, supplemental inputs, and processing rules, and it exposes status and data-quality issues.[^products]

## Establish the Source of Each Fact

Identify which system owns product identity, descriptions, images, price, inventory, shipping, and return terms. Record how each fact reaches the website, structured data, merchant data source, and checkout.

Maintain an alignment record:

| Fact | Check |
| --- | --- |
| Product and variant identity | Stable internal IDs map to the intended merchant records |
| Family relationship | Related variants share the intended group without merging distinct products |
| Identifiers and brand | Submitted identifiers describe the actual item |
| Landing resource | The URL reaches the intended product or selected variant |
| Price and sale state | Currency, current price, and applicable sale dates agree |
| Availability | The advertised purchase state matches fulfillment capability |
| Images and descriptions | The representation matches the selected product |
| Market | Language, currency, region, and purchase conditions are compatible |
| Shipping and returns | Applicable promises match the real policy |

The schemas need not be identical. The facts they convey must agree. [Catalog Architecture & Product Discovery](../catalog-architecture-and-product-discovery/) establishes the entity relationships, while [Structured Data](../../technical-seo/structured-data/) owns the website's machine-readable implementation.

## Preserve Data-Source Provenance

Merchant API supports primary and supplemental product data sources alongside inventory and other commerce data.[^sources] A final value can therefore have a different origin from the most recent input an operator inspected.

Record the source, transformation, owner, and expected update path for important fields. When a product's processed price or description is wrong, identify the contributing input or rule before patching another downstream copy.

Repeated manual corrections usually signal an unresolved source conflict. Correcting the owning system and reprocessing its output prevents the next synchronization from restoring the error.

## Verify the Processing Lifecycle

Use an explicit loop:

1. Read the current catalog and offer state.
2. Map stable product IDs, variants, and markets.
3. Submit or update the appropriate product input.
4. Retrieve the processed product after processing has occurred.
5. Inspect issues and destination-specific status.
6. Compare processed values with the source, visible page, and checkout.
7. Correct the responsible input or rule and verify again.

Track submission failures separately from processing or eligibility problems. A transport-level success cannot establish that a product is approved for a destination, will appear for a query, or will generate a sale.[^products]

Use representative checks across markets, product families, variants, sale states, and inventory transitions. A healthy default product does not validate the entire catalog.

## Keep Inventory Attached to Product Identity

Merchant API treats local and regional inventory as supplemental information attached to an existing product. Local inventory describes store-specific state; regional inventory describes regional online price and availability.[^inventory]

Keep the product ID stable while recording the relevant channel, store or region, price, availability, and update time. Do not create an unrelated product identity every time inventory moves.

Reconcile changed inventory with the arrival experience. A shopper should not discover at checkout that the selected market, store, or variant contradicts the advertised offer.

## Design for Changing Commercial Facts

Google-authored research on commercial crawling studies how to keep shopping-system prices synchronized with changing merchant pages.[^freshness] It establishes a freshness problem in commerce retrieval; it does not disclose current organic ranking weights.

Choose update and verification frequency according to the business's rate of change and the integration's actual processing behavior. Fast-moving stock and short promotions need different controls from a stable catalog.

Record source-update time, submission time, processing observations, and the period during which an incorrect offer was exposed. Those timestamps help distinguish a stale source, delayed delivery, failed processing, and an inconsistent website.

## Maintain the Current API Contract

**Currentness check: October 2, 2026.** Content API for Shopping reached sunset on August 18, 2026. Google began phased `410 Gone` failures on September 1 for clients without an active extension. Full decommissioning is currently planned for early 2027, with timing subject to revision.[^sunset]

New custom integrations should use Merchant API. Owners of existing custom Content API clients need to verify migration status. Where a commerce platform operates the integration, establish that provider's migration ownership and evidence of continued synchronization.

Merchant API sub-APIs version independently, and their enums can gain values.[^design] Record the versions in use, monitor changes, and handle unfamiliar values deliberately. Recheck this dated transition before implementing or publishing operational instructions.

## Monitor Data Health and Commerce Results Separately

Merchant Reports exposes product-performance and issue views.[^reports] Use data-health reporting to find processing problems and performance reporting to understand observed exposure and response.

Keep those observations distinct from Search Console web-search metrics and site transactions. Join them through stable product and resource identities where the question requires it; preserve each source's counting rules.

[SEO Analytics & Measurement](../../seo-analytics/) owns metric definitions and causal evaluation. [Product Lifecycle & Availability](../product-lifecycle-and-availability/) owns the business decision when a product changes state or leaves the catalog.

[^products]: Google Merchant API, [Manage your products](https://developers.google.com/merchant/api/guides/products/overview), checked October 2, 2026. `ProductInput`, processed `Product`, issues, and destination status.
[^sources]: Google Merchant API, [Data sources overview](https://developers.google.com/merchant/api/guides/data-sources/overview), checked October 2, 2026. Primary, supplemental, and other commerce data-source contracts.
[^inventory]: Google Merchant API, [Inventories overview](https://developers.google.com/merchant/api/guides/inventories/overview), checked October 2, 2026. Local and regional inventory supplement existing products.
[^freshness]: Google Research, [Predictive Crawling for Commercial Web Content](https://research.google/pubs/predictive-crawling-for-commercial-web-content/), The Web Conference, 2019. Shopping price-freshness research; no current organic ranking formula.
[^sunset]: Google, [Content API deprecation and sunset](https://developers.google.com/shopping-content/guides/deprecation-and-sunset), checked October 2, 2026. The transition is underway; sunset and final shutdown are distinct dates.
[^design]: Google Merchant API, [API design](https://developers.google.com/merchant/api/design), checked October 2, 2026. Independent sub-API versioning and forward-compatible enum handling.
[^reports]: Google Merchant API, [Reports overview](https://developers.google.com/merchant/api/guides/reports/overview), checked October 2, 2026. Reporting views have distinct scopes.
