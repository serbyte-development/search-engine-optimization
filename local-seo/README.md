# Local SEO

Local SEO improves a business's visibility when people search for products, services, or information in a particular geographic area.

Local SEO covers two areas: business listings in Maps and local results, and website pages in organic search. Both help customers discover the business and take action.

## How local search works

The search `dentist near me` depends on the searcher's location. The search `dentist in Chicago` specifies a city. Even `dentist` can have local intent.

In December 2020, Google Search liaison Danny Sullivan explained how location helps Google retrieve relevant businesses and web pages. Court-released testimony from Google engineer Pandu Nayak illustrates how intent can vary by device: a banking query on mobile may seek a branch or ATM, while the same query on desktop may seek online banking.[^location][^nayak]

Two important kinds of results appear in local searches:

| Search surface | What appears | Main optimization focus |
| --- | --- | --- |
| **Local pack and Google Maps** | Business listings, map locations, ratings, hours, and customer actions | Business identity, profile relevance, geographic coverage, reputation, and prominence |
| **Local organic results** | Web pages such as service pages, location pages, directories, and useful local resources | Page relevance, local information, website quality, authority, and accessibility |

Google combines different result types according to the searcher's likely intent. A search for pizza may prioritize a map of restaurants, while a recipe query may prioritize web pages.[^result-types]

Optimize both surfaces when the search demand supports them. A business can have strong organic rankings and limited Maps visibility, or a prominent listing and a weak website.

## What determines local rankings?

Google Maps product manager Jeremy Sussman identified three primary local ranking considerations in 2010: **relevance, distance, and prominence**.[^ranking]

Local search systems combine business data, interpret queries, select geographically relevant businesses, and rank and display results.

### Relevance: Match what the customer needs

Relevance is the relationship between the search and what the business offers. A query for emergency dental care calls for a different set of businesses than a query for orthodontics.

A business's categories, services, products, attributes, hours, website content, and customer feedback help describe that relationship.

Google's 2022 research on class-level knowledge describes a deployed approach that helps Maps associate places with likely offerings. For example, Google can associate grocery stores with milk even when individual product data is missing.[^categories-research]

Choose the most accurate primary Business Profile category and relevant additional categories. Describe the services you actually provide. Sterling Sky's repeated practitioner tests found that adding relevant predefined services can improve visibility for related queries.[^services-test]

### Distance: Understand the geographic market

Local rankings depend on where the search occurs, the location implied by the query, and the distribution of suitable businesses.

Google's Search Quality Rater Guidelines distinguish explicit query locations from searcher locations and explain how appropriate travel distance depends on the type of business. People may travel farther for a specialist than for a routine purchase.[^raters]

A 2026 RESONEO technical investigation found that geographic coverage varied substantially across queries and markets. Removing geographic weighting in its tests changed which places the investigated Maps engine returned.[^resoneo]

A more relevant or prominent business can outrank a closer alternative. Relevance and prominence can help a business compete across a larger area. In dense markets, customers may have many suitable alternatives within a short distance.

Map the areas where customers can realistically use your services and track visibility throughout that market.

### Prominence: Build a recognized business

Prominence describes how important and well known a business is. Reviews, recommendations, news coverage, and industry listings provide evidence of recognition.

Google's historical location-prominence patent describes combining evidence from documents associated with a business, including authoritative pages, references, and reviews, with geographic relevance.[^prominence-patent]

[Oyster Rank](./oyster-rank/) is Google's documented system for estimating geographic importance. Its signal vocabulary includes reviews, popularity, search demand, and listing interactions. Geographic importance is one component of local search; current signal weights remain undisclosed.[^oyster][^resoneo]

Build prominence through a useful website, genuine customer feedback, and credible local references.

## The business is the central entity

A business exists across its own website, Google Maps, directories, review platforms, and real-world locations.

Google's internal `GeostoreFeatureProto` represents geographic entities with identifiers, names, geometry, business information, associated websites, and source information. The RESONEO investigation documents how geographic records can combine information from multiple providers and preserve its origin.[^feature][^resoneo]

Google has also described gathering business information directly from merchants and users, and extracting business names from Street View imagery.[^information-sources][^streetview]

