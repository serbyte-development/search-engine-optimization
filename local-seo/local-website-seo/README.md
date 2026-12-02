# Local Website SEO

Local website SEO improves a business's visibility for searches related to its services and geographic markets.

Your website can rank in organic results and supply Google with information about the business and its services for Maps and local-pack results.

## How websites influence local rankings

Google associates web documents with geographic features through its internal `RepositoryAnnotationsGeoTopic` structure. Its fields include `locationName`, `oysterId`, coordinates, `confidence`, and `normalizedScore`. A document can have several geographic topics, ranked by scores estimating how closely each location relates to its content.[^geo-topic]

Google also extracts service information directly from business websites and associates it with business profiles. The 2023 paper *Job Type Extraction for Service Businesses* documents a deployed system that processed billions of pages every few days at publication. Google used the extracted services to display offerings, explain why businesses match searches, and rank business places.[^service-extraction]

The system identifies candidate pages using the homepage associated with the business profile, pages one click away, and pages on the same domain. Structured lists and tables help identify service terms for extraction from other content.[^service-extraction]

Describe your actual services in accessible, clearly organized content and connect them to the locations and areas you serve.

See [Google Business Profile & Maps](../google-business-profile-and-maps/) for profile-specific optimization and [Oyster Rank](../oyster-rank/) for geographic importance.

## Research geographic search demand

A customer looking for a plumber can express local intent in several ways:

| Query | Geographic intent |
| --- | --- |
| `plumber in Kirkland` | A business serving a specified city. |
| `plumber near me` | A business relevant to the searcher's current location. |
| `plumber` | A service query whose geographic context may be inferred. |
| `water heater repair Bellevue` | A specific service within a specified market. |

The searcher's location can change organic results as well as local business listings. A 2025 study of 549 searches across 61 geographic points found relatively stable organic results for explicit city queries and greater variation for implicit and near-me queries.[^proximity-study] Google's distance-based ranking patent describes a compatible mechanism for adjusting results to geographic context.[^distance-patent]

Research each meaningful service and market:

- Establish where the business operates and which customers it can serve.
- Identify the services people search for and the language they use.
- Inspect organic and local-pack results from representative locations.
- Compare results for explicit city, implicit, and near-me queries.
- Group queries that share the same customer need and suitable landing page.

Google Ads' keyword planning interface supports geographic targeting when generating keyword ideas.[^keyword-planning] Combine local search estimates with Search Console data, customer inquiries, and business capacity.

Use [Keyword Research](../../keyword-research/) to identify and group opportunities that match customer needs and the business's offerings.

## Local website architecture

Organize the website around the business, its services, and the markets it serves.

| Page type | Purpose | Example URL |
| --- | --- | --- |
| Homepage | Establish the business identity, primary market, and main offerings. | `/` |
| Service page | Explain a distinct service and help customers choose it. | `/services/water-heater-repair/` |
| Location page | Represent a genuine operating location. | `/locations/kirkland/` |
| City or service-area hub | Explain the services available within a geographic market. | `/areas/bellevue/` |
| Service and city page | Satisfy a specific service need within a specific market. | `/areas/bellevue/water-heater-repair/` |

These example URLs illustrate one possible hierarchy. Use a consistent structure that supports navigation.

### Single-location businesses

Use the homepage to represent the primary market and link to dedicated service pages. Give services their own pages when customers search for them separately and need a detailed explanation.

### Multi-location businesses

Create a location directory and an accessible page for each genuine branch, with its offerings, staff, contact details, and operating information.

Connect branch pages to the services available there. Use shared service pages for company-wide offerings and location-specific service pages for distinct local needs.

### Service-area businesses

A business can rank organically in cities it serves without having a storefront in each city.[^similarity-study] Service-area pages describe actual coverage, local experience, and available services. Identify operating locations and service areas accurately throughout the site.

### When to create a service and city page

A dedicated page makes sense when a service has meaningful local search demand and the business has useful information about delivering that service in the market.

Suppose a plumbing company operates in Kirkland and serves Bellevue and Redmond. Its general water heater repair page explains the service. A Bellevue hub describes its coverage and available services in Bellevue. A dedicated Bellevue water heater repair page can address specific local demand when the business has enough relevant information, experience, and evidence to support it.

Build priority pages first. Expand into additional service and city combinations when customer needs, competitive results, or business outcomes justify them. Automatically generating every combination creates pages with overlapping purposes.

