# AI SEO

AI SEO is the practice of increasing the visibility and accurate representation of websites, businesses, products, and information in AI-generated answers.

Generative search changes the competitive objective. A website can appear as a cited source, a business can be recommended by name, and information about a product can influence an answer even when its official website receives no link.

Generative engine optimization (GEO), answer engine optimization (AEO), and large language model optimization (LLMO) describe overlapping approaches to this work. The underlying objective is to make useful information discoverable, retrievable, and suitable for inclusion in generated answers.

## How AI search works

Language models can answer from knowledge acquired during training. Search-enabled systems can also retrieve external information to answer a question using more recent or specific evidence.

Retrieval-augmented generation (RAG) combines a language model with information retrieved from an external source. Web search, specialized indexes, business data, product feeds, and other tools can all supply information.

The following model describes common operations across generative search systems. Their execution order, providers, and implementation details vary.

```mermaid
flowchart TD
    Q[User question and context] --> R[Query interpretation and expansion]
    R --> S[Search and source retrieval]
    S --> G[Answer generation and grounding]
    K[Model knowledge] --> R
    K --> G
    G --> C[Corroboration and citation selection]
    C --> A[Generated answer and supporting links]
    Q --> G
```

| Operation | Role |
| --- | --- |
| Query interpretation | Identify the question, constraints, entities, and information needed. |
| Query expansion | Form searches covering related questions or individual parts of the task. |
| Retrieval | Obtain candidate documents, passages, or structured information. |
| Grounding | Use external evidence to inform and support the answer. |
| Generation | Combine information into a response to the user's question. |
| Attribution and presentation | Identify supporting sources and decide which links or other references to display. |

Google describes AI Search as integrating Gemini with its web retrieval and ranking systems. ChatGPT Search can reformulate a request into several targeted searches and issue additional searches after examining initial results.[^google-attribution][^chatgpt-search]

These mechanisms create multiple opportunities for visibility. A page can enter the retrieved source set, contribute information to an answer, and appear as a supporting link. Each outcome requires a separate evaluation.

### Query fan-out

A single question can lead to several searches. For example, a customer might ask which acoustic panels are best for a restaurant with high ceilings and a limited budget.

The system could investigate restaurant acoustics, ceiling height and reverberation, suitable panel materials, installation costs, and relevant suppliers. Each search can return a different set of sources.

This example illustrates possible query decomposition. The actual searches depend on the provider, model, prompt, and available context.

Build resources for the distinct information needs involved in a customer decision. Use [Keyword Research](../keyword-research/) to investigate demand and [Information Architecture](../seo-fundamentals/information-architecture/) to organize useful resources around the related tasks.

## Search rankings and AI citations

Traditional search visibility helps AI systems discover relevant information. The rankings for the original question capture only part of the retrieval process because the system can search for related topics and use additional sources.

In a March 2026 analysis of 863,000 Google search results and approximately four million AI Overview URLs, Ahrefs found the following distribution for cited URLs relative to traditional organic rankings for the original query:[^aio-overlap]

| Organic position | Share of cited URLs |
| --- | ---: |
| Top 10 | 37.1% |
| 11 through 100 | 26.2% |
| Outside the top 100 | 36.7% |

The study compares citations with rankings for the initial search. It leaves rankings for any expanded searches and the specific selection mechanisms unknown.

A separate October 2026 preprint examined 158,099 AI answers containing 468,037 citations across two commercial markets. In its ChatGPT API replay analysis, retrieval accounted for substantially more within-site variation in citation outcomes than measured page characteristics (32% compared with 2.8%). Semantic alignment between the search and the page was associated with retrieval and citation.[^citation-research]

Prioritize being discoverable for the searches an AI system might actually perform. Build relevant pages and strengthen their ability to compete in the underlying search systems. A higher ranking for one keyword alone gives an incomplete picture of citation opportunities.

See [Google Retrieval](../how-google-search-works/retrieval/), [SEO Relevance](../seo-fundamentals/relevance/), and [SEO Strategy](../seo-strategy/) for the foundations of competitive search visibility.

## AI search surfaces

Different AI experiences have their own search integrations, data access, answer-generation systems, and display formats.

