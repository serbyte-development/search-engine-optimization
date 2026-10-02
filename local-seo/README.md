# Local SEO

Local SEO helps people find, evaluate, and use a real business in a relevant place. It connects accurate business information, useful location resources, customer reputation, local references, and geographically meaningful measurement.

**The business location is the operating unit.** Google Business Profile models each location separately, with identifiers and structured business information.[^location] A chain-wide traffic total cannot tell you whether one branch has the wrong hours, another has a broken booking link, and a third is invisible for an important service.

## Three Local SEO Workflows

| Area | Reader job |
| --- | --- |
| [Business Profiles & Local Entities](./business-profiles-and-local-entities/) | Represent real locations accurately, reconcile conflicting information, and govern changes. |
| [Reviews & Reputation](./reviews-and-reputation/) | Collect genuine customer feedback, respond responsibly, and route recurring problems to operations. |
| [Local Search Visibility & Geography](./local-search-visibility-and-geography/) | Measure discovery in context and diagnose differences across queries, places, devices, and surfaces. |

These workflows share a location registry: a durable internal ID, the platform's location ID, the real business identity, an accountable owner, and a record of changes. Keep the registry small enough to maintain and detailed enough to resolve conflicting representations.

## Local Intent Depends on Context

The same words can imply different tasks. In court-released testimony, Google's Pandu Nayak used a bank query to explain that mobile users may be seeking a nearby branch or ATM while desktop users may be seeking online banking.[^nayak]

A local visibility observation therefore needs context. Preserve the query, observation location, device, date, and Search or Maps surface when those dimensions affect the decision. “We rank third” is incomplete without knowing where and for what.

This does not make every nearby search a local opportunity. [Keyword Research](../keyword-research/) should establish the actual need, language, and search behavior. A business that serves an area still needs a relevant offering and a useful destination for the searcher.

## Keep the Real Business and Its Representations Aligned

Start with facts customers depend on: where the business operates, how to reach it, when it is available, what it offers, and whether the location is open.

The same facts may appear on a Business Profile, the website, directories, booking systems, maps, and partner pages. A correct website does not prove that these other representations are correct. Review consequential differences and correct the responsible source.

Avoid treating formatting uniformity as the goal. “Street” and “St.” can describe the same address. An old phone number, a closed branch shown as open, or a pin at the wrong entrance creates a real user problem. Prioritize those errors.

For multiple locations, define who can change each field and which system publishes it. [Business Profiles & Local Entities](./business-profiles-and-local-entities/) covers the registry and reconciliation workflow.

## Give Each Location a Useful Web Destination

Google's location API recommends an individual-location website URL where possible.[^location] The publishing decision still depends on whether there is a distinct resource worth maintaining.

A useful location page helps a person complete a local task. Depending on the business, that may require:

- Services and products actually available at the location.
- Address or service model, contact routes, and current hours.
- Directions, access, parking, or accessibility information that affects a visit.
- Location-specific booking, staff, facilities, or restrictions.
- Credible local evidence and photos that represent the real business.

**A city name is not enough to justify another page.** Separate locations can warrant separate resources. Replacing city names in otherwise interchangeable sales text does not establish a distinct reader need.

[Information Architecture](../seo-fundamentals/information-architecture/) owns resource identity and hierarchy. Local SEO supplies the facts and tasks the resource must serve. [On-Page SEO](../on-page-seo/) and [Technical SEO](../technical-seo/) cover its expression and implementation.

## Maintain Useful Local References

Local references help people discover and verify a business. Prioritize sources with a real purpose: relevant associations, local institutions, partners, industry directories, and editorial coverage.

Google's internal local-web schema represents business details and confidence that a webpage is authoritative for an entity. That is evidence of a page-to-business relationship, not a current public citation score.[^local-web] A historical Google patent also describes local prominence using web references and reviews; it does not disclose today's ranking formula.[^prominence]

For each important reference, check entity accuracy, source relevance, destination, and the ability to maintain changes. There is no defensible universal directory quota in this evidence. [Link Building](../link-building/) covers the broader evaluation and acquisition of external links.

## Treat Reputation as an Operating System

Reviews contain both public evidence and operational feedback. A repeated complaint about missed appointments calls for a service fix, not merely a better reply template.

Build a location-level process for monitoring, responding, escalation, and follow-through. Requests should invite honest accounts of genuine experiences without directing the rating or wording. [Reviews & Reputation](./reviews-and-reputation/) explains the platform rules and workflow.

Do not turn small practitioner tests into universal review-count or keyword formulas. A review program should produce trustworthy feedback and better customer experiences even when its precise ranking contribution cannot be isolated.

## Measure Discovery, Actions, and Outcomes Separately

Business Profile performance data separates Search and Maps impressions and reports actions such as website and call-button clicks.[^performance] Those actions answer different questions from completed bookings, qualified leads, or revenue.

Use a simple chain:

**Correct representation → relevant visibility → useful customer action → business outcome.**

Investigate the first layer that fails. If visibility is stable but calls fall, check the phone route, hours, offering, and measurement before assuming a ranking loss. If one location loses visibility, inspect its profile and geographic pattern before changing every branch.

[Local Search Visibility & Geography](./local-search-visibility-and-geography/) supplies the diagnostic process. [SEO Analytics & Measurement](../seo-analytics/) covers measurement design and causal limits.

## Run Local SEO as a Maintained Process

1. Identify the real locations and responsible owners.
2. Validate the profile and website information customers rely on.
3. Repair important conflicting references and broken customer routes.
4. Operate the review and issue-resolution workflow.
5. Measure relevant queries and geographic areas consistently.
6. Govern openings, moves, closures, and other consequential changes.
7. Recheck the affected representations and outcomes after each change.

The goal is a business people can reliably find and use. Complete fields, citation counts, and rank-grid colors are useful only insofar as they help achieve that goal.

[^location]: Google Business Profile, [Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations). Product data model and location-level website guidance; not a ranking formula.
[^nayak]: US DOJ, [UPXD104](https://www.justice.gov/d9/2023-10/417254.pdf), PDF p. 51, citing Pandu Nayak's April 7, 2022 deposition. Example of device-dependent local intent.
[^local-web]: Google Content Warehouse, [LocalWWWInfoCluster](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.LocalWWWInfoCluster.html). Internal representation of business information and authority-page confidence; some fields are explicitly deprecated.
[^prominence]: Google patent [US8046371B2, Scoring local search results based on location prominence](https://patents.google.com/patent/US8046371B2/en), 2011 grant with 2005 priority. Historical design evidence; current production use and weights are not established.
[^performance]: Google Business Profile, [Performance API](https://developers.google.com/my-business/reference/performance/rpc/google.mybusiness.performance.v1), checked October 2, 2026. Metric definitions and reporting behavior.
