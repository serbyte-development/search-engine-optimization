# Local Rank Tracking & Measurement

Local rank tracking measures where a business appears in geographically dependent search results. Local SEO measurement connects that visibility with customer interactions, qualified leads, and sales.

A useful measurement system answers three questions:

- Where does the business appear for its target searches?
- How does visibility change across markets, competitors, and time?
- Does that visibility contribute to customer acquisition?

## Local rankings vary by location

Local search produces a distribution of rankings across a geographic market. The position a business holds near its address can differ considerably from its position in another neighborhood.

A November 2026 study of 21 businesses examined 15,295 Google Maps grid points. Businesses appeared in the top three at 66.9% of points within one mile of their respective grid centers and 24.8% of points at eight miles or more. The sample demonstrates geographic variation, with coverage depending on the businesses, queries, and grids studied.[^distance-study]

Geographic context affects organic results as well. A 2025 study of 549 searches across 61 geographic points found greater variation in organic rankings for implicit-location and near-me queries than for searches naming a city.[^organic-proximity]

Measure the geographic distribution of visibility for each important query. See [Local SEO](../) and [Oyster Rank](../oyster-rank/) for the mechanisms behind local relevance, distance, and geographic importance.

## Choose the search surface

Google presents local businesses and website pages through several search interfaces. Each requires its own measurement baseline.

| Surface | What to measure |
| --- | --- |
| Local pack | The business's position within the local results displayed on the main Google Search page. |
| Local Finder | The business's position in the expanded local results reached from Google Search. |
| Google Maps | The business's position in the returned Maps search results. |
| Local organic results | The website page's position among the organic web results for a geographically relevant search. |

A business can occupy different positions across these surfaces for the same query and location. A 2025 comparison across five cities found differences in the businesses returned by Maps, Local Finder, and local packs.[^surfaces]

Keep the result type consistent across scans. Public Places API results have their own retrieval settings, ordering, and result limits. Treat them as a separate data source unless their equivalence to the target search surface has been established.[^places-search]

## Design a geographic rank grid

A rank grid runs the same query at a series of geographic coordinates and records the position of a particular business at each point.

The grid should represent a meaningful customer market. Select its center, boundaries, and spacing according to where customers search and where the business can serve them.

### Configure the measurement

| Setting | Decision |
| --- | --- |
| Target business | Identify the specific business or branch being measured. |
| Keywords | Select important services, explicit city queries, implicit local queries, and branded searches. |
| Geographic points | Cover relevant neighborhoods and markets at a useful resolution. |
| Search surface | Specify Maps, Local Finder, the local pack, or organic results. |
| Search context | Keep device, language, location settings, and other supported search parameters consistent. |
| Result depth | Define the maximum rank collected. |
| Scan schedule | Use comparable weekdays, times, and operating conditions. |

A 5 by 5 grid provides 25 observation points. A 7 by 7 grid provides 49. Closer spacing reveals finer geographic variation within a smaller area. Wider spacing measures a broader market at lower spatial resolution for the same number of points.

For example, a neighborhood dental practice might need a closely spaced grid around its primary market. A specialist contractor serving several towns might need separate grids covering commercially important markets. Exclude irrelevant areas consistently and preserve the selected coordinates when comparing scans.

Choose a fixed query set from [Keyword Research](../../keyword-research/) and the business's actual services. Separate branded searches from non-branded service searches so improvements in brand discovery remain visible.

### Control observation time

Local visibility can change with business opening hours. A 2023 BrightLocal study compared open and closed periods for 50 businesses across ten categories using geographic grids. It found category-dependent differences in local rankings.[^hours-study]

Schedule repeat scans during comparable periods. When a business receives demand both during and outside normal hours, measure those periods separately. Keep the business's real opening hours accurate.

### Identify the correct business

Use a stable internal location identifier and match returned businesses through verified platform identifiers, names, and addresses. Google documents that a place can have multiple Place IDs and that identifiers can change.[^place-ids]

