# Oyster Rank

Oyster Rank is Google's documented system for estimating the importance of businesses, buildings, roads, cities, landmarks, and other geographic entities within Geostore, the infrastructure that represents places in Google Maps.[^rank-details][^feature][^signals]

A business can build prominence independently of individual queries and search locations. Its relevance to the query, geographic context, and other ranking systems determine how that prominence translates into local visibility.

## How Oyster Rank works

Geostore represents each geographic entity as a Feature, which can contain its identity, names, coordinates, relationships, business information, and rank.

Oyster Rank's documented calculation extracts individual signals, normalizes their values, and combines them using a mixer suited to the entity type.[^rank-details][^rank-signal][^feature]

```mermaid
flowchart TD
    A[Observations about a geographic entity] --> B[Individual signal extraction]
    B --> C[Normalize signal values]
    C --> D[Select and apply signal mixer]
    D --> E[Geographic importance]
```

### Signal extraction and normalization

Review counts, geographic area, and population use different units. Normalization converts such measurements into comparable importance estimates.

The documented `RankSignalProto` structure separates the original measurement from the normalized estimate of importance. Common signals use shared interpretation code. Provider-specific signals require a normalized value supplied by the provider.[^rank-signal]

| Field | Meaning |
| --- | --- |
| `type` | Identifies the signal. |
| `raw_scalar` | Original numeric measurement. |
| `raw_string` | Original string measurement. |
| `rank` | Signal-specific importance estimate from 0 to 1. |
| `metadata` | Information associated with the signal. |

Doubling a raw measurement can change its normalized value by a different proportion.

### Signal mixing

The `RankDetailsProto` structure associates a collection of signals with a `signal_mixer_type`. Historically, the documented calculation combined signal values into a weighted sum.[^rank-details][^feature]

Different entity types require different measures of importance, such as city population, airport infrastructure, or restaurant reputation. The protocol catalog recovered in August 2026 contains 35 mixer identifiers, including sentinel and test values.[^signals]

Web documents, business references, and physical properties can contribute to geographic scoring. Historical Google patents describe transforming and combining measurements from web documents and business references[^prominence-patent] and using physical properties to score features for search and map rendering.[^geographic-patent]

### Oyster Rank and PlaceRank

The recovered schema contains two distinct PlaceRank identifiers:

| Identifier | Value | Role |
| --- | ---: | --- |
| `MIXER_PLACERANK` | 18 | A signal-combination regime. |
| `SIGNAL_GOOGLE_LOCALSEARCH_PLACERANK` | 3200 | A signal type within the Oyster Rank vocabulary. |

The mixer and signal both appear in the recovered Geostore schema. Their precise computational relationship remains undisclosed.[^signals]

Oyster Rank estimates geographic importance. [PageRank](../../how-google-search-works/ranking/quality/pagerank/) measures importance within the web link graph. A business's website can accumulate web authority while the associated place accumulates its own evidence of importance.

## Oyster Rank signals

The recovered `RankSignalProto.Signal` enumeration contains 72 values: 25 marked deprecated, 46 substantive nondeprecated signal identifiers, and `SIGNAL_UNKNOWN`. Current activation and weights for these signals remain undisclosed.[^signals]

### Business-related signals

These selected signal names and numeric IDs come from the recovered protocol enumeration. The concepts are interpretations of the identifiers.

| Signal | ID | Concept |
| --- | ---: | --- |
| `SIGNAL_WEBSCORE` | 1007 | Web-derived score |
| `SIGNAL_GOOGLE_AUTHORITYPAGE_PAGERANK_CONFIDENCE` | 3112 | Confidence associated with an authority-page PageRank signal |
| `SIGNAL_GOOGLE_REVIEWS` | 3113 | Google review evidence |
| `SIGNAL_GOOGLE_WEB_QUERYVOL` | 3114 | Web search demand |
| `SIGNAL_GOOGLE_LISTING_IMPRESSIONS` | 3116 | Listing exposure |
| `SIGNAL_GOOGLE_INFOWINDOW_VIEWS` | 3117 | Views of place information |
| `SIGNAL_GOOGLE_DIRECTION_REQUESTS` | 3118 | Requests for directions |
| `SIGNAL_GOOGLE_HOMEPAGE_CLICKS` | 3119 | Clicks to the associated homepage |
| `SIGNAL_GOOGLE_CHAIN_STORES` | 3120 | Chain-store information |
| `SIGNAL_PLACE_INSIGHTS_LANDMARK` | 3500 | Landmark character |
| `SIGNAL_PLACE_INSIGHTS_POPULARITY` | 3501 | Place popularity |
| `SIGNAL_PLACE_INSIGHTS_PROMINENCE` | 3502 | Place prominence |
| `SIGNAL_PLACE_INSIGHTS_APPROACHABILITY` | 3503 | Approachability |
| `SIGNAL_PLACE_INSIGHTS_TOTAL_ROAD_SEGMENT_USAGE` | 3504 | Usage of the surrounding road network |