| Surface | Documented characteristics |
| --- | --- |
| Google AI Overviews | Generated summaries integrated into Google Search results and supported by sources from the Google Search index.[^google-attribution] |
| Google AI Mode | Conversational Search experience that can expand a question into related searches.[^google-ai-mode] |
| ChatGPT Search | Web-enabled responses with rewritten searches, search-partner results, additional searches, and source links.[^chatgpt-search] |
| Microsoft Copilot and Bing | AI answers integrated with Microsoft's search experiences. Bing Webmaster Tools reports citations across supported surfaces.[^bing-reporting] |
| Perplexity | Search-based answers with citations. Perplexity also provides a ranked retrieval API backed by its own search infrastructure.[^perplexity-search] |
| Claude | Search and user-directed web retrieval, with separate crawler controls for each purpose.[^anthropic-bots] |

### AI Overviews and AI Mode

Google integrates generative answers with its core Search systems. For an AI Overview, ranked web results provide an initial source of information. Related searches can retrieve additional material. Google uses retrieved evidence to generate and corroborate the response and selects displayed links using relevance, quality, source diversity, and presentation considerations.[^google-attribution]

Feature selection is a separate problem. Court evidence connects Glue-derived interaction signals and Tangram to the decision to display an AI Overview. The evidence establishes a role in triggering the feature. Its role in choosing individual citations remains undisclosed. See [Google Glue](../how-google-search-works/whole-page-ranking/glue/).

AI Overviews and AI Mode share Search infrastructure but can produce different source sets for the same question. A December 2025 study of 540,000 paired responses reported only 13.7% cited-URL overlap. Single observations cannot establish the full pool of potential sources for either surface.[^surface-overlap] Measure each surface separately.

## Establish technical eligibility

Make important resources accessible to the search systems that matter to your audience. Different crawler identities serve different purposes, including indexing, training data collection, and fetching pages at the user's request.

