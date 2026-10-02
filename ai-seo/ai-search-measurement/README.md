# AI Search Measurement

**AI impressions, citations, brand mentions, and referrals answer different optimization questions.** A cited source may receive no visit, and a mentioned brand may have no source link. Combining those events into one visibility score hides where performance changed.

Use the observation closest to the decision:

| Decision | Evidence |
| --- | --- |
| Fix access | Verified crawler responses and effective product controls |
| Find pages gaining Google AI exposure | First-party AI impressions |
| Improve source use for a task | Repeated sampled answers with verified citations |
| Assess brand presence | Mentions separated from source links |
| Evaluate commercial return | Referral journeys and validated outcomes |

## Use Google's AI Report for Exposure

**Checked October 2, 2026:** Search Console's Generative AI performance report covers AI Overviews and AI Mode impressions. It provides page, country, date, and device dimensions, separates text-based and multimodal Web search types, and excludes Search Labs experiments.[^google]

It currently exposes **no query/prompt dimension, dedicated AI clicks, or CTR**. Its data is also included in the broader Web performance report, so adding the two totals double counts overlapping observations.

Use it to identify which resources gained covered AI exposure and where. It cannot reveal the complete prompt or fan-out query set.

Keep property and page aggregation distinct. Multiple links from one site can contribute differently to page rows and a property total; canonical attribution, row limits, and preliminary-data state also affect interpretation.[^google]

## Do Not Invent an AI Click-Through Rate

The numerator and denominator must describe the same event population. General Web Search clicks include traffic beyond the dedicated AI impression population. Analytics sessions start after arrivals and use different counting rules.

Dividing either by dedicated AI impressions does not create AI CTR.

If AI impressions rise while referrals stay flat, the observations may be correct: exposure and clicking are different stages. Investigate the source role and landing experience without assuming that the report is broken.

## Track ChatGPT Visits After the Click

OpenAI documents `utm_source=chatgpt.com` on ChatGPT Search referral URLs.[^openai] Check whether redirects preserve it and how analytics, consent behavior, and channel rules classify the arrival.

Measure landing resources, useful actions, and validated outcomes. Keep the count and period beside conversion rates, especially when traffic is small.

No recorded visits does not establish no citations. The reviewed publisher contract provides no complete ChatGPT impression denominator.

## Build a Prompt Panel Around Real Tasks

Choose prompts from audience needs, grouped by intent, topic, market, and relevant entity. Keep the panel stable enough to compare observations.

Capture the exact prompt, product/surface, date, language/market, observable search mode, repeated run, answer, cited URLs, and brand mentions. Preserve failures and explain their treatment in the denominator.

For example, 10 answers with a qualifying source link among 50 completed comparable runs produce a **20% sampled answer citation rate**. That is a result for the panel, not a 20% share of all real user answers.

A vendor score is also a sampled construct. Its value depends on prompts, engines, markets, repetition, and scoring rules. A score can rise because the panel became easier.

## Check Citation Quality

Count at least three distinct outcomes when they matter:

- The answer contains a source link.
- The linked source actually supports the claim.
- The answer names the brand.

The Semrush/Indig study illustrates that citation and mention rates can diverge within the same sample.[^mentions] [AI Search Visibility & Citations](../ai-search-visibility-and-citations/) explains how to inspect support, original-source identity, and broken or misleading attribution.

A wrong-source citation should not count as successful evidence use merely because it points to a tracked domain.

## Evaluate an Intervention at the Stage It Targets

An access fix should first change successful fetching or participation state. A source rewrite should improve the information supplied and can be tested for sampled citation behavior. A landing-page change should be judged through the arriving audience and its outcomes.

Record platform updates, source changes, competitor material, demand shifts, and panel changes as competing explanations. A citation appearing after an edit establishes timing, not causality.

Use [SEO Experiments & Causal Evaluation](../../seo-analytics/seo-experiments-and-causal-evaluation/) when a credible comparison is possible. Report the observed stage and population clearly even when the broader causal question remains unresolved.

[^google]: Google Search Console, [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en), checked October 2, 2026. Covered Search AI features, impressions, dimensions, aggregation, and reporting limits; availability note states worldwide rollout by August 31, 2026.
[^openai]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. ChatGPT Search referral tagging.
[^mentions]: Semrush and Kevin Indig, [The Ghost Citations Study](https://www.semrush.com/blog/the-ghost-citations-study/), June 9, 2026. Vendor study separating source-link citations and brand mentions in a specified prompt/market/product sample.