See [Information Architecture](../../seo-fundamentals/information-architecture/) for organizing related resources and [Keyword Clustering](../../keyword-research/keyword-clustering/) for deciding which queries belong together.

## Build useful local landing pages

Present the service and geographic coverage clearly in the page title, main heading, and content. Help customers determine whether the business can meet their needs in that market.

Include information that helps customers make decisions:

- Specific services and availability in the area.
- Relevant examples of completed work and genuine local experience.
- Pricing considerations, travel charges, and other operating conditions when relevant.
- For physical locations, address, hours, staff, parking, and accessibility.
- Accurate contact information and a clear path to request a quote, call, book, or visit.

A completed local project demonstrates service experience and establishes a geographic relationship. Include photographs, project details, and customer feedback with appropriate permissions.

Useful location-specific details can improve organic performance. In a controlled 2023 experiment, adding store-specific amenities to location pages produced an estimated 8% increase in organic traffic. Two other experiments that added localized prose and FAQs produced inconclusive results.[^amenities-test][^localized-content-test]

Prioritize details that help customers make decisions. Use [SEO Content](../../seo-content/) to plan and maintain service content.

### Titles and headings

Identify the service and market in the title so searchers can recognize a relevant result. For example, `Water Heater Repair in Bellevue | Example Plumbing`.

A controlled healthcare-site experiment in 2025 moved the clinic location to the beginning of titles and estimated an 8.5% organic traffic improvement. The authors attributed the result primarily to improved click-through rate.[^title-test]

Put the information most important to the searcher first. See [Titles & Snippets](../../on-page-seo/titles-and-snippets/).

### Shared content and doorway pages

Reuse common service descriptions, business policies, and templates where appropriate. Give each local page a distinct purpose and useful information about its service or market.

Substantial content overlap can coexist with successful local pages. In a 2023 case study, 35 service-area pages with approximately 84% average content similarity generated organic traffic and conversions.[^similarity-study] A universal target similarity percentage remains unsupported.

Pages created only to capture city-name variations can become interchangeable doorway pages. Google Search advocate John Mueller discussed this problem in a June 2020 interview and suggested consolidating coverage where a regional page would serve customers adequately.[^doorway-interview]

Evaluate pages by purpose, local accuracy, search performance, and customer outcomes. Consolidate overlapping pages when a shared resource can satisfy the same searches. Preserve useful information during consolidation.

## Business Profile landing pages

The website URL on a Google Business Profile connects the business to a specific web page.

For many single-location businesses, the homepage is appropriate. Individual branch profiles often benefit from their corresponding location pages. A specialized practitioner profile may benefit from a relevant service or practitioner page that accurately represents it.

The destination can affect Maps visibility for specific queries. In a Sterling Sky experiment, two attorney profiles gained visibility for specific accident-related searches after switching their website links from the homepage to the corresponding service pages.[^destination-test]

Changing the destination can also affect organic performance. A subsequent reversible field experiment found a substantial organic ranking decline and a small Maps improvement after linking a profile to the previously strongest-ranking organic URL. Restoring the former destination reversed the organic decline.[^diversity-test]

Choose a destination that accurately represents the business and serves its customers. When testing a different URL, monitor organic rankings, Maps visibility, and total customer acquisition.

Tag profile website links for attribution and keep the underlying landing pages accessible.

## Links and structured data

### Internal linking

Give every important local page a crawlable path from the website's relevant navigation and content. Link service pages to markets where the service is available, and geographic pages to the services and branches that serve them.

A controlled 2021 experiment on a site with roughly 8,000 regional pages added links between relevant nearby regions. The recipient pages gained an estimated 7% in organic traffic.[^internal-links-test]

Connect geographically related pages when the links help customers. Use clear anchor text and limit city and service links to relevant destinations.

See [Internal Linking](../../on-page-seo/internal-linking/) and [Crawlability](../../technical-seo/crawlability/).

### Local links and references

Earn links and references from relevant local publications, industry organizations, community partners, and other credible sources. They help customers discover the business and contribute relevance and authority evidence to web search.

Anchor evidence and PageRank contribute to Google's general web ranking systems.[^anchors][^pagerank] Direct local links to pages relevant to the reference.

Use [Link Building](../../link-building/) for acquisition workflows and [Local Citations & Business Data](../local-citations-and-business-data/) for accurate business identity across sources.

### Structured business information

Describe the business, operating locations, services, and service areas using relevant structured data. The Schema.org vocabulary includes `LocalBusiness`, `Service`, and `areaServed`.[^schema]

