# Local Citations & Business Data

A local citation is a reference to a business on another website or platform. It can include the business name, address, phone number (NAP), website, and other identifying information.

Citations serve two purposes: they help customers discover and contact a business, and they provide information that search systems can associate with that business.

Local citation management starts with accurate business data. Establish the business's identity, distribute useful information through relevant sources, and correct conflicts as they appear.

## How search systems identify businesses

Search systems need to determine whether information from several sources refers to the same business.

Google's Actions Center provides a concrete example. Its partner-feed matching system associates business records with Google Maps places using the name, address, coordinates, phone number, and website URL. A successful match connects the partner's identifier with a Google Place ID.[^poi-matching]

Missing address details, shared corporate phone numbers, and duplicate listings can make matching difficult, particularly when several locations operate under the same brand.

Google's internal `GeostoreFeatureProto` represents geographic features with identifiers, names, geometry, and business information. RESONEO's 2026 technical investigation documented how Geostore combines information from different providers and records the origin of individual data fields.[^geostore][^resoneo]

A business can appear in many directories because those directories use information from the same provider. Count these as separate customer discovery opportunities, while recognizing their shared data source. When incorrect details recur across several listings, investigate the originating record.

Google also gathers business information directly from the real world. Its 2017 research describes extracting business names from Street View imagery to improve geographic data.[^streetview]

## NAP consistency

NAP stands for **name, address, and phone number**. These are important business identifiers, especially when matching a specific location across platforms.

Consistency means that the information describes the same business and reflects its current operations.

Google's Address Validation API standardizes addresses and validates individual address components. Google's open-source `libphonenumber` library parses, normalizes, and compares telephone numbers. These demonstrate the ability to recognize equivalent representations of the same information.[^address-validation][^phone-library]

| Example | What it means |
| --- | --- |
| 125 Main Street and 125 Main St. | Equivalent address formatting. |
| Suite 200 and Ste 200 | Equivalent unit information. |
| (208) 555-0100 and +1 208-555-0100 | Equivalent telephone numbers. |
| 125 Main Street, Suite 200 and Suite 300 | Potentially different business locations. |
| A former office address and the current address | Outdated location information that needs correction. |
| Two valid phone numbers reaching the same location | Legitimate contact alternatives. |

Use consistent formatting when it is convenient to maintain. Prioritize missing or inaccurate information that prevents customers from reaching the business or makes its identity ambiguous.

### Call tracking numbers

Call tracking can coexist with accurate business data. Google's Business Information API supports a primary telephone number and up to two additional telephone numbers.[^business-api]

When using a dedicated tracking number on a Business Profile, keep the established business number as an additional number where appropriate. Ensure that the tracking number reaches the correct location and remains under the business's control. This is a configuration recommended by Whitespark for attributing calls while retaining the established number.[^call-tracking]

Document which numbers belong to each location. Update listings when changing providers or retiring numbers so customers continue to reach the business.

## Types of local citations

Structured citations present business information in dedicated listing fields. Examples include maps, directories, and industry platforms.

Unstructured citations appear within other content, such as a news article mentioning a restaurant, a chamber of commerce's member announcement, or an association's description of a local business. They may contain a link to the business's website.

Google's historical location-prominence patent describes associating documents with businesses through identifying information and using associated references as evidence of prominence.[^prominence-patent] A citation's significance depends on the source and its relationship to the business.

| Source | Examples | Main purpose |
| --- | --- | --- |
| Business-owned | Official website, location pages, store locator | Establish the authoritative business information |
| Consumer platforms | Google Maps, Apple Maps, Bing, Yelp | Help customers find and evaluate businesses |
| Industry and regional sources | Professional directories, local associations, chambers of commerce | Reach relevant audiences |
| Independent publications | News stories, community resources, event coverage | Provide references and recognition |
| Data aggregators | Business-data collection and distribution services | Supply information to downstream platforms |

Citations and backlinks can overlap. A directory listing with a website link provides both a business reference and a hyperlink. Use [Link Building](../../link-building/) to evaluate the link's relevance and editorial value.

