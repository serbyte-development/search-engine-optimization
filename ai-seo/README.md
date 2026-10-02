# AI SEO

AI SEO studies how external information becomes part of AI-mediated discovery. It covers source access, retrieval, citation, publisher controls, and the outcomes a site can actually measure.

**Measure access, citation, mention, referral, and business outcomes as separate events.** Movement at one stage leaves the later stages unresolved. Name the product, stage, and observed outcome before making an optimization claim.

## Three AI Search Workflows

| Area | Reader job |
| --- | --- |
| [AI Search Visibility & Citations](./ai-search-visibility-and-citations/) | Understand source selection and build useful, verifiable evidence for AI-mediated answers. |
| [AI Crawlers, Access & Training Controls](./ai-crawlers-access-and-training-controls/) | Set product-specific access preferences and distinguish Search participation from model training. |
| [AI Search Measurement](./ai-search-measurement/) | Measure platform impressions, sampled citations, mentions, referrals, and business outcomes separately. |

AI-assisted writing remains under [SEO Content](../seo-content/). The resource's accuracy and usefulness still require editorial judgment regardless of how it was drafted.

## Understand the Discovery Stages

| Stage | Question |
| --- | --- |
| Access | Can the relevant product fetch or use the source? |
| Retrieval | Is the source retrieved for the information need? |
| Source selection | Which retrieved evidence is used? |
| Grounding and generation | How is an answer composed from evidence and product context? |
| Attribution and links | Which sources are named or linked in the interface? |
| Referral and outcome | Does a user visit the source or complete a useful action? |

Model training is a separate data-use path. A model can also answer without live retrieval. Distinguish the specific experience from the broad label “AI.”

This stage model is an analytical framework. Individual products can combine, repeat, or hide parts of the process.

## Use Direct Evidence for Product Behavior

A court-released Google explainer describes AI Overviews using a customized Gemini model together with existing Search ranking and quality systems, the Knowledge Graph, indexed web results, and supporting links.[^aov]

Elizabeth Reid's AI Mode explanation describes query fan-out: a question becomes several subtopics searched in parallel.[^fanout] **One visible prompt can represent several hidden retrieval queries and information needs.**

OpenAI's current Search description also documents web retrieval and source links.[^chatgpt] These systems share broad retrieval-and-generation ideas, but their publisher controls, source selection, and reporting differ.

## Build Sources That Can Be Checked

Make the claim, evidence, method, date, population, and responsible author or organization clear. Keep primary resources stable and preserve important qualifications near the facts they constrain.

This improves source usefulness and inspectability. Retrieval and citation remain separate outcomes to observe.

Use the established owners for the underlying work: [Link Earning & Linkable Assets](../link-building/link-earning-and-linkable-assets/) for original reference material, [Ecommerce SEO](../ecommerce-seo/) for product facts, [Local SEO](../local-seo/) for business and place information, and [Technical SEO](../technical-seo/) for accessible delivery.

## Separate Search Participation From Training

**Set access policy by product purpose.** Google's Search generative AI control is separate from Google-Extended model-use controls. OpenAI separately documents Search crawling, training crawling, and user-triggered fetches.[^google-control][^openai-bots]

Maintain a product-purpose policy and verify its effective state. A broad “allow AI” or “block AI” label hides decisions that affect different experiences.

[AI Crawlers, Access & Training Controls](./ai-crawlers-access-and-training-controls/) records the current contracts and the limits of crawler-log evidence.

## Measure What Each Source Exposes

**Currentness check: October 2, 2026.** Search Console's dedicated Generative AI report exposes AI Overviews and AI Mode **impressions**, with no query dimension, dedicated AI click metric, or CTR.[^ai-report] OpenAI documents `utm_source=chatgpt.com` on clicked ChatGPT Search referrals.[^publishers] These contracts observe different stages.

Use first-party reporting where available and disclose the prompt set when measuring sampled answers. Keep mentions, citations, impressions, visits, and outcomes separate.

[AI Search Measurement](./ai-search-measurement/) provides the reporting workflow. [SEO Analytics & Measurement](../seo-analytics/) supplies the general rules for attribution and causal evaluation.

## Judge Optimization Claims at the Tested Stage

The KDD 2024 GEO paper found that content transformations affected source representation in a constrained generative setup.[^geo] **Its fixed-source experiments and Perplexity file-supplied validation do not establish live retrieval causality in current production systems.**

Ask whether a study changed live retrieval, source availability, answer generation, or only the measured presentation. Preserve its engine, date, source set, and outcome definition before applying the finding elsewhere.

**Keep every optimization claim inside the scope its evidence actually tested.** Word-count targets, citation quotas, schema claims, and vendor visibility scores need evidence for the exact result being promised.

[^aov]: Google, [How AI Overviews in Search Work](https://www.justice.gov/atr/media/1399396/dl?inline=), court-released exhibit PXR0038, 2024, p. 2. Direct architecture explanation at that date; current selection weights are not disclosed.
[^fanout]: Elizabeth Reid, [AI Mode and new Search capabilities](https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/), May 20, 2025. Search leadership explanation of query fan-out.
[^chatgpt]: OpenAI, [Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt), checked October 2, 2026. Current Search product behavior.
[^google-control]: Google Search Console, [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), checked October 2, 2026. Separate inclusion and training decisions.
[^openai-bots]: OpenAI, [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), checked October 2, 2026. Independent product-purpose controls.
[^ai-report]: Google Search Console, [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en), checked October 2, 2026. Dedicated Search AI impressions report; no query dimension, dedicated AI clicks, or CTR in the current contract.
[^publishers]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. ChatGPT referral tagging after a click.
[^geo]: Aggarwal et al., [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735), KDD 2024, especially §3.1 and Appendix C.1. Source-availability and experimental-system limits matter for interpretation.