Recheck the business identity after relocations, listing merges, and other profile changes. Preserve the historical relationship between the old and current identifiers. See [Local Citations & Business Data](../local-citations-and-business-data/) for maintaining accurate business records.

## Preserve scan data and collection quality

Store the observation conditions alongside each result. A useful scan record includes the query, coordinates, search surface, timestamp, result depth, target identifier, observed rank, and collection status.

Distinguish four outcomes:

| Status | Meaning |
| --- | --- |
| Found | The business appeared at a recorded position. |
| Outside measured results | A valid search completed without finding the business within the observed depth. |
| Failed | The search or result collection could not be completed reliably. |
| Excluded | The point falls outside the defined measurement sample. |

A business absent from the top 20 has an unknown position beyond the observed results, or may be absent altogether. A failed request provides no ranking observation.

Collection quality materially affects analysis. The 2026 Rank Local distance study excluded 7,776 historical observations because unsuccessful searches and genuine absence from the top 20 could not be distinguished.[^distance-study]

Report the proportion of attempted observations completed successfully. Mark changes to the tool, search surface, grid, or result depth in the measurement history. For example, BrightLocal announced a change from Local Finder to Maps data and expanded its tracking depth from 20 to 100 in October 2026. Such a change creates a new measurement baseline.[^tracker-change]

## Interpret grid metrics

Evaluate both ranking strength and geographic coverage. A business can rank well wherever it appears while remaining absent across much of the measured market.

| Metric | Calculation |
| --- | --- |
| Top-three coverage | Percentage of valid points where the business ranks first, second, or third. |
| Found coverage | Percentage of valid points where the business appears within the measured results. |
| Average observed rank | Mean of the positions at which the business was found. |
| Capped average rank | Mean across valid points, assigning a defined value to absences within the measured depth. |
| Rank distribution | Number or percentage of valid points in selected ranking bands. |

Local Falcon uses Average Rank Position (ARP) for observed top-20 rankings, Average Total Rank Position (ATRP) for a broader grid-level average, and Share of Local Voice (SoLV) for top-three coverage. Verify how a tracking tool handles unranked points, excluded points, and failed requests before comparing metrics across providers.[^falcon-rank][^falcon-scan]

### Example: Interpret a 3 by 3 grid

The following hypothetical scan collects up to 20 positions:

| | | |
| --- | --- | --- |
| 2 | 3 | 5 |
| 7 | 12 | 18 |
| Outside top 20 | Outside top 20 | Failed |

Eight of nine attempted observations are valid. The business appears at six of those eight points.

- **Collection success:** 8 / 9 = 88.9%.
- **Top-three coverage:** 2 / 8 = 25%.
- **Found coverage:** 6 / 8 = 75%.
- **Average observed rank:** 47 / 6 = 7.83.
- **Capped average rank:** (47 + 21 + 21) / 8 = 11.13, using 21 as the declared value for an absence from the top 20.

The capped value summarizes geographic coverage and observed positions using a declared penalty. The actual positions beyond the collection limit remain unknown.

An improvement in average observed rank can conceal a loss of visibility if weaker points disappear from the calculation. Always examine coverage alongside average rank and preserve the same depth and calculation conventions across reporting periods.

### Geographic coverage and customer demand

An equally weighted grid gives every valid sampled coordinate the same importance. Its top-three coverage describes the sampled geography. The share of actual customer searches and impressions requires separate data.

For a demand-weighted estimate, assign weights based on credible evidence of where relevant customers search, and document the weighting method. Population or customer-location data can help approximate demand. Keep the resulting estimate separate from observed Business Profile and website impressions.

## Diagnose ranking changes

Compare the business and its competitors across the same query set, coordinates, time periods, and search surfaces.

| Observation | Investigation |
| --- | --- |
| Weak visibility throughout the grid | Check eligibility, accurate categories, service relevance, business prominence, and competing listings. |
| Strong visibility near the business with weaker coverage farther away | Evaluate geographic competition, market fit, and opportunities to strengthen relevant service and area coverage. |
| Weakness for a particular service | Check how clearly the business's profile and website describe that service. |
| A sudden loss across many searches | Check profile status, business-information changes, indexing, search changes, and measurement integrity. |
| Strong rankings with few customer inquiries | Assess search demand, the offer, reputation, contact options, and landing-page performance. |