## How business data spreads

Data aggregators collect, verify, and distribute business information. Data Axle, for example, describes matching records against its database, verifying business details, and distributing information to other platforms.[^data-axle]

Apple's Maps acknowledgements identify suppliers including Foursquare and Localeze. Other services distribute information by updating platforms through merchant-authorized integrations.[^apple-data][^transunion]

These relationships change. Before paying for a listing service, examine which destinations it actually covers, how it verifies records, and how it handles corrections, ownership, and cancellations.

A directory's published information may be maintained by the business itself, received through a data feed, supplied by users, or assembled from several sources. When the same incorrect address appears repeatedly, identify whether an upstream provider still holds the old record.

## How citations affect local SEO

Accurate citations help establish a consistent business identity and make its information available where customers search. Additional directory submissions offer diminishing practical value once the business has established its presence on the important platforms.

BrightLocal's 2018 study of 122,125 businesses found that first-position businesses averaged 86 citations while tenth-position businesses averaged 75. This was an observational comparison. More established businesses can acquire both stronger rankings and more citations.[^citation-correlation]

SOCi's randomized 2024 experiment provides stronger evidence about the incremental value of directory distribution. It assigned 451 locations across three retail and healthcare brands to different groups. All had existing management of major-platform listings. The group receiving additional smaller-directory distribution showed no measurable incremental improvement in rankings, impressions, or customer actions after five months.[^citation-trial]

The experiment supports a clear priority: establish the foundational listings and correct meaningful inaccuracies before investing in additional directory coverage. The effect of creating a new business's first major listings is a different question from expanding an established business's directory footprint.

### Directory visibility matters

Directories can attract customers directly through their own search visibility.

BrightLocal examined 8,000 organic results across 800 searches in 20 industries and 20 US cities in October 2024. Directories occupied 31% of the sampled organic results.[^directory-visibility]

Research the search results for the services and markets the business targets. Identify the directories, associations, and publications customers already encounter. Establish a useful presence on those sources when the business qualifies.

Choose listing opportunities according to customer relevance, accuracy, discoverability, and maintenance cost. Track the visits, leads, and other outcomes they produce.

## Audit and correct local citations

### 1. Establish a business record

Maintain an authoritative record for each business location. Include:

- An internal location identifier and known platform identifiers.
- The public business name and genuine trading-name variations.
- The correct address, unit, coordinates, and service-area configuration.
- Current contact numbers, hours, and official website URL.
- Previous names, addresses, and numbers needed to identify outdated records.

Keep private operational information separate from publicly distributable information. Google notes that a place may have multiple Place IDs and that those identifiers can change.[^place-id] Retain the current listing URL and platform identifier for each important source.

### 2. Discover and classify existing listings

Search using the business name, current and former addresses, and known phone numbers. Audit major consumer platforms, relevant industry directories, and the sources supplying their data.

| Finding | Action |
| --- | --- |
| Missing listing on a relevant platform | Create or claim a listing if the business qualifies. |
| Incorrect phone, address, hours, or website | Correct the existing information. |
| Equivalent abbreviations or formatting | Keep the record if its meaning is accurate. |
| Duplicate records for the same business | Resolve the duplicate through the platform's process. |
| Separate businesses incorrectly combined | Establish their distinct identities and request separation. |
| Old business information still being distributed | Identify and update the upstream source. |

Record the listing URL, observed information, issue, correction status, and date checked. Prioritize errors that directly affect customer access and records on important sources.

### 3. Correct and verify the published data

Claim existing listings where possible. Update the business's official website, major customer-facing platforms, and relevant data providers. Supply accurate evidence when verification is required.

Verify the publicly displayed information after a correction. Some changes require review or additional verification, and downstream copies can update at different times.

Use [Google Business Profile & Maps](../google-business-profile-and-maps/) for profile ownership, verification, Google-specific duplicates, and restrictions.

### Worked example: A business relocation

A dental practice moves to a new suite. Its website and Business Profile display the new address, but several directories still show the old suite.

