# Oyster Rank

Oyster Rank is Google's documented system for estimating the importance of geographic entities within Geostore, the infrastructure that represents places in Google Maps.

Local search involves three different problems: understanding the business, estimating its importance, and determining how well it satisfies a particular search. Oyster Rank addresses the importance problem. Its documented scope includes businesses, buildings, roads, cities, landmarks, and other geographic features.[^rank-details][^feature][^signals]

For local SEO, this means a business can build underlying prominence independently of the search terms and locations for which it competes. Relevant services, geographic context, and other ranking systems determine how that prominence translates into visibility.

## How Oyster Rank works

Geostore represents a geographic entity as a Feature. Each feature can carry its identity, names, coordinates, relationships, business information, and rank.

The documented Oyster Rank calculation combines several individually extracted and normalized signals. Different mixing regimes account for the kind of entity being scored.[^rank-details][^rank-signal][^feature]

```mermaid
flowchart TD
    A[Observations about a geographic entity] --> B[Individual signal extraction]
    B --> C[Normalize signal values]
    C --> D[Select and apply signal mixer]
    D --> E[Geographic importance]
```

### Signal extraction and normalization

Raw observations can use different units. Review counts, geographic area, population, and other measurements require interpretation before they can contribute to a common score.

The documented `RankSignalProto` structure separates the original measurement from the normalized estimate of importance. Common signals use shared interpretation code. Provider-specific signals require a normalized value supplied by the provider.[^rank-signal]

| Field | Meaning |
| --- | --- |
| `type` | Identifies the signal. |
| `raw_scalar` | Original numeric measurement. |
| `raw_string` | Original string measurement. |
| `rank` | Signal-specific importance estimate from 0 to 1. |
| `metadata` | Information associated with the signal. |

The normalization stage matters because raw counts alone cannot tell us how much a signal changes the score. Doubling a measurement does not necessarily double its normalized contribution.

### Signal mixing

The `RankDetailsProto` structure associates a collection of signals with a `signal_mixer_type`. The historical documentation describes the combined feature rank as a weighted sum of signals.[^rank-details][^feature]

The August 2026 recovered protocol catalog contains 35 mixer identifiers, including sentinel and test values. Different entity types have different measurements available. The population of a city, the infrastructure of an airport, and the reputation of a restaurant describe different forms of importance.[^signals]

Google has previously documented this approach to geographic ranking. Its location-prominence patent describes transforming and combining measurements from web documents and business references before applying geographic scoring.[^prominence-patent] A separate geographic-ranking patent family describes scoring features using physical properties and applying those scores to search and map rendering.[^geographic-patent]

### Oyster Rank and PlaceRank

The recovered schema contains two distinct PlaceRank identifiers:

| Identifier | Value | Role |
| --- | ---: | --- |
| `MIXER_PLACERANK` | 18 | A signal-combination regime. |
| `SIGNAL_GOOGLE_LOCALSEARCH_PLACERANK` | 3200 | A signal type within the Oyster Rank vocabulary. |

Both belong to the recovered Geostore schema. Their precise computational relationship remains undisclosed.[^signals]

Oyster Rank concerns the importance of geographic features. [PageRank](../../how-google-search-works/ranking/quality/pagerank/) concerns authority within a web link graph. A business's website can accumulate web authority while the associated place accumulates its own evidence of importance.

## Oyster Rank signals

The recovered `RankSignalProto.Signal` enumeration contains 72 values. Twenty-five are explicitly marked deprecated, and one of the remaining values is `SIGNAL_UNKNOWN`. The 46 substantive nondeprecated identifiers describe available signal types. Their presence in the schema does not establish current activation or weight.[^signals]

### Business-related signals

The following selected identifiers are relevant to understanding business prominence. Their names and numeric IDs come from the recovered protocol enumeration. The meanings below describe the concepts represented by those names.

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

The vocabulary reveals a system designed to combine information about a business's web presence, customer demand, reputation, and physical environment. In practical terms, a complete Business Profile addresses only part of the available evidence about a place.

### Deprecated signals

Several particularly interesting local-search signal names are deprecated in the recovered catalog:

| Identifier | ID |
| --- | ---: |
| `SIGNAL_GOOGLE_MAPS_NAVBOOST_CLICKS` | 3107 |
| `SIGNAL_GOOGLE_MAPS_NAVBOOST_CLICKTHROUGH_RATE` | 3108 |
| `SIGNAL_GOOGLE_AUTHORITYPAGE_PAGERANK` | 3111 |
| `SIGNAL_GOOGLE_WEBPAGE_REFERENCE_DOMAINS` | 3115 |