See the [complete Geostore archive](https://think.resoneo.com/google-map-dissected/archive/) for the full signal and mixer enumerations.[^signals]

The signal vocabulary covers web presence, customer demand, reputation, and the physical environment. A complete Business Profile addresses only part of that evidence.

### Deprecated signals

The recovered catalog marks these local-search signals as deprecated:

| Identifier | ID |
| --- | ---: |
| `SIGNAL_GOOGLE_MAPS_NAVBOOST_CLICKS` | 3107 |
| `SIGNAL_GOOGLE_MAPS_NAVBOOST_CLICKTHROUGH_RATE` | 3108 |
| `SIGNAL_GOOGLE_AUTHORITYPAGE_PAGERANK` | 3111 |
| `SIGNAL_GOOGLE_WEBPAGE_REFERENCE_DOMAINS` | 3115 |

Deprecation marks a specific signal identifier as retired or discouraged. Equivalent link and behavioral evidence can still be represented elsewhere in local ranking.[^signals]

## How importance contributes to local rankings

Geographic importance can be calculated before a user submits a query. Local retrieval also accounts for the searcher's intent, location, and available candidates.

A 2011 Google-affiliated study describes an architecture that precomputes place scores and adjusts candidate scores for the query location during retrieval.[^directions-paper] The public Places API exposes separate popularity, distance, and relevance ranking preferences.[^places-api]

Evaluate four dimensions when diagnosing local rankings:

| Dimension | Question |
| --- | --- |
| Entity identity | Does Google associate accurate information with the correct business? |
| Relevance | Does the business satisfy the particular search? |
| Geographic fit | Is the business a useful result in the searcher's context? |
| Importance | What evidence establishes the significance of the place? |

A prominent roofing company may appear across a broader market than a lesser-known competitor when it matches the requested service and geographic intent.

Geographic candidate selection also depends on the supply of relevant businesses. Experiments on an undocumented Maps search surface in 2026 found a median farthest-result distance of 0.98 km for pharmacy searches in Paris, compared with 32.96 km for the same query in rural Lozère. Removing geographic weighting produced a highly stable ordering among shared candidates.[^maps-study]

The experiment demonstrates a nongeographic ordering component. Its connection to Oyster Rank remains unknown.

Map rendering adds another decision. A business can appear in a search result list while its map label remains hidden because of zoom, label priority, or available space.[^maps-study] Measure the search surface and geographic coordinates that actually matter to your customers.

## What Oyster Rank means for local SEO

Build business prominence and improve relevance to specific searches.

### Grow genuine demand

Search volume, reviews, direction requests, and website interactions appear in the importance signal catalog.[^signals] A recognizable business that attracts real customers creates opportunities for these measurements to accumulate.

Direction requests can help estimate place popularity, including for businesses without reviews. A 2011 study examined approximately 49.5 million direction requests associated with 128,159 businesses and demonstrated this use.[^directions-paper]

User interactions play a relatively small role in local ranking, according to Google's May 2025 proposed court findings citing Elizabeth Reid's testimony. The submission identifies reviews and distance as predominant considerations.[^court]

Invest in useful services, repeat customers, referrals, recognizable branding, and meaningful discovery. Artificial clicks, searches, and direction requests have no established causal benefit from the Oyster Rank evidence.

### Strengthen the entity's web presence

Google associates businesses with web resources through geographic schemas. Its Webref structures represent document relationships to entities and their topicality.[^webref] Authoritative documents and external business references can contribute to geographic prominence, as described in historical patents.[^prominence-patent]

Publish useful pages about the actual business and its services with [Local Website SEO](../local-website-seo/). Earn credible references from relevant publishers, associations, and local organizations. Keep information about the business aligned across the sources customers use.

See [Local Citations & Business Data](../local-citations-and-business-data/) and [Link Building](../../link-building/) for those workflows.

### Develop reputation

Genuine reviews provide evidence of customer experiences and can improve local rankings. Review acquisition experiments have observed gains, especially at low review counts.[^review-count]

Build an ongoing, policy-compliant review process and improve the experience customers describe. See [Reviews & Reputation](../reviews-and-reputation/) for the evidence and implementation.

### Improve query relevance

Establish relevance through accurate categories, services, and content about the work you perform. Repeated field tests of predefined Business Profile services have demonstrated improvements for related searches.[^services-test]

Use [Google Business Profile & Maps](../google-business-profile-and-maps/) to represent the business accurately. Evaluate specific services and markets before attributing weak visibility to a lack of prominence.

## Can Oyster Rank be measured?

Google exposes no public Oyster Rank score for individual businesses.

The 2024 documentation instructs developers to treat the original `FeatureProto.rank` field as deprecated. Although the field remains in the recovered 2026 schema, its current consumers and any replacement are unknown. The recovered `RankDetailsProto` also contains 15 reserved field numbers; the archive does not expose the original weighting configuration.[^feature][^signals]

Current coefficients, signal transformations, and production integration remain undisclosed. No public local SEO metric directly measures Oyster Rank.

Use [Local Rank Tracking & Measurement](../local-rank-tracking-and-measurement/) to monitor local search visibility across a fixed set of queries, geographic points, and observation times. Track review trends, business references, search demand, and customer outcomes. These measurements help identify where to improve the business's representation and competitive position.

[^rank-details]: [Google Content Warehouse: GeostoreRankDetailsProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreRankDetailsProto.html), Oyster Rank reference, signal extraction, and mixer selection.
[^rank-signal]: [Google Content Warehouse: GeostoreRankSignalProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreRankSignalProto.html), normalization and provider-specific signals.
[^feature]: [Google Content Warehouse: GeostoreFeatureProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreFeatureProto.html), `rank` and `rankDetails` field documentation.
[^signals]: RESONEO, [Geostore comparative archive](https://think.resoneo.com/google-map-dissected/archive/), August 2026; [downloadable JSON](https://think.resoneo.com/google-map-dissected/archive/dump/geostore-archive.json), `RankSignalProto.Signal` and `RankDetailsProto.SignalMixerType` enumerations.
[^prominence-patent]: Google patent [US7822751B2: Scoring local search results based on location prominence](https://patents.google.com/patent/US7822751B2/en), October 26, 2010; historical mechanism.
[^geographic-patent]: Google patent [US8745041B1: Ranking of geographic information](https://patents.google.com/patent/US8745041B1/en), June 3, 2014, and [US11941009B1](https://patents.google.com/patent/US11941009B1/en), March 26, 2024.
[^directions-paper]: Petros Venetis et al., [Hyper-Local, Directions-Based Ranking of Places](https://research.google/pubs/hyper-local-directions-based-ranking-of-places/), PVLDB, 2011, sections 1 and 4.
[^places-api]: [Google Places API: RPC reference](https://developers.google.com/maps/documentation/places/web-service/reference/rpc/google.maps.places.v1), Nearby Search and Text Search ranking preferences.
[^maps-study]: RESONEO, [Google Map dissected](https://think.resoneo.com/google-map-dissected/), August 2026, sections 18 to 20 and 30 to 32.
[^court]: [Google's proposed findings of fact and conclusions of law, Document 1373](https://www.courthousenews.com/wp-content/uploads/2025/05/google-proposed-findings-of-fact-search-remedy-trial.pdf#page=122), May 29, 2025, paragraph 563, citing Reid testimony 3461:12-24; litigation submission.
[^webref]: [Google Content Warehouse: RepositoryWebrefDetailedEntityScores](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.RepositoryWebrefDetailedEntityScores.html).
[^review-count]: [Sterling Sky: Does the number of reviews impact ranking?](https://www.sterlingsky.ca/number-of-reviews-impact-ranking/), April 2025.
[^services-test]: [Sterling Sky: Do services in Google Business Profile impact ranking?](https://www.sterlingsky.ca/services-in-google-business-profile-impact-ranking/), tests beginning in 2019 and 2022.
