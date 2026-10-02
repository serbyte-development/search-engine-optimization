# Local Search Visibility & Geography

Local visibility describes how a business appears for a particular search in a particular context. The context includes the query, observation location, device, time, and Search or Maps surface.

**A local rank is meaningful only with its observation context.** A measurement near the business answers a different question from one across town. A brand query answers a different question from a service query.

Court-released testimony from Google's Pandu Nayak illustrates the principle: the same bank query can carry stronger nearby-branch intent on mobile and stronger online-banking intent on desktop.[^nayak] The testimony establishes context-sensitive intent; the local-pack ranking formula remains undisclosed.

## Define the Market You Need to Observe

Start with the business's real service footprint and customer tasks. Select queries that reflect those tasks, then choose observation points that represent meaningful parts of the market.

Record the design:

- Query and intended task, separating brand navigation from discovery.
- Business/location identifier and relevant offering.
- Geographic points or market areas and why they were chosen.
- Device, language, result surface, and observation method.
- Date, time, result depth, and treatment of missing results.

A rank grid can expose spatial variation. Its value depends on the sampling design. Choose points that represent the real market and keep them stable enough for comparison. Expanding into places the business cannot serve or shrinking around favorable points changes the question the grid answers.

Keep the design stable for comparisons. When it changes, annotate the change and avoid joining the series as though nothing happened.

## Separate Profile and Website Visibility

Use the measurement system that answers the question:

| Evidence | What it can tell you |
| --- | --- |
| Consistent local result observations | Where and for which sampled searches the business appeared |
| Business Profile performance | Profile impressions and supported actions, according to platform definitions |
| Search Console | Search performance of the website's reported pages and queries |
| Website analytics | Observable behavior after a visit reaches the site |
| Booking, lead, or sales records | Downstream outcomes that the business can verify |

These datasets answer different questions and use different counting rules. A profile action may never create a website session. A site visit can reach a general service page or the location page.

The Business Profile Performance API distinguishes Search/Maps and desktop/mobile impressions. Its definitions deduplicate multiple impressions by a unique user within a day for each listed impression metric. A call click records use of the profile's call button; a confirmed conversation requires downstream evidence. Monthly keyword reporting can return a threshold when the exact value is suppressed.[^performance]

Preserve those definitions in reporting. Keep unlike metrics separate, and retain a below-threshold observation as thresholded.

## Read the Geographic Pattern Before Choosing a Fix

Begin with a dated observation, then test explanations:

| Pattern | Investigation |
| --- | --- |
| One query loses visibility across the sampled area | Confirm intent, category/offering fit, competing results, and relevant page/profile changes |
| Many queries fall for one location | Check profile status, identity, recent edits, location facts, and measurement integrity |
| Visibility is strong nearby and weaker farther away | Inspect the geographic pattern and competition; do not assume a broken website |
| Website clicks fall while profile impressions stay stable | Check customer routes, query mix, result presentation, and action definitions |
| All locations change at once | Check collection changes, reporting availability, common website changes, seasonality, and broader search changes |
| One observation looks abnormal | Recheck before treating a single result as a trend |

The table is a diagnostic starting point. It does not assign a known cause from a pattern alone.

## Treat Service Area as Operating Data

A service area communicates where the business works. Local visibility still varies with the search and observation context.

Sterling Sky's published observations found that adding distant service areas did not move the tracked businesses' visibility into those areas. The article includes older observations despite a September 2026 update date.[^service-area] Treat it as bounded practitioner evidence against using the service-area field as a guaranteed visibility radius.

Do not invent locations or alter business facts to improve a grid. Improve the real offering, accurate representation, useful web resources, and relevant local relationships. Measure whether those changes help the customer and the business.

## Understand the Evidence Behind Local Prominence

A historical Google patent describes combining distance with forms of location prominence, including authoritative documents, references, and reviews.[^prominence] This documents a design that relates geography to evidence about a business. It does not establish a current ranking radius, production formula, or factor weights.

Use the distinction when reading factor surveys and field tests. A practitioner may identify a useful diagnostic hypothesis without having access to the complete production system. Seek replication, record confounding changes, and preserve the sample limits.

## Compare Changes With a Stable Baseline

Before a meaningful intervention, preserve the query set, locations, observation settings, profile state, website state, and business outcome baseline. Record the exact implementation date and what changed.

Reobserve the same design after enough time for the relevant system and customer behavior to respond. The interval depends on the change, so record the chosen window and why it fits the intervention.

For a hypothetical clinic, correcting a broken booking link should first improve the ability to book. That correction does not need a ranking increase to be useful. Conversely, better map visibility without completed appointments may indicate an offering, availability, or measurement problem.

Report what changed, which observations support it, and which causes remain uncertain. [SEO Analytics & Measurement](../../seo-analytics/) covers stronger comparison and experimental designs. [SEO Strategy](../../seo-strategy/) uses that evidence to decide whether to expand, revise, or stop the work.

[^nayak]: US DOJ, [UPXD104](https://www.justice.gov/d9/2023-10/417254.pdf), PDF p. 51, citing Pandu Nayak's April 7, 2022 deposition. Mobile/desktop differences in local intent.
[^performance]: Google Business Profile, [Performance API metric definitions](https://developers.google.com/my-business/reference/performance/rpc/google.mybusiness.performance.v1), checked October 2, 2026. Distinct surfaces, counting semantics, actions, and thresholded keyword observations.
[^service-area]: Colan Nielsen, Sterling Sky, [Does the Service Area in Your Google Business Profile Impact Ranking?](https://www.sterlingsky.ca/does-the-service-area-in-google-my-business-impact-ranking/). Page dated September 22, 2026, with historical field observations and limited causal generalizability.
[^prominence]: Google patent [US8046371B2](https://patents.google.com/patent/US8046371B2/en), 2011 grant, 2005 priority. Historical local-prominence design; current deployment and weights unverified.