Use [Google Business Profile & Maps](../google-business-profile-and-maps/), [Reviews & Reputation](../reviews-and-reputation/), and [Local Website SEO](../local-website-seo/) to investigate the corresponding problems.

A scan can identify a pattern of change. Establishing its cause requires checking the competing explanations and the actual interventions made.

## Measure Business Profile performance

Google's Business Profile Performance API provides daily visibility and interaction metrics for individual business locations.[^daily-metrics]

| Metric | What it measures |
| --- | --- |
| Business impressions | Exposure in Search and Maps, separated by desktop and mobile. |
| Call clicks | Clicks on the profile's call button. |
| Website clicks | Clicks on the website link. |
| Direction requests | Requests for directions to the business. |
| Bookings | Bookings made through Reserve with Google. |
| Messaging clicks | Clicks on a supported messaging button. |

The four impression metrics count a given user once per day within the respective metric. Summing them across devices, search surfaces, or dates can count the same person more than once. Profile reporting can also include activity attributable to advertising.[^daily-metrics][^profile-report]

A call-button click can occur without a completed call. A direction request can occur without a physical visit. Record actual contacts, appointments, and customer outcomes separately.

### Search terms

The monthly search keyword endpoint returns search terms associated with the business's discovery in Search or Maps. Its values represent counts of unique users of each keyword within a month, aggregated across the requested months. Some results provide a threshold below which the actual count falls.[^keyword-metrics]

Use these terms to understand how people discover the business. Preserve threshold values as bounds. The report supplies aggregate discovery information, so it cannot identify the individual queries responsible for particular leads.

## Measure local website performance

Search Console provides impressions, clicks, click-through rate, and average position for website links in Google Search.

Average position reflects the highest qualifying result for the selected property or page grouping, averaged over recorded impressions. Compound search result elements can share a position.[^search-position] It measures observed search exposure under Search Console's reporting conventions.

Use query and page filters to investigate geographic demand and landing-page performance. Search Console supports country and device dimensions, with no city-level searcher-location dimension or dedicated Maps rank dimension. Privacy filtering and row limits can also reduce reported query detail.[^search-api][^search-filter]

A query containing a city name identifies a geographic subject. Its wording alone cannot establish the searcher's physical location.

Keep Search Console and Business Profile metrics separate because website clicks associated with a profile can overlap with other search reporting. Compare the sources alongside each other to evaluate website and listing performance.

## Connect visibility to customer acquisition

Measurement becomes useful to the business when it connects visibility with meaningful outcomes.

Tag the Business Profile's website destination with consistent campaign parameters. For example:

```text
?utm_source=google&utm_medium=organic&utm_campaign=gbp&utm_content=kirkland
```

Google Analytics supports manual campaign parameters for identifying incoming website traffic.[^campaign-tags] These tags help distinguish profile-originating website sessions and locations. A shared profile link can receive traffic from both Search and Maps.

Use call tracking to measure actual calls. A dedicated profile tracking number can identify direct calls, while dynamic number insertion can attribute website calls to their acquisition sources.[^call-tracking]

Track successful form submissions, appointment bookings, and other meaningful actions. Connect these events with business records containing a unique lead identifier, location, acquisition source, qualification status, sales outcome, and revenue.

Google Analytics provides events for generated leads, qualified leads, and converted leads.[^lead-events] Business records remain important for determining whether contacts represent legitimate opportunities and sales.

Deduplicate repeated inquiries and distinguish new qualified leads from spam, duplicate contacts, and existing customer requests. For multi-location businesses, preserve location-level results and calculate combined rates using compatible totals.

## Evaluate changes over time

Establish a baseline before making significant local SEO changes. Keep a record of the intervention, affected locations and pages, dates, and intended outcomes.