Google also draws on these sources for business information, so a Business Profile edit can conflict with existing data.

Establish accurate, consistent information about each location:

- Business identity and real-world name
- Physical address or genuine service area
- Contact information and opening hours
- Categories and services
- Official website and relevant location page

## The local SEO workflows

| Area | What to do |
| --- | --- |
| **[Google Business Profile & Maps](./google-business-profile-and-maps/)** | Establish eligibility, verify and maintain listings, and improve their relevance to customer searches. |
| **[Local Citations & Business Data](./local-citations-and-business-data/)** | Establish accurate business information across relevant directories and platforms, and resolve conflicting or duplicate records. |
| **[Reviews & Reputation](./reviews-and-reputation/)** | Earn genuine customer feedback, respond to reviews, and develop a credible public reputation. |
| **[Local Website SEO](./local-website-seo/)** | Research local demand, build useful service and location pages, and earn relevant local references and links. |
| **[Local Rank Tracking & Measurement](./local-rank-tracking-and-measurement/)** | Measure geographic visibility, profile interactions, website traffic, and customer acquisition. |

### [Google Business Profile & Maps](./google-business-profile-and-maps/)

Google Business Profile (GBP) lets eligible businesses manage how their information appears in Search and Maps.

The Business Information API exposes fields for business name, categories, contact information, storefront address, service area, website, hours, and services.[^business-api]

- Verify and maintain ownership of the profile.
- Select relevant categories and services.
- Keep the business name, address, contact information, and hours accurate.
- Link to the web page representing the business or its individual location.
- Publish useful photos and attributes that help customers make decisions.
- Monitor suggested edits, duplicate listings, and eligibility problems.

Physical stores, service-area businesses, and businesses operating both ways require different address and service-area settings. A service-area business without customer-facing premises should hide its address.[^service-area-policy]

A declared service area tells customers where the business operates. It does not define a ranking radius. Sterling Sky's service-area observations found that adding a distant city failed to extend Maps rankings into that city.[^service-area-test]

### [Local Citations & Business Data](./local-citations-and-business-data/)

A local citation is a reference to a business on another website or platform. It may include the business's name, address, phone number (NAP), website, or other identifying information.

Start with platforms relevant to the business and its customers, such as major maps, industry directories, local associations, and trusted regional resources. Correct outdated phone numbers, incorrect addresses, duplicate listings, and conflicting business identities. Legitimate differences in formatting are less consequential than differences in the underlying facts.

In a randomized 2024 study of 451 locations across three retail and healthcare brands, SOCi added listings on smaller directories for one group while keeping existing major-platform listings in both groups. Five months of added syndication produced no measurable improvement in rankings, impressions, or actions.[^citation-test]

Choose directory investments according to their usefulness and audience reach.

### [Reviews & Reputation](./reviews-and-reputation/)

Reviews describe customer experiences and help potential customers compare nearby businesses.

Sterling Sky's field tests have observed ranking improvements as some businesses acquired additional reviews.[^review-test]

Ask customers for honest reviews after actual experiences, make it easy to leave feedback, and respond constructively. Address recurring complaints through operational improvements. Track rating, review volume, recency, recurring themes, and customer response.

Google Maps product manager Ian Leader describes systems that examine review content, reviewer history, and unusual activity at individual places to detect fraudulent contributions.[^review-integrity] Use genuine feedback and avoid purchased reviews, fake accounts, and attempts to manipulate ratings.

### [Local Website SEO](./local-website-seo/)

Your website serves local searches and provides information about the business, its services, and its locations. Google's internal `RepositoryAnnotationsGeoTopicality` structure represents geographic topics associated with documents. Sterling Sky observed Maps ranking improvements after changing a law firm's profile link to its location-specific page.[^geo-topics][^landing-page-test]

Use [Keyword Research](../keyword-research/) to identify the services customers seek, how they describe their needs, and which searches return local results. Evaluate competitors in the actual markets you serve.

Build pages around useful differences in search intent and business operations:

- A home page that explains the business and its principal market.
- Service pages that explain specific offerings.
- Location pages for genuine business locations.
- Service-area pages for meaningful local markets where customers need distinct information.

