# Search Performance Measurement

**Start a Search decline with query × page, not a sitewide average.** Query totals hide which resource appeared. Page totals hide which searches changed. Their combination helps distinguish lost demand, ranking weakness, changed result response, and a different audience mix.

Search Console supplies first-party observations with specific counting, aggregation, and privacy rules.[^metrics] Use those rules to interpret the pattern before rewriting titles or content.

## Separate Exposure From Response

| Pattern within a defined population | Next evidence |
| --- | --- |
| Impressions fall | Demand, index state, query relevance, competitors, and resource changes |
| Position worsens for stable query/page pairs | Ranking changes and the affected pages' relevance, quality, and link context |
| CTR falls while comparable positions hold | Actual displayed result, SERP features, competing offers, and device mix |
| Clicks move from one URL to another | Canonical selection and old-to-new resource mapping |
| Recent days collapse | Data freshness, extraction coverage, and reporting incidents |

Search Console impressions follow result-specific visibility rules. Average position summarizes the topmost recorded position for the property or page over impressions; it is not one literal rank observed by every searcher.[^metrics]

**A changing average can describe a changing population.** A page earning 100 clicks from 1,000 impressions has 10% CTR. Add another 100 clicks from 10,000 new-query impressions and it has twice the clicks but about 1.82% CTR. Inspect established and newly reached queries separately.

## Preserve Page and Canonical Identity

Most Search performance is credited to Google's selected canonical, with documented exceptions.[^metrics] The URL that receives a visitor can differ from the one receiving report credit.

During migrations and consolidations, join old and new URLs to the resource they represent. A credited-URL change is not automatically a demand loss.

Property aggregation can combine appearances that page rows count separately.[^aggregation] Choose the scope for the question and avoid expecting every page-row sum or average to equal the property chart.

## Extract Enough of the Query Population

Use the UI or API for focused diagnosis. Preserve property, search type, dates, dimensions, filters, aggregation, and data state.

The Search Analytics API returns at most 25,000 rows per request and does not guarantee all rows. **Pagination does not remove its internal top-row coverage limit.** Date boundaries use Pacific Time, and recent data can be incomplete.[^api]

Query × page can expose the important pattern, but excessive dimensions make data sparse and extracts larger. Add country, device, and appearance only when they help distinguish the problem.

## Keep Missing Query Text Separate From Zero Demand

Privacy filtering and row limits mean visible query rows can fail to reconcile to higher-level totals. Applying a query filter also changes the included population.[^dimensions]

A query absent from the extract may be withheld or omitted. It is not evidence that nobody searched it. Compare like extractions, and preserve the unexplained portion when the hidden tail could change a decision.

For repeated large-site analysis, Search Console's BigQuery export avoids the ordinary daily row limit.[^bulk-announcement] Anonymized rows can retain metrics while withholding query text.[^bulk] It still is not a raw log of every Google search.

## Calculate Exported Metrics Correctly

For bulk data:

- Compute CTR from total clicks divided by total impressions.
- Use the documented impression-weighted position calculation and position-sum fields.
- Aggregate repeated-key rows as required by the schema.
- Retain anonymized-query flags and their metrics.
- Check export completion and revisions before treating a missing partition as a zero day.

The bulk-export contract documents late revisions, export failures, and aggregation requirements.[^bulk] An unweighted average of row CTRs or positions can produce a misleading overall result.

## Confirm That the Anomaly Is Real

Check the same finalized dates, source, filters, page grouping, and measurement state. Inspect Search Console's published reporting incidents when the pattern is unusual.[^anomalies]

Then compare releases, migrations, demand changes, and competing results. If Search clicks hold but analytics sessions fall, investigate the [post-click measurement path](../site-analytics-outcomes-and-attribution/) before calling it a ranking loss.

A stable cohort can also hide new opportunity. Analyze it to diagnose existing performance, then review additions and losses separately.

## Use CTR as a Diagnostic

Google's disclosed Navboost system uses richer query-document interaction history than the publisher-visible CTR ratio.[^navboost] The evidence does not provide a Search Console CTR threshold that a publisher can target to manipulate rankings.

Use CTR to identify weak result response within comparable contexts. Inspect the displayed title and snippet, the page's promise, competing results, and SERP features. Test repeatable presentation changes through [SEO experiments](../seo-experiments-and-causal-evaluation/) when the population supports it.

The useful conclusion is specific: which resources and searches changed, what the pattern supports, and what to inspect or change next.

[^metrics]: Google Search Console, [Impressions, position, and clicks](https://support.google.com/webmasters/answer/7042828?hl=en), checked October 2, 2026. Metric and canonical-attribution contract; result-specific rules can change.
[^aggregation]: Google Search Console, [Performance report data aggregation](https://support.google.com/webmasters/answer/17011364?hl=en), property-versus-page aggregation, checked October 2, 2026.
[^api]: Google, [Search Analytics query API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query), checked October 2, 2026. Row limits, aggregation, date boundaries, and data-state behavior.
[^dimensions]: Google Search Console, [Dimensions and data groupings](https://support.google.com/webmasters/answer/17011259?hl=en), checked October 2, 2026. Query privacy, filtering, and row coverage.
[^bulk-announcement]: Google Search engineering, [Bulk data export](https://developers.google.com/search/blog/2023/02/bulk-data-export?hl=en), February 21, 2023. Product export announcement and daily-row-limit distinction.
[^bulk]: Google Search Console, [Bulk export table guidelines and reference](https://support.google.com/webmasters/answer/12917991?hl=en), checked October 2, 2026. Table schema, anonymized-query indicators, export logs, revisions, and aggregation requirements.
[^anomalies]: Google Search Console, [Data anomalies](https://support.google.com/webmasters/answer/6211453?hl=en), checked October 2, 2026. Incident record for report interpretation.
[^navboost]: US DOJ, [PXR0357: Pandu Nayak interview notes](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025; Google Content Warehouse, [ResearchScienceSearchNavboostQueryInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ResearchScienceSearchNavboostQueryInfo.html). Disclosed interaction-system concepts; no public CTR-to-ranking formula.