| Provider | Search crawler or control | Model development | User-directed retrieval |
| --- | --- | --- | --- |
| OpenAI | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` |
| Anthropic | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | Separate training crawler unspecified here | `Perplexity-User` |
| Google Search | Googlebot and Search generative AI control | Google-Extended controls applicable uses of web content | Depends on the Google product |

The provider specifications explain these identities and control boundaries.[^openai-bots][^anthropic-bots][^perplexity-bots][^google-control] Training preferences and search participation can be configured independently in several systems. User-directed fetches can follow different rules from automated crawling.

For Google AI Overviews and AI Mode, supporting links require an indexed, snippet-eligible page and participation in Search generative AI features. Since August 31, 2026, the Search Console generative AI control has been available globally. It can exclude content from AI Search grounding and supporting links while preserving ordinary Search eligibility.[^google-attribution][^google-control]

Check the actual response received by the relevant crawler or fetcher:

- Verify robots.txt, indexing directives, HTTP responses, and access through CDNs or security layers.
- Ensure the essential information is available in retrievable page content.
- Maintain consistent canonical URLs and meaningful internal links.
- Inspect verified crawler requests and available indexing tools when diagnosing missing visibility.

A successful fetch establishes access. Indexing, retrieval for relevant queries, and selection as a source require further evidence.

Use [Technical SEO](../technical-seo/) for the underlying crawling, indexing, rendering, and canonicalization workflows.

## Optimize content for AI retrieval and citation

The strongest content strategy is to publish relevant, distinctive, verifiable information that can help answer real questions.

Identify the subjects and decisions your audience brings to AI search. Examine the answers, the supporting sources, and the information those sources contribute. Determine where your website can provide stronger or more complete evidence.

Useful resources include original research, accurate specifications, firsthand demonstrations, comparisons with clear criteria, expert explanations, case studies with measurable results, and tools that solve specific tasks.

For example, an acoustic panel supplier could publish tested absorption values, installation instructions, documented restaurant projects, a coverage calculator, and a comparison of materials for different room conditions. Those resources can support multiple searches involved in selecting and purchasing acoustic treatment.

Clear headings, descriptive terminology, well-labeled tables, and contextual explanations help readers understand the information and make relevant passages easier to identify. Organize each resource according to its purpose. Use [SEO Content](../seo-content/) and [On-Page SEO](../on-page-seo/) to develop these resources.

### What GEO experiments establish

The original 2024 GEO study built a benchmark of approximately 10,000 queries with five retrieved source documents per query. Adding citations, quotations, or statistics improved some answer-visibility measures by approximately 30 to 40 percent. Its separate Perplexity experiment evaluated 200 test samples using uploaded documents as the exclusive source set.[^geo-benchmark]

These findings establish that content changes can affect how a generative system uses information when the candidate sources are available. The benchmark's visibility metrics measure attribution within generated text. Improvements in live indexing, open-web retrieval, referral traffic, or commercial outcomes require separate evidence.

Use accurate statistics and references where they substantiate a claim. Avoid artificial quotations, invented data, and templated additions that serve no informational purpose.

## Build brand visibility and recommendations

A citation to your website, a mention of your business, and a recommendation of your product are three different outcomes.

AI systems can learn about an organization through its website, independent publications, reviews, business listings, and other accessible sources. They may also draw on knowledge learned during training. The October 2026 citation study found that model knowledge influenced the brands included in searches and recommendations, including instances without a supporting page naming the brand.[^citation-research]

Maintain accurate descriptions of the business, its offerings, its geographic coverage, and its distinctive capabilities. Establish a consistent identity across relevant public sources.

Develop independent evidence of credibility:

- Earn editorial coverage and relevant industry references.
- Publish work that gives other sources a reason to discuss the business.
- Build authentic reviews and maintain accurate profiles where customers evaluate alternatives.
- Make product information and business facts easy to verify.

A July 2026 Ahrefs experiment with self-promotional content found that 43% of answers citing its promotional conference pages omitted the conference itself.[^promotional-experiment] Publishing a page that recommends your own brand can attract citations while still failing to generate the intended recommendation.

Build visibility across the sources AI systems can use to evaluate the business. See [Digital PR](../link-building/digital-pr/), [Link Building](../link-building/), and [Local SEO](../local-seo/) for related acquisition, reputation, and business-data workflows.

## Measure AI visibility

Track the outcome that matters to your website or business. A cited educational resource can generate valuable exposure, while a service business may care more about being recommended accurately to prospective customers.

| Metric | What it measures |
| --- | --- |
| Citation rate | Share of sampled answers citing a page or domain. |
| Brand mention rate | Share of sampled answers naming the brand. |
| Recommendation rate | Share of sampled answers recommending the business or product. |
| Accuracy | Whether stated facts and attributed claims are correct. |
| Referral traffic | Visits attributed to the relevant AI surface where observable. |
| Conversions | Qualified leads, purchases, or other business outcomes. |

Create a representative set of prompts covering discovery, comparison, purchase decisions, and factual questions. Repeat observations across sessions and dates. Record the provider, model when available, geography, prompt, search availability, and other relevant context. Keep the prompt set and measurement rules stable enough to compare results.

Prompt-based visibility measures describe the sampled answers. They cannot directly estimate total audience exposure without representative demand and usage data.

Use provider reporting where available. Bing Webmaster Tools introduced its AI Performance report in February 2026 with citations, cited pages, and sampled grounding queries.[^bing-reporting] Google's December 1, 2026 Search Console update added clicks and CTR to generative AI performance reports and announced a gradual rollout of grouped-query impressions and impression-share ranges.[^google-reporting]

Inspect the actual answers as well. A March 2025 Tow Center study tested 1,600 news-source identification queries across eight AI search tools and found incorrect responses in more than 60% of the tested cases.[^citation-errors] That particular task illustrates why a citation count alone cannot establish accurate representation.

Connect visibility measurements with [SEO Analytics & Measurement](../seo-analytics/) and actual business outcomes.

## Myths

### AI search requires an llms.txt file

The `llms.txt` proposal provides a curated, text-based overview of website resources. It can serve useful documentation and agent-navigation workflows.

A June 2026 Ahrefs analysis of 137,000 domains found that 97% of published `llms.txt` files received zero requests during May.[^llms-study] No universal AI search eligibility requirement or demonstrated ranking advantage follows from publishing the file.

Prioritize accessible content, relevant indexing, and evidence that your target search systems actually retrieve the website.

### Schema markup increases AI citations

Structured data communicates machine-readable information and supports specific search features. Its general impact on AI citation selection remains unestablished.

In May 2026, Ahrefs compared 1,885 pages that added JSON-LD with 4,000 matched controls. Changes in ChatGPT and AI Mode citations were statistically inconclusive. AI Overview citations declined by an estimated 4.6% relative to controls.[^schema-study] This observational comparison provides little justification for schema-only citation optimization campaigns.

Use [Structured Data](../technical-seo/structured-data/) to express accurate facts and meet supported feature requirements.

## AI SEO topics

| Topic | Focus |
| --- | --- |
| AI Search Retrieval & Indexing | Search indexes, query expansion, candidate selection, crawlers, content extraction, and access controls. |
| Google AI Overviews & AI Mode | Google's feature selection, retrieval, grounding, attribution, publisher controls, and surface-specific behavior. |
| AI Search Optimization | Content relevance, source utilization, citation opportunities, brand recognition, and independent corroboration. |
| AI Visibility Measurement | Repeatable prompt testing, citations, brand mentions, recommendations, accuracy, platform reports, and business outcomes. |

The shared ranking and content foundations belong throughout the broader SEO disciplines. These four topics focus on the additional mechanisms and practical decisions introduced by generated answers.

[^google-attribution]: [Google: Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality), product description and supporting-link requirements, accessed December 3, 2026.
[^chatgpt-search]: [OpenAI: Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt), search rewriting, search partners, follow-up queries, and source links, accessed December 3, 2026.
[^google-ai-mode]: [Google: AI in Search: Going beyond information to intelligence](https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/), May 2025, query fan-out.
[^surface-overlap]: Despina Gavoyannis, [Are AI Mode and AI Overviews Just Different Versions of the Same Answer?](https://ahrefs.com/blog/ai-overviews-vs-ai-mode/), December 15, 2025, single-generation paired citation comparison.
[^aio-overlap]: Louise Linehan, [Update: 38% of AI Overview Citations Pull From The Top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/), March 2, 2026, traditional organic positions for cited URLs. The extraction methodology changed from the earlier study.
[^citation-research]: Mahe Chen and Nick Koudas, [What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO)](https://arxiv.org/abs/2610.15033), October 10, 2026, preprint. Two commercial markets and API replay experiments; generalization requires further replication.
[^bing-reporting]: [Microsoft: Introducing AI Performance in Bing Webmaster Tools Public Preview](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/), February 10, 2026.
[^perplexity-search]: [Perplexity: How Search Works](https://docs.perplexity.ai/docs/search/overview), Search API documentation, accessed December 3, 2026.
[^openai-bots]: [OpenAI: Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), crawler purposes and controls, accessed December 3, 2026.
[^anthropic-bots]: [Anthropic: Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), crawler purposes and controls, accessed December 3, 2026.
[^perplexity-bots]: [Perplexity: Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers), crawler purposes and controls, accessed December 3, 2026.
[^google-control]: [Google: Search generative AI control](https://support.google.com/webmasters/answer/16908024), global availability August 31, 2026, and the scope of AI Search exclusion.
[^geo-benchmark]: Pranjal Aggarwal et al., [GEO: Generative Engine Optimization](https://arxiv.org/html/2311.09735), KDD 2024, sections 3, 4, and 6. Experiments use controlled source sets and answer-level visibility metrics.
[^promotional-experiment]: Mateusz Makosiewicz, [Self-Promotional Content Works Until It Backfires (AI SEO Experiment)](https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/), July 6, 2026. Campaign-specific observational results.
[^google-reporting]: Moshe Samet and Hillel Maoz, [Deeper insights into your Search generative AI and property group performance in Search Console](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), December 1, 2026.
[^citation-errors]: Klaudia Jaźwińska and Aisvarya Chandrasekar, [AI Search Has a Citation Problem](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php), March 6, 2025, news-source identification experiment.
[^llms-study]: Louise Linehan, [We Analyzed 137K Sites: 97% of llms.txt Files Never Get Read](https://ahrefs.com/blog/llmstxt-study/), June 15, 2026, observed traffic to published files in May 2026.
[^schema-study]: Louise Linehan, [We Tracked 1,885 Pages Adding Schema. AI Citations Barely Moved.](https://ahrefs.com/blog/schema-ai-citations/), May 11, 2026, matched observational intervention.
