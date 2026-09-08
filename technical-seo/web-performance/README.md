# Web Performance

Web performance is the technical work of delivering pages quickly, responsively, and stably across the devices and networks people actually use. Core Web Vitals provide Google's current real-user metrics for loading, responsiveness, and visual stability. The broader performance system also includes server response time, resource delivery, browser rendering, main-thread work, caching, and third-party code.[^vitals][^performance]

Performance work should begin with the user experience that is actually slow. Field data identifies the affected users and page types. Lab tools then help isolate the network, rendering, or execution work causing the delay.

## Measure the Current Core Web Vitals

The current Core Web Vitals are:[^google-cwv][^vitals]

| Metric | What it measures | Good threshold |
| --- | --- | --- |
| **Largest Contentful Paint (LCP)** | Loading performance through the largest visible content element | At most 2.5 seconds |
| **Interaction to Next Paint (INP)** | Responsiveness across user interactions | At most 200 milliseconds |
| **Cumulative Layout Shift (CLS)** | Unexpected visual movement | At most 0.1 |

Evaluate the thresholds at the **75th percentile** of page visits, with mobile and desktop assessed separately. This means at least three quarters of measured visits should meet or beat the applicable threshold.[^vitals]

The metric set can evolve. INP replaced First Input Delay in 2024, and Google's Web Vitals documentation explicitly describes stable metrics as replaceable when a better measure becomes available.[^vitals]

That lifecycle supports Web Performance as the durable technical discipline above any one fixed metric set.

## Use Field Data to Establish the Real Problem

**Field data** measures visits from real users across their actual devices, connections, locations, browser state, and interactions. Google's Chrome User Experience Report (CrUX) supplies the field data used in PageSpeed Insights and Search Console's Core Web Vitals report.[^vitals][^search-console]

Search Console groups similar URLs and reports LCP, INP, and CLS separately for mobile and desktop. Its group values use the 75th percentile over the previous 28 days. URLs without enough CrUX data can be omitted or represented through a broader origin group.[^search-console]

This makes Search Console useful for finding recurring template-level problems. It is less suitable for diagnosing one specific request or interaction.

For higher-resolution investigation, instrument your own **real-user monitoring (RUM)**. Google's Web Vitals guidance recommends first-party RUM when detailed pageview telemetry is needed to diagnose and react to regressions.[^vitals]

Useful RUM dimensions include:

- page template and route
- device class and viewport
- connection and region
- LCP element or resource
- INP interaction target and interaction type
- CLS attribution and shifted elements
- application release or experiment version

## Use Lab Data to Reproduce and Diagnose

**Lab data** loads a page under controlled device and network conditions. Lighthouse, Chrome DevTools, and the lab portion of PageSpeed Insights make the same test reproducible enough to inspect waterfalls, main-thread work, rendering, and individual resources.[^psi][^field-lab]

Field and lab results can differ because real users have a wider range of hardware, networks, cached state, behavior, and page content. A fast Lighthouse run can coexist with poor CrUX data, and a constrained lab test can be slower than the experience of many real users.[^field-lab]

Use each measurement layer for the question it answers:

| Measurement | Best use |
| --- | --- |
| **Search Console Core Web Vitals** | Find affected URL groups and mobile/desktop patterns from real-user data. |
| **PageSpeed Insights field data** | Inspect CrUX history for a specific URL or origin when enough data exists. |
| **Lighthouse / DevTools** | Reproduce loading and execution problems under controlled conditions. |
| **First-party RUM** | Attribute real-user problems to specific elements, interactions, releases, and audience segments. |

Treat the Lighthouse performance score as a lab summary. Core Web Vitals status comes from real-user measurements at the defined percentile thresholds.[^psi][^vitals]

## Improve LCP by Fixing the Slow Phase

LCP measures when the page's largest visible content element finishes rendering. The total time can be decomposed into four phases:[^lcp]

