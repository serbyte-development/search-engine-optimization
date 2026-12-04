# AI SEO

AI SEO is the practice of increasing the visibility and accurate representation of websites, businesses, products, and information in AI-generated answers.

A website can earn a citation, a business can earn a recommendation, and product information can influence an answer even when the official website receives no link.

Generative engine optimization (GEO), answer engine optimization (AEO), and large language model optimization (LLMO) describe overlapping approaches to making information discoverable and suitable for generated answers.

## How AI search works

Language models can answer from knowledge acquired during training. Search-enabled systems can also retrieve more recent or specific evidence.

Retrieval-augmented generation (RAG) combines a language model with information retrieved from an external source. Web search, specialized indexes, business data, product feeds, and other tools can all supply information.

This diagram shows common information flows in generative search. The execution order, providers, and implementation vary by system.

```mermaid
flowchart TD
    Q[User question and context] --> R[Query interpretation and expansion]
    R --> S[Web and specialized source retrieval]
    S -.-> R
    S --> E[Optional page fetch and extraction]
    E --> G
    S --> G[Answer generation and grounding]
    K[Model knowledge] --> R
    K --> G
    S --> C[Corroboration and citation selection]
    G --> C
    G --> A[Generated answer and supporting links]
    C --> A
    Q --> G
```

| Operation | Role |
| --- | --- |
| Query interpretation | Identify the question, constraints, entities, and information needed. |
| Query expansion | Form searches covering related questions or individual parts of the task. |
| Retrieval | Obtain candidate documents, passages, or structured information. |
| Page retrieval and extraction | Open selected resources and prepare usable text or other content for the model. |
| Grounding | Use external evidence to inform and support the answer. |
| Generation | Combine information into a response to the user's question. |
| Attribution and presentation | Identify supporting sources and decide which links or other references to display. |

Google describes AI Search as integrating Gemini with its web retrieval and ranking systems. ChatGPT Search can reformulate a request into several targeted searches and issue additional searches after examining initial results.[^google-attribution][^chatgpt-search]

Evaluate retrieval, contribution to the answer, and displayed attribution separately. A retrieved page may inform the answer, appear as a supporting link, or both.

### Query fan-out

Suppose a customer asks which acoustic panels are best for a restaurant with high ceilings and a limited budget.

The system could search for restaurant acoustics, ceiling height and reverberation, suitable panel materials, installation costs, and relevant suppliers. Each search can retrieve different sources.

The actual searches depend on the provider, model, prompt, and available context.

Query expansion can occur at multiple layers. The model chooses searches and follow-up requests, and retrieval services may perform additional query rewriting. Visible search queries establish the observed requests; any further backend expansion remains unknown without direct evidence.

