# AI SEO

**Google's AI answers still depend on Search retrieval and quality systems.** A court-released AI Overviews explainer describes Gemini working with core Search ranking, indexed web results, and the Knowledge Graph.[^aov] Improving eligibility, relevance, and source quality therefore remains a practical starting point for Google AI visibility.

The search task has expanded. AI Mode can split one question into several searches through query fan-out.[^fanout] A page may become useful because it answers one supporting question, even when its wording does not match the visible prompt.

## Solve the Retrieval Problem and the Evidence Problem

Two questions guide the work:

1. **Can the system find a competitive source for the task?** Check access, indexation where applicable, relevant content, entity identity, and ordinary Search competitiveness.
2. **Does that source provide something worth using?** Supply the actual fact, comparison, primary evidence, method, or current offer the answer needs.

For a complex product question, the useful evidence may be split across specifications, compatibility, test results, prices, and availability. Create or improve the resources those decisions require. Generating pages for endless synthetic prompt variations adds little when the underlying information is unchanged.

[AI Search Visibility & Citations](./ai-search-visibility-and-citations/) explains source usefulness and the limits of citation experiments. The disclosed Google architecture does not establish a universal top-ten prerequisite, and other products have their own retrieval paths.

## Allow the Search Product You Want to Reach

**Search access and model-training permission are separate decisions.** OpenAI distinguishes OAI-SearchBot, GPTBot, and user-triggered ChatGPT-User requests. Google separates its Search generative-AI participation control from Google-Extended uses.[^openai-bots][^google-control]

A training crawler visiting the site does not establish Search eligibility or citation success. A robots allowance also cannot overcome a CDN or firewall denial.

[AI Crawlers, Access & Training Controls](./ai-crawlers-access-and-training-controls/) maps the current controls to their purposes and shows what to verify.

## Make the Citable Contribution Explicit

Put the answer beside the evidence that supports it. Include the method, population, date, version, and material qualification where they change the meaning. Keep the source URL and important sections stable.

This helps both people and retrieval-grounded answers use the resource accurately. Product and place facts should also remain correct in their [commerce](../ecommerce-seo/) and [local-business](../local-seo/) systems; a prose article is only one possible information route.

The GEO paper provides bounded experimental support for changes in source representation after sources are supplied to the system.[^geo] It does not establish that adding quotations, statistics, or a particular schema causes live production retrieval. Treat formatting tactics as hypotheses after diagnosing a real source deficiency.

## Measure the Stage You Are Trying to Improve

| Question | Useful observation |
| --- | --- |
| Is the relevant crawler blocked? | Verified requests, responses, and effective access controls |
| Are pages appearing in Google's covered AI features? | Dedicated Search Console AI impressions |
| Is the source cited for the target task? | Repeated sampled answers with verified source links |
| Is the brand mentioned? | Mentions measured separately from source citations |
| Do users visit and take useful action? | Referrals, landing behavior, and validated outcomes |

**Checked October 2, 2026:** Google's dedicated AI report exposes AI Overviews and AI Mode impressions, but no query/prompt dimension, dedicated AI clicks, or CTR.[^ai-report] OpenAI documents `utm_source=chatgpt.com` on ChatGPT Search referrals.[^publishers]

[AI Search Measurement](./ai-search-measurement/) explains those observations. A source can be cited without receiving a click, and a brand can be mentioned without its website being cited. Keeping those outcomes distinct makes the next optimization decision clearer.

[^aov]: Google, [How AI Overviews in Search Work](https://www.justice.gov/atr/media/1399396/dl?inline=), court-released exhibit PXR0038, 2024, p. 2. Direct architecture explanation at that date; current selection weights are not disclosed.
[^fanout]: Elizabeth Reid, [AI Mode and new Search capabilities](https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/), May 20, 2025. Search leadership explanation of query fan-out.
[^openai-bots]: OpenAI, [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), checked October 2, 2026. Independent product-purpose controls.
[^google-control]: Google Search Console, [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), checked October 2, 2026. Separate inclusion and training decisions.
[^geo]: Aggarwal et al., [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735), KDD 2024, especially §3.1 and Appendix C.1. Source-availability and experimental-system limits matter for interpretation.
[^ai-report]: Google Search Console, [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en), checked October 2, 2026. Dedicated Search AI impressions report; no query dimension, dedicated AI clicks, or CTR in the current contract.
[^publishers]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. ChatGPT referral tagging after a click.