Include relevant details on each page: availability, local expertise, work examples, customer needs, directions where appropriate, and a clear next step. Publish additional city pages when customers need distinct local information.

Connect related pages with [Internal Linking](../on-page-seo/internal-linking/). Apply [Structured Data](../technical-seo/structured-data/) to describe visible business information, and keep relevant pages accessible through [Technical SEO](../technical-seo/).

Earn references from local organizations, relevant businesses, trade publications, community resources, and credible regional media. These relationships can supply geographic context, authority evidence, referral traffic, and recognition. Use [Link Building](../link-building/) to develop and maintain them.

### [Local Rank Tracking & Measurement](./local-rank-tracking-and-measurement/)

A local rank grid samples the same search at multiple coordinates to show where a business appears and how its position changes across the market.

Set a baseline using representative service queries, fixed coordinates, and comparable observation times. Track the percentage of grid points where the business appears in the top three, the distribution of its rankings, and competing businesses.

A rank grid can reveal weak visibility in nearby neighborhoods even when the business ranks well at its own address.

Track customer outcomes alongside rankings:

| Measurement | What it reveals |
| --- | --- |
| Maps and local pack ranks across locations | Geographic coverage for target queries |
| Business Profile impressions and interactions | Visibility, website clicks, call-button clicks, and direction requests |
| Search Console impressions and clicks | Website performance for local queries and pages |
| Calls, forms, appointments, and sales | Actual business outcomes |

The Business Profile Performance API separates Maps and Search impressions by device and exposes customer interaction metrics.[^performance-api] A call-button click measures an interaction; use call tracking or business records to measure actual leads.

Tag Business Profile website links where appropriate so analytics can distinguish listing traffic. Use [Local Rank Tracking & Measurement](./local-rank-tracking-and-measurement/) to connect local visibility with traffic and customer outcomes.

## Local SEO for different business models

A single-location business needs a clear profile, accurate business information, relevant service pages, and strong local relationships.

A service-area business needs to explain the territory it actually serves and the services available there. A customer-facing store needs accurate location information, opening hours, and directions. A hybrid business needs both.

A multi-location organization needs location-specific profiles and web pages for eligible locations, with consistent brand information and accurate local details. Manage locations as distinct entities within the same business. Monitor their visibility, reputation, and customer acquisition separately.

## Put the local SEO strategy into practice

Suppose a roofing company serves several nearby towns. It ranks well in Maps near its office, but poorly for roof repair searches in surrounding markets.

Start by comparing geographic visibility for roof repair and roof replacement separately. Check whether the company's profile accurately represents both services and whether the website explains the work it performs.

Next, verify business information, inspect competing businesses in the weaker areas, and examine the company's relevant pages, reviews, and local references. Build service or area pages where local demand and real customer needs justify them. Request genuine reviews from completed jobs and earn relevant references through industry and community relationships.

Recheck the same query grids and track leads by service and location. If the company has stronger organic visibility than Maps visibility in distant towns, use that information to prioritize the channels that can reach customers there.

## Myths

### Expanding your service area expands your ranking radius

Service areas describe where you serve customers. Google evaluates geographic relevance, distance, and the business itself. Adding distant cities to a profile failed to extend ranking coverage in Sterling Sky's observations.[^ranking][^service-area-test]

### Local SEO requires hundreds of directory citations

Prioritize accurate listings on platforms your customers use. SOCi's randomized study found no measurable incremental benefit from five months of additional directory syndication across 451 locations with existing major-platform listings.[^citation-test]

### Geotagging photos reliably improves local rankings

Spend your time on useful, authentic photographs. Sterling Sky found no measurable ranking improvement after geotagging images for five Business Profiles and three websites. A later study of 27 lawn-care businesses found an improvement in one of seven metrics, covering specific nearby searches, with no consistent broader benefit. Routine EXIF optimization is a poor use of local SEO resources.[^geotag-test][^geotag-study]