1. **Time to First Byte (TTFB):** time before the HTML response starts arriving.
2. **Resource load delay:** time before the browser discovers and begins fetching the LCP resource.
3. **Resource load duration:** time spent transferring that resource.
4. **Element render delay:** time between the resource becoming available and the element appearing.

Identify the dominant phase before changing the implementation.

| LCP bottleneck | Typical checks |
| --- | --- |
| High TTFB | Application work, database calls, origin latency, CDN behavior, caching, redirects. |
| Resource starts late | HTML discoverability, preload, `fetchpriority`, CSS background images, JavaScript-inserted content, accidental lazy loading. |
| Resource downloads slowly | Image size and format, compression, CDN distance, competing requests, connection reuse. |
| Element renders late | Render-blocking CSS, main-thread JavaScript, fonts, hydration, client rendering, long tasks. |

The LCP resource should generally be discoverable early in the HTML and receive appropriate loading priority. Above-the-fold hero images are common examples where lazy loading can delay the most important visual resource.[^lcp]

## Improve INP by Fixing the Slow Interaction Phase

INP evaluates responsiveness across interactions during a page visit. A slow interaction has three parts:[^inp]

1. **Input delay:** the browser is busy before the event handler can begin.
2. **Processing duration:** application event handlers execute.
3. **Presentation delay:** style, layout, paint, and rendering work complete before the next frame appears.

Long main-thread tasks can increase input delay. Expensive event handlers increase processing time. Large DOM changes and rendering work can increase presentation delay.[^inp]

Typical remediation includes:

- reducing unnecessary JavaScript execution
- breaking up or yielding long tasks
- deferring nonessential work
- simplifying expensive event callbacks
- reducing repeated layout and style work
- limiting third-party scripts that compete for the main thread
- testing the actual interactions that produce poor field INP

INP problems are often interaction-specific. RUM attribution can identify whether a search box, menu, checkout control, filter, editor, or another interface is responsible for the poor tail experience.

## Improve CLS by Reserving Stable Layout Space

CLS measures unexpected layout movement over the lifetime of the page. Common causes include:[^cls]

- images without dimensions or reserved aspect ratios
- advertisements, embeds, and iframes inserted without reserved space
- dynamically injected content that pushes existing content
- web-font changes that alter text dimensions
- late-loading components that change layout outside a user-initiated transition

Reserve the space a component will occupy before its content arrives. Stable image dimensions, predictable ad slots, carefully loaded fonts, and deliberate dynamic-content placement remove many recurring CLS problems.

Post-load CLS often occurs during scrolling or application interaction. Reproduce the user flow and use field attribution when an initial Lighthouse load cannot trigger the shift.[^cls]

## Optimize Delivery Beyond Core Web Vitals

Core Web Vitals cover three user-experience outcomes. The systems producing those outcomes are broader.

### Server and network delivery

Server response time affects the start of nearly every page-load milestone. Review application processing, database work, cacheability, CDN placement, compression, connection setup, redirects, and the number of origins needed to construct the page.

TTFB is a useful diagnostic metric because it exposes the time spent before the response can begin. It is upstream of LCP and other visual milestones and currently sits outside the Core Web Vitals set.[^ttfb]

### Resource loading

Prioritize resources required for the initial viewport. Compress and right-size images, use efficient formats, remove accidental render blocking, avoid loading unnecessary code early, and keep critical resources discoverable from the initial document.

### Main-thread and rendering work

JavaScript parsing, execution, hydration, third-party code, layout, and painting all compete for browser time. Excess work can delay both LCP rendering and INP responsiveness.

[JavaScript SEO](../javascript-seo/) owns search-visible rendering and crawler behavior. Web Performance owns the speed and responsiveness of that delivery.

## Diagnose Performance from Field Symptom to Root Cause

A useful performance investigation moves from broad real-user evidence toward the specific technical bottleneck.