Start by confirming which listings show the old information and whether they share a supplier. Update the relevant provider's record and correct important customer-facing listings directly where possible. Preserve the practice's existing identity and review any duplicate records created during the move.

Check that directions, telephone numbers, appointment links, and the location page all work. Revisit the corrected listings until the new information is published, and monitor whether the former address reappears.

## Maintain business information over time

Business information changes when locations move, hours change, phone numbers are replaced, or businesses close. Build these changes into the business's listing maintenance process.

For a multi-location business, maintain a separate record for each location alongside shared brand information. Use location-specific contact details and identifiers to distinguish branches. Google’s Actions Center documentation specifically identifies shared contact information and incomplete location details as potential matching problems.[^poi-matching]

Service-area businesses should use platforms that support hidden-address configurations when their operating address is private. Check a provider's publication settings and downstream distribution before supplying a residential address. Follow each platform's eligibility and privacy requirements.[^data-axle-policy][^yelp-policy]

Monitor the information customers actually see, the accuracy of priority listings, recurring data conflicts, referral visits, and customer acquisition. Recheck important sources after business changes. Use [Local Rank Tracking & Measurement](../#local-rank-tracking--measurement) to evaluate visibility alongside business outcomes.

[^poi-matching]: [Google Actions Center: POI entity matching](https://developers.google.com/actions-center/verticals/local_vss/partner-portal/inventory/poi-entity-matching), partner-feed entity matching.
[^geostore]: [Google Content Warehouse: GeostoreFeatureProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreFeatureProto.html).
[^resoneo]: RESONEO, [Google Map dissected](https://think.resoneo.com/google-map-dissected/), August 2026, sections 4 to 6.
[^streetview]: Google Research, [Updating Google Maps with Deep Learning and Street View](https://research.google/blog/updating-google-maps-with-deep-learning-and-street-view/), May 2017.
[^address-validation]: [Google Maps Platform: Address Validation API overview](https://developers.google.com/maps/documentation/address-validation/overview).
[^phone-library]: Google, [libphonenumber](https://github.com/google/libphonenumber), open-source telephone number parsing, formatting, and matching.
[^business-api]: [Google Business Information API: Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations), phoneNumbers.
[^call-tracking]: Darren Shaw, [Whitespark: Call Tracking Numbers and Google Business Profiles](https://whitespark.ca/blog/call-tracking-numbers-google-business/), January 2018.
[^prominence-patent]: Google patent [US7822751B2: Scoring local search results based on location prominence](https://patents.google.com/patent/US7822751B2/en), 2010.
[^data-axle]: [Data Axle: Local listings management](https://www.data-axle.com/marketing-solutions/local-listings-management/), provider capabilities.
[^apple-data]: [Apple Maps: Data attributions](https://gspe21-ssl.ls.apple.com/html/attribution.html).
[^transunion]: [TransUnion: Digital Business Profiles](https://www.transunion.com/lp/digital-business-profiles) and [Neustar privacy notice](https://www.transunion.com/privacy/neustar), distribution and authorized Google integrations.
[^citation-correlation]: [BrightLocal: SEO citations study](https://www.brightlocal.com/research/seo-citations-study/), August 2018.
[^citation-trial]: [SOCi: Does Long-Tail Syndication Still Work?](https://www.soci.ai/insights/long-tail-syndication-still-work-local-search/), May 24, 2024.
[^directory-visibility]: [BrightLocal: Business Listings Visibility Study](https://www.brightlocal.com/research/business-listings-visibility-study/), October 2024.
[^place-id]: [Google Places API: Place IDs](https://developers.google.com/maps/documentation/places/web-service/place-id).
[^data-axle-policy]: [Data Axle: Local Listings Premium documentation](https://local-listings-premium.data-axle.com/docs), submission requirements.
[^yelp-policy]: [Yelp: Guidelines for business information](https://www.yelp-support.com/article/What-are-the-guidelines-for-business-information?l=en_us), address exceptions.