These entries document historical signal definitions. Deprecation means a particular identifier has been retired or discouraged; equivalent information can still be represented elsewhere. It would be incorrect to conclude that links or behavioral evidence have disappeared from local ranking on this basis.[^signals]

## How importance contributes to local rankings

Oyster Rank provides a model for geographic importance that can exist before a user submits a query. Local retrieval then has to account for the searcher's intent, location, and available candidates.

Google-affiliated research published in 2011 describes an architecture that calculates place scores in advance, then adjusts candidate scores according to the query location during retrieval.[^directions-paper] The public Places API also exposes distinct popularity, distance, and relevance ranking preferences.[^places-api]

These mechanisms support a useful model for diagnosing local performance:

| Dimension | Question |
| --- | --- |
| Entity identity | Does Google associate accurate information with the correct business? |
| Relevance | Does the business satisfy the particular search? |
| Geographic fit | Is the business a useful result in the searcher's context? |
| Importance | What evidence establishes the significance of the place? |

A highly prominent roofing company may appear across a broader market than a lesser-known competitor. It still needs to match the requested service and geographic intent.

Geographic candidate selection also depends on the supply of relevant businesses. Experiments on an undocumented Maps search surface in 2026 found a median farthest-result distance of 0.98 km for pharmacy searches in Paris, compared with 32.96 km for the same query in rural Lozère. Removing geographic weighting produced a highly stable ordering among shared candidates.[^maps-study]

This demonstrates a nongeographic ordering component alongside geography. The experiment did not identify that ordering as the Oyster Rank score.

Map rendering adds another decision. A business can appear in a search result list while its map label remains hidden because of zoom, label priority, or available space.[^maps-study] Measure the search surface and geographic coordinates that actually matter to your customers.

## What Oyster Rank means for local SEO

Build the business's importance and its ability to satisfy specific searches as separate optimization goals.

### Grow genuine demand

Search volume, review evidence, directions requests, and website interactions are represented in the importance signal catalog.[^signals] A business that becomes more recognizable and attracts real customers creates more opportunities for these measurements to accumulate.

There is research support for using such data. A 2011 study examined approximately 49.5 million direction requests associated with 128,159 businesses. It found that directions data could help estimate place popularity and supplied information for businesses without reviews.[^directions-paper]

There is also reason to avoid overemphasizing engagement. Google's May 2025 proposed court findings, citing Elizabeth Reid's testimony, characterize user interaction data as a relatively small part of local ranking and identify reviews and distance as predominant considerations.[^court]

Invest in useful services, repeat customers, referrals, recognizable branding, and meaningful discovery. Artificial clicks, searches, and direction requests have no established causal benefit from the Oyster Rank evidence.

### Strengthen the entity's web presence

Google's geographic schemas associate businesses with web resources. Webref structures also represent document relationships to entities and their topicality.[^webref] Historical prominence patents describe the importance of authoritative documents and external business references.[^prominence-patent]

Publish useful pages about the actual business and its services. Earn credible references from relevant publishers, associations, and local organizations. Keep information about the business aligned across the sources customers use.

See [Local Citations & Business Data](../local-citations-and-business-data/) and [Link Building](../../link-building/) for those workflows.

### Develop reputation

Genuine reviews contribute evidence about the business's customer experiences. Review acquisition experiments have observed local ranking gains as businesses gained reviews, especially at low review counts.[^review-count]

Build an ongoing, policy-compliant review process and improve the experience customers describe. See [Reviews & Reputation](../reviews-and-reputation/) for the evidence and implementation.

### Improve query relevance

A strong reputation cannot establish that a business offers a particular service. Categories, services, and relevant content help connect the business with customer intent. Repeated field tests of predefined Business Profile services have demonstrated improvements for related searches.[^services-test]

Use [Google Business Profile & Maps](../google-business-profile-and-maps/) to represent the business accurately. Evaluate specific services and markets before attributing weak visibility to a lack of prominence.

## Can Oyster Rank be measured?

Google exposes no public Oyster Rank score for individual businesses.

The 2024 documentation instructs developers to treat the original `FeatureProto.rank` field as deprecated. Although the field remains in the recovered 2026 schema, its current consumers and any replacement are unknown. The recovered `RankDetailsProto` also contains 15 reserved field numbers; the archive does not expose the original weighting configuration.[^feature][^signals]

The useful conclusion is that Google has documented geographic importance as a distinct scoring problem. Current coefficients, signal transformations, and production integration remain undisclosed. No public local SEO metric can be treated as a direct measurement of Oyster Rank.

Monitor local search visibility across a fixed set of queries, geographic points, and observation times. Track review trends, business references, search demand, and customer outcomes. These measurements help identify where to improve the business's representation and competitive position.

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
