# AI Search Measurement

AI search measurement records where sources and brands appear, what people click, and which useful outcomes follow. Different instruments observe different stages of that journey.

**Keep the measured population and event attached to every number.** A crawler count, platform impression, sampled citation rate, and referral-session count cannot substitute for one another.

## Define the Measurement Layers

| Layer | Evidence | What it leaves unresolved |
| --- | --- | --- |
| Eligibility | Effective publisher controls and technical state | Whether a source is retrieved or cited |
| Fetch activity | Verified crawler requests and responses | Which prompt, answer, or user outcome followed |
| Platform visibility | First-party AI feature reporting | Events or dimensions outside that report's contract |
| Sampled answers | Repeated prompts and captured outputs | The full population of real user prompts |
| Referrals | Tagged or referrer-attributed human visits | Non-clicked citations and unlinked mentions |
| Business outcomes | Validated leads, purchases, or other useful events | Incremental causality without an appropriate design |

Use [SEO Analytics & Measurement](../../seo-analytics/) to define event, scope, time, aggregation, source, and exclusions. Record the specific engine and experience instead of pooling everything into an undefined AI total.

## Use Google's First-Party AI Report Within Its Contract

**Currentness check: October 2, 2026.** Search Console's dedicated Generative AI performance report covers AI Overviews and AI Mode impressions, with page, country, date, and device dimensions. It separates text-based and multimodal Web search types and excludes Search Labs experiments.[^google]

The documented dedicated metric is impressions. The report does not currently expose a query/prompt dimension, AI-specific clicks, or CTR. Its data overlaps the broader Web performance report; adding the two produces double counting.

Preserve property-versus-page aggregation, canonical URL credit, date zone, preliminary-data state, and row limits. A property impression can cover multiple links from that site, so page totals need not equal the property total.[^google]

Use the report to answer which resources gained covered AI exposure and in which countries or devices. It cannot reconstruct the hidden fan-out queries or complete prompt population.

## Track ChatGPT Referrals After the Click

OpenAI states that ChatGPT Search referral URLs include `utm_source=chatgpt.com`.[^openai] Verify how the site's redirects, analytics, consent behavior, and channel rules preserve or classify those visits.

Measure landing resources, useful journeys, and validated outcomes. Keep raw referral evidence available where practical so changes in channel rules can be explained.

Referral data starts after a click. Zero recorded visits does not prove zero citations, and a cited page does not imply that anyone visited it. The reviewed publisher documentation does not supply a complete ChatGPT impression denominator.

For other products, validate their actual referral behavior instead of assuming the same tagging contract.

## Design a Reproducible Prompt Panel

Sampled answer monitoring is useful when its scope is explicit. Choose prompts from real audience tasks and group them by intent, market, topic, and relevant entity.

Preserve the observation conditions:

- Product and surface, with model/version where observable.
- Web-search state, account or access mode, and relevant personalization conditions.
- Language, country or locale, and time.
- Exact prompt, run number, and answer capture.
- Cited URLs, link placement, brand mentions, and attribution checks.
- Failed runs and the rule for including them in the denominator.

Repeat comparable prompts to observe variation. If the panel changes, distinguish changed prompt composition from changed product behavior.

Treat a vendor score as a function of its selected prompts, engines, markets, and scoring formula. It is not a census of the AI search market.

## Count Citation and Mention Outcomes Explicitly

Define whether a citation count refers to domains, distinct URLs, links, or answers containing at least one qualifying citation. Deduplicate according to the question.

Keep brand mentions, linked citations, correctly supported citations, and human referrals as separate fields. The Semrush/Indig 2026 study illustrates why mention and citation rates can diverge in the same sample.[^mentions]

For a hypothetical panel of 50 completed comparable runs, 10 answers containing a qualifying source link gives a **20% sampled answer citation rate**. It does not establish a 20% share of all real user answers. Report failed attempts and repeated runs so the denominator remains interpretable.

[AI Search Visibility & Citations](../ai-search-visibility-and-citations/) supplies the source-support review. Preserve wrong-source, broken-link, and unsupported-citation findings instead of counting every displayed URL as an equivalent success.

## Keep Crawler Activity in Its Own Report

Use verified requests to diagnose access, response failures, and resource coverage. Label the product purpose through [AI Crawlers, Access & Training Controls](../ai-crawlers-access-and-training-controls/).

A training crawler fetching more pages is evidence about that crawler's activity. It does not establish more Search impressions, citations, or qualified demand.

Combine stages only through an explicit analytical question. For example, investigate whether a recent access failure coincides with reduced observed visibility, while preserving the unresolved causal link.

## Evaluate Changes Without Inventing Causality

Use [SEO Experiments & Causal Evaluation](../../seo-analytics/seo-experiments-and-causal-evaluation/) when judging an intervention. Record platform changes, prompt-panel changes, source changes, and ordinary demand shifts as competing explanations.

Separate the questions “Did observed citations increase?”, “Did referrals improve?”, and “Did this intervention cause incremental business value?” Each needs its own evidence.

Small referral samples can produce unstable conversion rates. Report counts and the observation period alongside ratios. A high conversion rate in one site's short sample does not establish a universal AI-traffic multiplier.

## Report the Decision, Coverage, and Unknowns

A useful report states the product, measured stage, population, period, result, limitation, and action. Include first-party visibility where available, sampled output quality where needed, and verified business outcomes.

Recheck reporting contracts before each consequential analysis. Product features, metrics, and dimensions change; preserve dated definitions so later reports remain interpretable.

[^google]: Google Search Console, [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en), checked October 2, 2026. Covered Search AI features, impressions, dimensions, aggregation, and reporting limits; availability note states worldwide rollout by August 31, 2026.
[^openai]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. ChatGPT Search referral tagging.
[^mentions]: Semrush and Kevin Indig, [The Ghost Citations Study](https://www.semrush.com/blog/the-ghost-citations-study/), June 9, 2026. Vendor study separating source-link citations and brand mentions in a specified prompt/market/product sample.
