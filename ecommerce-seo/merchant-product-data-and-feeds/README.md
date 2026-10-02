# Merchant Product Data & Feeds

**A successful product submission can still leave the advertised offer wrong or ineligible.** Merchant API separates the data you write from the processed product Google uses: `ProductInput` is the submitted record, while `Product` exposes the resulting values, issues, and destination status.[^products]

When shopping visibility breaks, inspect the processed product and the customer landing state together. Repeatedly resubmitting the same feed cannot fix a price overridden by another source, a wrong variant URL, or a checkout that contradicts the offer.

## Find Where the Offer Diverged

| Symptom | First check |
| --- | --- |
| Price differs from the website | Source price, sale dates, currency, supplemental inputs, processing rules, and checkout |
| Availability is stale | Inventory update, submission timing, processed value, selected market, and final purchase state |
| Wrong size or color appears | Product/variant IDs, grouping, landing URL, and preselected state |
| Write succeeded but listing has issues | Processed `Product` and destination-specific status |
| A correction keeps reverting | The upstream source or rule that overwrites it |
| Only one market or store fails | Market-specific offer and local/regional inventory records |

Preserve stable product and variant IDs so a changing price or stock level does not create a new identity. [Catalog Architecture & Product Discovery](../catalog-architecture-and-product-discovery/) explains the family and variant model.

## Inspect the Processed Product

![Primary input, optional supplemental input, and applicable rules produce the read-only Merchant Product with final values, issues, and destination status](../../z-assets/images/merchant-inputs-and-processed-product.svg)

A processed product combines a primary input with any applicable supplemental inputs and rules.[^products][^sources] That makes field provenance essential to diagnosis.

Trace the failing field through four points:

1. **Source:** the actual catalog, price, stock, or fulfillment fact.
2. **Submission:** the value sent for this product and data source.
3. **Processing:** the resulting value, issues, and destination status.
4. **Arrival:** the selected variant, visible offer, and checkout.

Fix the source or transformation responsible, then inspect the processed result again. A manual downstream correction may last only until the next synchronization.

## Keep Feeds, Markup, and Landing Pages Aligned

Product markup and Merchant feeds are complementary representations. Google's Search and Shopping engineers describe variant markup as complementing Merchant Center feeds.[^variants]

Check the shared facts: identifiers, family relationship, variant attributes, images, price, currency, availability, shipping, and return terms. The schemas can differ; the offer the customer receives should agree.

A blue-medium listing that lands on red-small inventory is a broken offer even if both records validate. Test direct arrivals to selected variants, including sale periods and unavailable combinations.

[Structured Data](../../technical-seo/structured-data/) covers the page representation. Feed processing and destination status need their own inspection.

## Match Update Frequency to How Quickly Facts Change

Commercial-crawling research studies the problem of keeping shopping prices synchronized with changing merchant pages.[^freshness] It supports treating freshness as a retrieval and representation problem, not assuming a generic organic-ranking boost from frequent submissions.

Fast-moving stock and short promotions need tighter update and verification loops than stable specifications. Keep source-update time, submission time, and processed observations so a stale source can be distinguished from delivery or processing delay.

Local and regional inventory supplement existing products with store- or region-specific information.[^inventory] Reconcile the selected market or store with the landing page and fulfillment state.

## Current API Transition

**Checked October 2, 2026:** Content API for Shopping reached sunset on August 18. Clients without active extensions began experiencing intermittent `410 Gone` failures from September 1. Full shutdown is planned for early 2027, with timing subject to revision.[^sunset]

Use Merchant API for new custom integrations. For an existing integration, verify that its actual product synchronization has migrated; a provider's migration announcement alone does not establish the state of your catalog.

Merchant sub-APIs version independently and enums can gain values.[^design] Handle unfamiliar values deliberately and recheck the dated transition before implementation.

## Separate Data Health From Commercial Performance

Use issue reporting to find invalid or inconsistent representations. Use Merchant performance reporting to observe exposure and response.[^reports] A clean processed record establishes neither impressions nor sales.

Keep Merchant reporting, Search Console web-search data, and transactions distinct, joining by product and resource identity when useful. Once representations are accurate, investigate demand, competition, offer quality, and landing-page performance instead of continuing to “optimize the feed” without a diagnosed defect.

[Product Lifecycle & Availability](../product-lifecycle-and-availability/) covers what to do when a product's selling state changes.

[^products]: Google Merchant API, [Manage your products](https://developers.google.com/merchant/api/guides/products/overview), checked October 2, 2026. `ProductInput` is submitted write data; processed `Product` is the read-only resulting product state with issues and destination status.
[^sources]: Google Merchant API, [Data sources overview](https://developers.google.com/merchant/api/guides/data-sources/overview), checked October 2, 2026. Primary, supplemental, and other commerce data-source contracts.
[^variants]: Irina Tuduce, Ryan Levering, and Stanislav Dragiev, [Adding structured data support for Product Variants](https://developers.google.com/search/blog/2024/02/product-variants), February 20, 2024. Direct Search/Shopping-engineer explanation of complementary variant markup and merchant feeds.
[^freshness]: Google Research, [Predictive Crawling for Commercial Web Content](https://research.google/pubs/predictive-crawling-for-commercial-web-content/), The Web Conference, 2019. Shopping price-freshness research; no current organic ranking formula.
[^inventory]: Google Merchant API, [Inventories overview](https://developers.google.com/merchant/api/guides/inventories/overview), checked October 2, 2026. Local and regional inventory supplement existing products.
[^sunset]: Google, [Content API deprecation and sunset](https://developers.google.com/shopping-content/guides/deprecation-and-sunset), checked October 2, 2026. Sunset occurred August 18, 2026; phased failures began September 1; full shutdown is currently planned for early 2027 and remains subject to revision.
[^design]: Google Merchant API, [API design](https://developers.google.com/merchant/api/design), checked October 2, 2026. Independent sub-API versioning and forward-compatible enum handling.
[^reports]: Google Merchant API, [Reports overview](https://developers.google.com/merchant/api/guides/reports/overview), checked October 2, 2026. Reporting views have distinct scopes.