Use a [query fan-out tool](https://www.serbyte.net/tools/seo/query-fan-out) to explore the related searches an AI system may generate from a customer’s question.

Build resources for the distinct information needs behind a customer decision. Use [Keyword Research](../keyword-research/) to investigate demand and [Information Architecture](../seo-fundamentals/information-architecture/) to organize resources around related tasks.

### Source-specific retrieval

AI search can combine general web results with specialized sources. Our ChatGPT observations identified distinct result types for Reddit discussions, news, YouTube videos, academic papers, and structured local businesses. OpenAI also has access to Reddit's structured Data API through its 2024 partnership.[^retrieval-observations][^reddit-partnership]

These observations establish source-specific handling. The underlying index architecture and blending methods remain undisclosed. Identify which source types contribute to answers for your market and build a credible presence within those channels.

## Search rankings and AI citations

Traditional search visibility helps AI systems discover relevant information. Expanded searches can retrieve sources beyond the rankings for the original question.

In March 2026, Ahrefs analyzed 863,000 Google search results and approximately four million AI Overview URLs. The cited URLs occupied these organic ranking positions for the original query:[^aio-overlap]

| Organic position | Share of cited URLs |
| --- | ---: |
| Top 10 | 37.1% |
| 11 through 100 | 26.2% |
| Outside the top 100 | 36.7% |

Rankings for expanded searches and the specific citation selection mechanisms remain unknown in this study.

An October 2026 preprint examined 158,099 AI answers containing 468,037 citations across two commercial markets. In its ChatGPT API replay analysis, retrieval accounted for 32% of within-site variation in citation outcomes, compared with 2.8% for measured page characteristics. Semantic alignment between the search and the page was associated with retrieval and citation.[^citation-research]

Build pages that can compete in the underlying search systems for the searches AI systems might perform. Evaluate visibility across related searches to identify citation opportunities.

See [AI Search Retrieval & Indexing](./ai-search-retrieval-and-indexing/) for discovery, indexing, query expansion, and candidate selection. [Google Retrieval](../how-google-search-works/retrieval/), [SEO Relevance](../seo-fundamentals/relevance/), and [SEO Strategy](../seo-strategy/) cover the foundations of competitive search visibility.

## AI search surfaces

AI search surfaces differ in retrieval, data access, answer generation, and presentation.

| Surface | Documented characteristics |
| --- | --- |
| Google AI Overviews | Generated summaries integrated into Google Search results and supported by sources from the Google Search index.[^google-attribution] |
| Google AI Mode | Conversational Search experience that can expand a question into related searches.[^google-ai-mode] |
| ChatGPT Search | Web-enabled responses with rewritten searches, search-partner results, additional searches, and source links.[^chatgpt-search] |
| Microsoft Copilot and Bing | AI answers integrated with Microsoft's search experiences. Bing Webmaster Tools reports citations across supported surfaces.[^bing-reporting] |
| Perplexity | Search-based answers with citations. Perplexity also provides a ranked retrieval API backed by its own search infrastructure.[^perplexity-search] |
| Claude | Search and user-directed web retrieval, with separate crawler controls for each purpose.[^anthropic-bots] |

### AI Overviews and AI Mode

For an AI Overview, ranked web results supply initial information and related searches can retrieve additional material. Google uses retrieved evidence to generate and corroborate the response. It selects displayed links using relevance, quality, source diversity, and presentation considerations.[^google-attribution]

Court evidence connects Glue-derived interaction signals and Tangram to AI Overview triggering. Their role in choosing individual citations remains undisclosed. See [Google Glue](../how-google-search-works/whole-page-ranking/glue/) and [Google AI Overviews & AI Mode](./google-ai-overviews-and-ai-mode/) for feature selection and attribution.

AI Overviews and AI Mode share Search infrastructure and can cite different sources for the same question. A December 2025 study of 540,000 paired responses found 13.7% cited-URL overlap. Single observations leave the full pool of potential sources unknown.[^surface-overlap] Measure each surface separately.

## Establish technical eligibility

Make important resources accessible to the search systems your audience uses. Identify the relevant crawlers and controls:

| Provider | Search crawler or control | Model development | User-directed retrieval |
| --- | --- | --- | --- |
| OpenAI | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` |
| Anthropic | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | Separate training crawler unspecified here | `Perplexity-User` |
| Google Search | Googlebot and Search generative AI control | Google-Extended controls applicable uses of web content | Depends on the Google product |

Several providers offer independent controls for training and search participation. User-directed fetches can follow different rules from automated crawling.[^openai-bots][^anthropic-bots][^perplexity-bots][^google-control]

Supporting links in Google AI Overviews and AI Mode require an indexed, snippet-eligible page that participates in Search generative AI features. The Search Console generative AI control, available globally since August 31, 2026, can exclude content from AI Search grounding and supporting links while preserving ordinary Search eligibility.[^google-attribution][^google-control]

Check the actual response received by the relevant crawler or fetcher:

- Verify robots.txt, indexing directives, HTTP responses, and access through CDNs or security layers.
- Ensure the essential information is available in retrievable page content.
- Maintain consistent canonical URLs and meaningful internal links.
- Inspect verified crawler requests and available indexing tools when diagnosing missing visibility.

A successful fetch confirms access. Verify indexing, retrieval for relevant queries, and source selection independently.

### Content extraction and pruning

AI browsing systems can transform a webpage into a compact, model-readable representation. Our [View as AI](https://www.serbyte.net/tools/seo/view-as-ai) research found that ChatGPT's page-opening output preserved much of the original HTML's readable content while omitting certain navigation, sidebar, menu, and other interface regions. Static origin HTML generally provided a closer reconstruction than the fully rendered DOM on the tested pages.[^view-as-ai]

View as AI achieved 99.94% content-selection F1 across 22 development pages and 98.34% on a separate six-page validation set. These results measure agreement with observed extraction output within those samples.[^view-as-ai]

Deliver important information in the initial HTML, use semantic page structure, and inspect the extracted representation for missing content. Preserve descriptive image alternative text, meaningful links, and table context. Extraction rules vary by provider and can change over time.

### Indexing and freshness

Search results can contain older document versions while a live-enabled page fetch returns more recent information. OpenAI's Responses API exposes live and cache-only retrieval controls.[^openai-api]

In a December 1, 2026 test using Codex web search, live retrieval returned Serbyte's updated homepage title and reported a crawl date of "today." Indexed search retained the old title and a reported crawl age of three weeks, including at a follow-up approximately 12 hours later.[^freshness-test]

Compare the indexed representation and live page when investigating outdated information. A live fetch provides no established shortcut to an index refresh. Monitor observed crawl dates and subsequent search retrieval independently.

Use [AI Search Retrieval & Indexing](./ai-search-retrieval-and-indexing/#configure-crawler-and-content-permissions) to configure provider-specific access and diagnose missing content. [Technical SEO](../technical-seo/) covers the underlying crawling, indexing, rendering, and canonicalization workflows.

## Optimize content for AI retrieval and citation

Identify the questions and decisions your audience brings to AI search. Inspect the answers and the information their sources contribute. Publish relevant, distinctive, verifiable information where your website can provide stronger or more complete evidence.

Useful resources include original research, accurate specifications, firsthand demonstrations, comparisons with clear criteria, expert explanations, case studies with measurable results, and tools that solve specific tasks.

An acoustic panel supplier could publish tested absorption values, installation instructions, documented restaurant projects, a coverage calculator, and a comparison of materials for different room conditions. These resources can support multiple searches involved in selecting and purchasing acoustic treatment.

Use clear headings, descriptive terminology, labeled tables, and contextual explanations to make information understandable and relevant passages easy to identify. See [AI Search Optimization](./ai-search-optimization/) for a practical retrieval and citation strategy, and [SEO Content](../seo-content/) and [On-Page SEO](../on-page-seo/) for developing and structuring resources.

### What GEO experiments establish

The original 2024 GEO study built a benchmark of approximately 10,000 queries with five retrieved source documents per query. Adding citations, quotations, or statistics improved some answer-visibility measures by approximately 30 to 40 percent. Its separate Perplexity experiment evaluated 200 test samples using uploaded documents as the exclusive source set.[^geo-benchmark]

Content changes can affect how a generative system uses and attributes information when candidate sources are available. The benchmark measures attribution within generated text. Effects on live indexing, open-web retrieval, referral traffic, and commercial outcomes require separate evidence.

Use accurate statistics and references where they substantiate a claim. Avoid artificial quotations, invented data, and templated additions that serve no informational purpose.

## Build brand visibility and recommendations

A citation to your website, a mention of your business, and a recommendation of your product are three different outcomes.

AI systems can learn about an organization through its website, independent publications, reviews, business listings, and knowledge acquired during training. The October 2026 preprint found that model knowledge influenced which brands appeared in searches and recommendations, including instances without a supporting page naming the brand.[^citation-research]

Maintain a consistent business identity and accurate descriptions of its offerings, geographic coverage, and distinctive capabilities across public sources.

Develop independent evidence of credibility:

- Earn editorial coverage and relevant industry references.
- Publish work that gives other sources a reason to discuss the business.
- Build authentic reviews and maintain accurate profiles where customers evaluate alternatives.
- Make product information and business facts easy to verify.

Self-promotional content can attract citations without earning the intended recommendation. A July 2026 Ahrefs experiment found that 43% of answers citing its promotional conference pages omitted the conference itself.[^promotional-experiment]

### Local business recommendations

Local recommendations involve both candidate retrieval and selection. In our September 2026 ChatGPT tests, structured business searches returned candidate lists that the assistant evaluated alongside ordinary web evidence. Repeated Boise plumber searches selected businesses from deeper positions in the retrieved list, and some local-search turns included follow-up checks of named businesses.[^retrieval-observations]

Treat structured business visibility and final recommendation visibility as separate objectives. Maintain accurate business data, service categories, locations, and reviews across relevant platforms. Earn independent references and publish evidence that establishes suitability for specific customer needs. The weight of individual selection signals remains unknown.

See [Digital PR](../link-building/digital-pr/), [Link Building](../link-building/), and [Local SEO](../local-seo/) for building independent references, reputation, and accurate business data.

## Measure AI visibility

Choose metrics that match your objective. An educational resource may seek citations. A service business may prioritize accurate recommendations to prospective customers.

| Metric | What it measures |
| --- | --- |
| Citation rate | Share of sampled answers citing a page or domain. |
| Brand mention rate | Share of sampled answers naming the brand. |
| Recommendation rate | Share of sampled answers recommending the business or product. |
| Accuracy | Whether stated facts and attributed claims are correct. |
| Referral traffic | Visits attributed to the relevant AI surface where observable. |
| Conversions | Qualified leads, purchases, or other business outcomes. |

Create a representative prompt set covering discovery, comparison, purchase decisions, and factual questions. Repeat observations across sessions and dates. Record the provider, model when available, geography, prompt, search availability, and other relevant context. Keep the prompt set and measurement rules consistent.

### Identify recurring third-party sources

Track which external pages repeatedly appear across relevant unbranded searches and generated answers. A directory category page, editorial roundup, or community discussion can introduce multiple businesses into the same customer decision.

Record each source URL, the queries that retrieve it, and whether it contains an accurate mention of your business. Prioritize recurring, relevant sources for legitimate listing updates, editorial outreach, and useful, transparently affiliated community participation. Check both the individual business profile and its category or recommendation page.

Our November 29 and December 1, 2026 Kirkland search tests illustrated the distinction: several directories containing Serbyte appeared for web design queries that returned no Serbyte-owned URL. Track this indirect visibility alongside direct website retrieval, then repeat the original prompt set to assess whether improvements reach generated answers.[^third-party-test]

Use [AI Search Optimization](./ai-search-optimization/#target-recurring-third-party-sources) to turn source observations into an optimization plan.

Prompt-based metrics describe sampled answers. Estimating total audience exposure requires representative demand and usage data.

Bing Webmaster Tools introduced its AI Performance report in February 2026 with citations, cited pages, and sampled grounding queries.[^bing-reporting] Google's December 1, 2026 Search Console update added clicks and CTR to generative AI performance reports and announced a gradual rollout of grouped-query impressions and impression-share ranges.[^google-reporting]

Inspect answers for accuracy. A March 2025 Tow Center study tested 1,600 news-source identification queries across eight AI search tools and found incorrect responses in more than 60% of tested cases.[^citation-errors] Citation counts alone leave accuracy unverified.

Connect visibility measurements with [SEO Analytics & Measurement](../seo-analytics/) and actual business outcomes.

## Myths

### AI search requires an llms.txt file

The `llms.txt` proposal provides a curated text overview of website resources for documentation and agent navigation.

A June 2026 Ahrefs analysis of 137,000 domains found that 97% of published `llms.txt` files received zero requests during May.[^llms-study] A universal AI search eligibility requirement or ranking advantage remains unsupported.

Prioritize accessible content, relevant indexing, and evidence that your target search systems actually retrieve the website.

### Schema markup increases AI citations

Structured data communicates machine-readable information and supports specific search features. A general AI citation benefit remains unestablished.

In May 2026, Ahrefs compared 1,885 pages that added JSON-LD with 4,000 matched controls. Changes in ChatGPT and AI Mode citations were statistically inconclusive. AI Overview citations declined by an estimated 4.6% relative to controls.[^schema-study] This observational comparison provides little support for schema-only citation campaigns.

Use [Structured Data](../technical-seo/structured-data/) to express accurate facts and meet supported feature requirements.

### ChatGPT Search requires training-crawler access

OpenAI provides separate controls for search and model training. Publishers can allow `OAI-SearchBot` for search participation while disallowing `GPTBot` for training.[^openai-bots]

Choose crawler permissions according to the intended use of your content. Search eligibility remains subject to retrieval and source-selection decisions.

## AI SEO topics

| Topic | Focus |
| --- | --- |
| **[AI Search Retrieval & Indexing](./ai-search-retrieval-and-indexing/)** | Search indexes, query expansion, candidate selection, crawlers, content extraction, and access controls. |
| **[Google AI Overviews & AI Mode](./google-ai-overviews-and-ai-mode/)** | Google's feature selection, retrieval, grounding, attribution, publisher controls, and surface-specific behavior. |
| **[AI Search Optimization](./ai-search-optimization/)** | Content relevance, source utilization, citation opportunities, brand recognition, and independent corroboration. |
| AI Visibility Measurement | Repeatable prompt testing, citations, brand mentions, recommendations, accuracy, platform reports, and business outcomes. |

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
[^retrieval-observations]: Austin Serb, unpublished ChatGPT retrieval observations, August to November 2026. September 3 and 4 local-search tests included four repeated Boise plumber prompts and additional emergency, affordability, and electrician searches. Result categories and observed selection behavior describe these sessions; underlying storage and ranking mechanisms remain unknown.
[^reddit-partnership]: [OpenAI and Reddit Partnership](https://openai.com/index/openai-and-reddit-partnership/?orgid=145), May 16, 2024, access to Reddit's structured Data API.
[^view-as-ai]: Serbyte, [How ChatGPT web browsing represents a webpage](https://github.com/Serbyte-Development/view-as-ai/blob/main/docs/how-chatgpt-sees-web-pages.md), public methodology, 109 diagnostic captures across 16 page families, development and validation benchmarks, accessed December 3, 2026. Content-selection scores measure agreement with observed browsing output, with ranking and indexing outside the benchmark's scope.
[^openai-api]: [OpenAI: Web search API guide](https://developers.openai.com/api/docs/guides/tools-web-search), live internet access controls, accessed December 3, 2026.
[^freshness-test]: Austin Serb, unpublished Codex web-search field test, December 1, 2026. The Serbyte homepage and Kirkland SEO page were opened in live mode and then checked through indexed searches in fresh sessions. Reported crawl ages remained unchanged in the indexed results at the immediate and approximately 12-hour follow-up checks. This small uncontrolled test establishes a difference in observed freshness; any later effect on indexing remains unknown.
[^third-party-test]: Austin Serb, unpublished Codex indexed web-search observations, November 29 and December 1, 2026. Independent unbranded Kirkland web design and SEO searches retrieved pages from Birdeye, Cylex, and FindOpen containing Serbyte. These observations establish discoverability of third-party mentions within the tested search surface; final recommendation effects require separate testing.