| Observation | Next diagnostic step |
| --- | --- |
| Mobile LCP is poor across one template | Segment field data, identify common LCP elements, inspect TTFB and resource timing, reproduce with a mobile lab profile. |
| A small group of interactions drives poor INP | Capture interaction attribution, reproduce the slow control, inspect main-thread tasks and rendering work. |
| CLS appears in CrUX while the initial load is stable | Reproduce scrolling and application flows, collect field attribution, inspect late dynamic content and embeds. |
| Lighthouse is good while CrUX is poor | Compare field device/network distribution, geographic latency, cached state, real content variants, and user interactions. |
| Search Console lacks data for a URL | Check PageSpeed Insights/origin data and first-party RUM; low-traffic URLs can fall below CrUX privacy and data thresholds. |
| Performance regressed after a release | Compare RUM by release, template, resource bundle, and experiment cohort. |

The 2025 HTTP Archive performance study shows why this system-level approach matters. Real-world performance varies with device, network, popularity, navigation type, server response time, resource blocking, and page complexity.[^http-archive]

## Prevent Regressions After the Fix

Performance degrades when new scripts, images, experiments, components, and third-party integrations accumulate. Keep the improvement durable with regression controls.

Useful controls include:

- RUM dashboards segmented by important page types and user journeys
- release annotations on performance data
- lab checks in continuous integration for major templates
- resource-size and request-count budgets
- main-thread and long-task budgets for interactive applications
- monitoring for new third-party code
- regular review of mobile field data

Lab budgets provide fast feedback before deployment. Field monitoring confirms whether real users receive the intended improvement after release.

## Evaluate Ranking and Business Impact Separately

Google states that Core Web Vitals are used by its ranking systems. Internal Content Warehouse documentation for Volt also describes Core Web Vitals field data and says its per-document Volt data is used for ranking changes.[^page-experience][^internal]

Those sources establish ranking use without disclosing the weight of the signals. Google's current guidance says perfect scores pursued purely for SEO can be a poor use of time and that relevance remains the primary consideration when a page provides the best information for a query.[^page-experience]

Current practitioner evidence reaches a similar practical conclusion. Patrick Stox describes Core Web Vitals as a small ranking consideration and reports little expectation of measurable ranking improvement from optimization alone. He also notes that historical rollout periods overlap with other Google updates, making ranking impact difficult to isolate.[^stox]

Measure the business outcome independently. Faster experiences can materially affect user behavior even when Search position barely moves. Rakuten 24 reported large conversion and revenue gains in an A/B test where the optimized variant differed through performance work, while Farfetch reported a 1% to 5% conversion uplift after an LCP optimization experiment.[^rakuten][^farfetch]

A 2026 Nuvemshop case study provides a more recent large-platform example: its LCP health improved from 57% to 96% and its Core Web Vitals pass rate from 48% to 72%; the same mobile Google-organic store cohort also showed an 8.9% year-over-year increase in conversion rate. The cohort result is observational, with performance as one of several possible contributors to the change.[^nuvemshop]

Prioritize performance work using the strongest outcome available for the site: severe user friction, conversion, engagement, retention, support cost, crawl/server reliability, or another measurable business effect.

## Verify Performance Changes After Deployment

After a performance change:

1. Re-run the controlled lab test to confirm the targeted bottleneck improved.
2. Verify the production resource waterfall and response behavior.
3. Monitor first-party RUM for the affected page types, devices, and interactions.
4. Watch CrUX and Search Console as their rolling field windows absorb the new visits.
5. Check conversion, engagement, or other product metrics alongside the performance change.
6. Keep regression alerts active after the initial improvement is complete.

Search Console's Core Web Vitals report uses a rolling real-user window, so field status can take time to reflect a deployed change. The report also groups similar URLs, which means one URL's live lab result can differ from its reported group state.[^search-console]

## Evidence and Interpretation