[^location]: Danny Sullivan, [How location helps provide more relevant search results](https://blog.google/products-and-platforms/products/search/location-relevant-search-results/), December 16, 2020.
[^nayak]: [DOJ Exhibit UPXD104: Michael Whinston testimony](https://www.justice.gov/usdoj-media/atr/media/1320746/dl), p. 51, quoting Pandu Nayak's April 2022 deposition.
[^result-types]: Google, [How Google organizes information to find what you're looking for](https://blog.google/products-and-platforms/products/search/how-google-organizes-information/), 2020.
[^ranking]: Brianna Brekke, [How Local Search Ranking Works](https://maps.googleblog.com/2010/12/how-local-search-ranking-works.html), December 3, 2010, describing product manager Jeremy Sussman's explanation.
[^categories-research]: Google Research, [Addressing Label Sparsity with Class-Level Common Sense for Google Maps](https://research.google/pubs/addressing-label-sparsity-with-class-level-common-sense-for-google-maps/), 2022.
[^services-test]: Joy Hawkins, [Do Services in Google Business Profiles Impact Ranking?](https://www.sterlingsky.ca/services-in-google-business-profile-impact-ranking/), updated September 22, 2026.
[^raters]: [Google Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), sections 12.3, 12.4, 12.7.4, and 22.0.
[^resoneo]: RESONEO, [Google Map dissected: 72 ranking signals, 395 methods and the architecture linking the Web, places and AI](https://think.resoneo.com/google-map-dissected/), August 2026, sections 2, 4, 5, 10, and 15 to 19. Reverse-engineered schemas and engine observations.
[^prominence-patent]: Google patent [US7822751B2: Scoring local search results based on location prominence](https://patents.google.com/patent/US7822751B2/en), granted October 26, 2010.
[^oyster]: [Google Content Warehouse: GeostoreRankSignalProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreRankSignalProto.html).
[^feature]: [Google Content Warehouse: GeostoreFeatureProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreFeatureProto.html).
[^information-sources]: Google, [Organizing the world's information: where does it all come from?](https://blog.google/products-and-platforms/products/search/information-sources-google-search/), 2020.
[^streetview]: Google Research, [Updating Google Maps with Deep Learning and Street View](https://research.google/blog/updating-google-maps-with-deep-learning-and-street-view/), 2017.
[^business-api]: [Business Information API: Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations).
[^service-area-policy]: [Google Business Profile: Manage your service areas](https://support.google.com/business/answer/9157481), product eligibility and address settings.
[^service-area-test]: Colan Nielsen, [Does the Service Area in Your Google Business Profile Impact Ranking?](https://www.sterlingsky.ca/does-the-service-area-in-google-my-business-impact-ranking/), updated September 22, 2026.
[^citation-test]: SOCi, [Does Long-Tail Syndication Still Work?](https://www.soci.ai/insights/long-tail-syndication-still-work-local-search/), May 24, 2024.
[^review-test]: Joy Hawkins, [Does the Number of Google Reviews Impact Ranking?](https://www.sterlingsky.ca/number-of-reviews-impact-ranking/), April 30, 2025.
[^review-integrity]: Ian Leader, [How reviews on Google Maps work](https://blog.google/products-and-platforms/products/maps/how-google-maps-reviews-work/), February 2, 2022.
[^geo-topics]: [Google Content Warehouse: RepositoryAnnotationsGeoTopicality](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.RepositoryAnnotationsGeoTopicality.html).
[^landing-page-test]: Elizabeth Rule, [The Ultimate Cheat Sheet to Google Business Profile Landing Pages](https://www.sterlingsky.ca/google-business-profile-landing-pages/), February 13, 2023.
[^performance-api]: [Business Profile Performance API: DailyMetric](https://developers.google.com/my-business/reference/performance/rest/v1/DailyMetric).
[^geotag-test]: Joy Hawkins, [Does Geotagging Photos Influence Ranking?](https://www.sterlingsky.ca/geotagging-photos-impact-ranking/), January 15, 2024.
[^geotag-study]: Jake Hundley, [How geotagging photos affects Google Business Profile rank: Study](https://searchengineland.com/geotagging-photos-google-business-profile-rank-453525), March 25, 2025. Sequential five-week control and intervention periods.