Compare matched scans and reporting periods. Account for opening hours, seasonality, competitor changes, search demand, paid campaigns, and changes to the measurement provider.

Where enough comparable locations exist, use a control group to strengthen the evaluation. A 2024 randomized study of directory syndication across 451 business locations illustrates how a comparison group can separate the effect of a proposed intervention from broader changes in local search performance.[^controlled-test]

Attribution assigns observed acquisition outcomes to a source under a defined measurement model. Estimating the incremental effect of an SEO change requires stronger comparative evidence.

Use geographic rankings to identify opportunities, profile and website reports to understand discovery, and qualified customer outcomes to prioritize investment. See [SEO Analytics & Measurement](../../seo-analytics/) for broader performance analysis.

[^distance-study]: Rank Local, [How Google Map Rankings Change With Distance](https://go.ranklocal.ai/data/map-rankings-distance-study), November 2026, methodology and distance-band results.
[^organic-proximity]: Sterling Sky, [2025 Update: How Proximity Impacts Google Organic Results](https://www.sterlingsky.ca/2025-update-how-proximity-impacts-google-organic-results/), August 2025.
[^surfaces]: Miriam Ellis, [Google Maps vs. Local Search](https://searchengineland.com/guide/google-maps-vs-local-search), November 2025, comparison of local search surfaces.
[^places-search]: [Google Places API: Text Search](https://developers.google.com/maps/documentation/places/web-service/text-search), location bias, restriction, result ordering, and limits.
[^hours-study]: BrightLocal, [Study: Business Opening Hours and Local Rankings](https://www.brightlocal.com/research/study-business-opening-hours-and-local-rankings/), December 21, 2023.
[^place-ids]: [Google Places API: Place IDs](https://developers.google.com/maps/documentation/places/web-service/place-id), place identifier behavior.
[^tracker-change]: BrightLocal, [Local Search Grid now uses Google Maps data](https://help.brightlocal.com/hc/en-us/articles/40682754315666-Local-Search-Grid-now-uses-Google-Maps-data), October 2026.
[^falcon-rank]: Local Falcon, [How To Use ARP & ATRP](https://app.localfalcon.com/knowledge-base/kb25-what-does-arp-atrp-mean), updated November 26, 2025.
[^falcon-scan]: Local Falcon, [How To Read a Scan Report](https://app.localfalcon.com/knowledge-base/kb72-how-to-read-a-scan-report), updated October 21, 2026.
[^daily-metrics]: [Google Business Profile Performance API: DailyMetric](https://developers.google.com/my-business/reference/performance/rest/v1/DailyMetric), metric definitions.
[^profile-report]: [Google Business Profile Help: Understand your Business Profile performance](https://support.google.com/business/answer/9918094), reporting scope and interaction definitions.
[^keyword-metrics]: [Google Business Profile Performance API: Monthly search keyword impressions](https://developers.google.com/my-business/reference/performance/rest/v1/locations.searchkeywords.impressions.monthly/list), monthly aggregation and InsightsValue.
[^search-position]: [Search Console Help: What are impressions, position, and clicks?](https://support.google.com/webmasters/answer/7042828), position and aggregation conventions.
[^search-api]: [Search Console API: Search Analytics query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query), dimensions and row limits.
[^search-filter]: [Search Console Help: Advanced filtering and comparison](https://support.google.com/webmasters/answer/17011165), filtering and anonymized queries.
[^campaign-tags]: [Google Analytics Help: URL builders and campaign parameters](https://support.google.com/analytics/answer/11242870).
[^call-tracking]: [CallRail: Dynamic number insertion overview](https://support.callrail.com/hc/en-us/articles/5711814948877-Dynamic-number-insertion-overview).
[^lead-events]: [Google Analytics: GA4 recommended events](https://developers.google.com/analytics/devguides/collection/ga4/reference/events), lead-generation and qualification events.
[^controlled-test]: SOCi, [Does long-tail syndication still work for local search?](https://www.soci.ai/insights/long-tail-syndication-still-work-local-search/), May 2024, randomized location experiment.