Current Google Search documentation establishes that Core Web Vitals are real-user metrics used by ranking systems and that ranking success depends on much more than their scores. Web Vitals documentation establishes the metric definitions, field thresholds, and measurement model. Current Search Console, PageSpeed Insights, and Chrome guidance establish the diagnostic workflow.[^google-cwv][^page-experience][^vitals][^search-console][^psi]

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse's `IndexingMobileVoltCoreWebVitals` documents LCP, INP, CLS, and historical FID as 75th-percentile field data carried in Volt. `IndexingMobileVoltVoltPerDocData` is documented as data used for ranking changes and says only Core Web Vitals and the secure signal are stored there. These internal descriptions establish a ranking-related representation without disclosing current weights, thresholds, or the magnitude of any ranking effect.[^internal]

Google's historical `US9229989B1` patent describes using resource load times in ranking search results. It documents a performance-aware ranking mechanism considered by Google. Current Core Web Vitals implementation requires separate evidence.[^patent]

Google Research's EYEORG work found that common page-load-time metrics can fail to represent human-perceived load quality. That research supports user-centered measurement and the need to interpret technical timings as approximations of experience.[^research]

Court-released Search evidence and the Search Quality Rater Guidelines were deliberately checked for Web Performance. Google's current Search documentation and internal Volt structures provide the stronger evidence for Core Web Vitals implementation and ranking use.

</details>

[^google-cwv]: [Google: Understanding Core Web Vitals and Google Search results](https://developers.google.com/search/docs/appearance/core-web-vitals).
[^page-experience]: [Google: Understanding page experience in Google Search results](https://developers.google.com/search/docs/appearance/page-experience).
[^vitals]: [web.dev: Web Vitals](https://web.dev/articles/vitals).
[^performance]: [HTTP Archive: 2025 Web Almanac Performance chapter](https://almanac.httparchive.org/en/2025/performance).
[^search-console]: [Google Search Console: Core Web Vitals report](https://support.google.com/webmasters/answer/9205520).
[^psi]: [Google: About PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about).
[^field-lab]: [web.dev: Why lab and field data can be different](https://web.dev/articles/lab-and-field-data-differences).
[^lcp]: [web.dev: Optimize Largest Contentful Paint](https://web.dev/articles/optimize-lcp).
[^inp]: [web.dev: Optimize Interaction to Next Paint](https://web.dev/articles/optimize-inp).
[^cls]: [web.dev: Optimize Cumulative Layout Shift](https://web.dev/articles/optimize-cls).
[^ttfb]: [web.dev: Time to First Byte](https://web.dev/articles/ttfb).
[^http-archive]: [HTTP Archive: 2025 Web Almanac Performance chapter](https://almanac.httparchive.org/en/2025/performance).
[^stox]: [Patrick Stox: Core Web Vitals, how to measure and improve them](https://ahrefs.com/blog/core-web-vitals/).
[^rakuten]: [web.dev: Rakuten 24 Core Web Vitals case study](https://web.dev/case-studies/rakuten).
[^farfetch]: [web.dev: Farfetch Web Vitals case study](https://web.dev/case-studies/farfetch).
[^nuvemshop]: [web.dev: Nuvemshop image prioritization and LCP case study](https://web.dev/case-studies/nuvemshop).
[^internal]: [Content Warehouse: IndexingMobileVoltCoreWebVitals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.IndexingMobileVoltCoreWebVitals.html) and [v0.2.0 API reference for IndexingMobileVoltVoltPerDocData](https://google-api-content-warehouse.hexdocs.pm/0.2.0/api-reference.html).
[^patent]: [Google patent US9229989B1: Using resource load times in ranking search results](https://patents.google.com/patent/US9229989B1/en).
[^research]: [Google Research: EYEORG, a platform for crowdsourcing Web quality-of-experience measurements](https://research.google/pubs/eyeorg-a-platform-for-crowdsourcing-web-quality-of-experience-measurements/).