Keep markup consistent with visible content and actual business operations. Represent branches as distinct business entities and service areas as areas served. A direct ranking multiplier for LocalBusiness markup remains unsupported.

See [Structured Data](../../technical-seo/structured-data/) for implementation.

## Measure and improve local website performance

Measure each geographic page and service group against its intended search demand and customer outcomes. Separate organic website traffic from Business Profile website visits.

| Measurement | Decision |
| --- | --- |
| Organic impressions and clicks by query and page | Identify relevant searches, missed demand, and competing landing pages. |
| Local rankings across representative search locations | Assess geographic coverage and identify weak markets. |
| Indexed and canonical URLs | Confirm that important pages are accessible and represented correctly. |
| Qualified calls, forms, bookings, and sales | Evaluate the actual business value of each service and market. |

Compare performance before and after meaningful changes. Check weak pages for gaps in service information, geographic context, internal links, external authority, and technical accessibility.

Expand coverage where demand supports it, improve pages in valuable markets, and consolidate pages with overlapping purposes.

See [Local Rank Tracking & Measurement](../local-rank-tracking-and-measurement/) for geographic monitoring.

## Myths

### Local landing pages require a minimum percentage of unique content

Substantial content overlap can coexist with successful local pages. Evaluate each page's usefulness, geographic relevance, and distinct purpose. A universal uniqueness threshold remains unsupported.[^similarity-study][^doorway-interview]

### Every service and city combination requires its own page

Create dedicated pages where demand and customer needs justify them. Consolidate combinations into a useful regional or service resource when it can satisfy the same searches.[^keyword-planning][^doorway-interview]

[^geo-topic]: [Google Content Warehouse: RepositoryAnnotationsGeoTopic](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.RepositoryAnnotationsGeoTopic.html), geographic topics and normalized scores.
[^service-extraction]: Cheng Li et al., [Job Type Extraction for Service Businesses](https://marc.najork.org/papers/www2023-jobtype.pdf), WWW 2023 Companion, sections 1 and 3.1.
[^proximity-study]: Joy Hawkins, [2025 Update: How Proximity Impacts Google Organic Results](https://www.sterlingsky.ca/2025-update-how-proximity-impacts-google-organic-results/), August 26, 2025.
[^distance-patent]: Google patent [US11442946B2: Distance based search ranking demotion](https://patents.google.com/patent/US11442946B2/en), September 13, 2022, historical design.
[^keyword-planning]: [Google Ads API: Generate keyword ideas](https://developers.google.com/google-ads/api/docs/keyword-planning/generate-keyword-ideas).
[^amenities-test]: SearchPilot, [Does adding a list of offered amenities to store location pages improve SEO?](https://www.searchpilot.com/resources/case-studies/adding-amenities-to-store-location-pages), February 23, 2023.
[^localized-content-test]: SearchPilot, [Does adding localized content impact organic traffic?](https://www.searchpilot.com/resources/case-studies/adding-localized-content-to-page), August 24, 2023.
[^title-test]: Noe Servin, [Moving Location to the Start of the Title Tag: Does It Improve CTR?](https://www.searchpilot.com/resources/case-studies/adding-location-to-start-of-title-tags-ctr), March 28, 2025.
[^similarity-study]: Colan Nielsen, [Can Service Area Pages With Duplicate or Similar Content Increase Traffic?](https://www.sterlingsky.ca/service-area-pages-duplicate-content/), January 20, 2023.
[^doorway-interview]: [Marie Haynes interview with John Mueller](https://www.mariehaynes.com/john-mueller-podcast-transcription/), June 3, 2020, timestamp 36:56.
[^destination-test]: Joy Hawkins, [Does the URL You Link to in Google My Business Impact Ranking in the Local Pack?](https://www.sterlingsky.ca/does-the-url-you-link-to-in-google-my-business-impact-ranking-in-the-local-pack/).
[^diversity-test]: Joy Hawkins, [Google's New Diversity Update](https://www.sterlingsky.ca/googles-new-diversity-update/), practitioner field tests of changes observed from August 2024.
[^internal-links-test]: Sam Nemzer, [Internal linking case study: can links to nearby location pages help?](https://www.searchpilot.com/resources/case-studies/seo-split-test-lessons-nearby-location-links), January 27, 2021.
[^anchors]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^pagerank]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025.
[^schema]: Schema.org: [LocalBusiness](https://schema.org/LocalBusiness), [Service](https://schema.org/Service), and [areaServed](https://schema.org/areaServed).
