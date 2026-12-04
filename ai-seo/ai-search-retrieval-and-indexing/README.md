# AI Search Retrieval & Indexing

AI search retrieval is the process of finding information that can help a language model answer a question. Indexing makes web resources searchable before the question arrives. Some systems can also retrieve content directly from a URL during a conversation.

Your website must be accessible, represented accurately, and discoverable through relevant searches to compete as a source. Each of these conditions needs separate verification.

## How information enters AI search

AI search systems acquire information through several routes. Search indexes contain previously processed web documents. Search partners can provide ranked results. On-demand fetchers can obtain additional page content, while specialized data services supply information such as business listings and product details.

```mermaid
flowchart TD
    W[Public web resources] --> D[Discovery and crawling]
    D --> P[Processing and extraction]
    P --> I[Searchable index]
    Q[Question and context] --> S[Rewritten searches]
    I --> R[Candidate retrieval]
    S --> R
    B[Partner search results] --> R
    R --> F[Optional page fetch and extraction]
    W --> F
    R --> C[Context selection]
    F --> C
    C --> A[Answer generation and attribution]
    C -.-> S
```

This is a conceptual model. Systems differ in their acquisition routes, stored representations, ranking stages, and use of live content.

| Stage | What it establishes |
| --- | --- |
| Discovery | A system knows the URL exists. |
| Crawling | A crawler or fetcher obtains a response. |
| Processing | The system extracts information and interprets the resource. |
| Indexing | Information is retained in a searchable collection. |
| Retrieval | A particular query returns the resource or a representation of it. |
| Context selection | Relevant material is made available for answer generation. |
| Attribution | A source receives a displayed reference in the answer. |

A crawler request in your server logs establishes a visit. An indexed page establishes a potential search candidate. A citation establishes displayed attribution for a particular answer.

Training data follows a separate process. Content learned during model training may influence answers and searches, but a training-crawler visit establishes no search inclusion.

See [AI SEO](../) for the broader relationship between model knowledge, retrieval, grounding, and recommendations.

## Which search indexes do AI systems use?

AI search can draw from several retrieval infrastructures. Search providers can maintain their own indexes, obtain results from partners, combine search services, and fetch additional information when needed.

| System | Documented retrieval infrastructure |
| --- | --- |
| ChatGPT Search | OpenAI's indexed and cached web content, search partners, and additional retrieval during a search.[^openai-index][^chatgpt-search][^offline-search] |
| Google AI Overviews and AI Mode | Google's Search index and its information retrieval and ranking systems.[^google-attribution] |
| Microsoft Copilot | Bing provides web-grounding infrastructure for Microsoft AI products. Copilot Studio explicitly supports searches over Bing-indexed content.[^copilot] |
| Perplexity | Perplexity's own Search API retrieves ranked pages from its web index and returns relevant excerpts.[^perplexity-search] |
| Claude | Anthropic provides iterative web search, a separate web-fetch tool, and a search crawler. Its complete provider mix remains undisclosed.[^claude-search][^anthropic-bots] |

### OpenAI has its own search index

In October 2026, Cloudflare and OpenAI described a discovery pilot that covered approximately 1% of Cloudflare's network and enabled OpenAI to discover and index hundreds of millions of additional web pages.[^openai-index]

OpenAI also documents the use of Bing in Enterprise and Edu search configurations. Its Healthcare workspaces exclude Bing. Eligible workspaces can use offline search based on OpenAI's existing indexed and cached material.[^enterprise-search][^offline-search]

These disclosures establish multiple retrieval paths. The exact partner mix and ranking architecture for individual ChatGPT searches remain undisclosed. A page's absence from public Bing results is insufficient evidence of its absence from ChatGPT Search.

Maintain visibility across relevant search indexes. Traditional [Google Retrieval](../../how-google-search-works/retrieval/) explains the candidate-selection problem that also matters when generative search relies on underlying web search.

## How AI systems retrieve information for a question

### Query rewriting and fan-out

The model can use the user's question, conversation context, location, and other available information to formulate focused searches. It can issue additional queries based on the results it receives.[^chatgpt-search]

Suppose a customer asks:

> Which acoustic panels should I install in a large restaurant with exposed concrete walls and a $5,000 budget?

Possible searches include restaurant acoustic treatment, reverberation in concrete rooms, panel absorption coefficients, installation costs, and suppliers. A product specification or installation guide could contribute a useful fact without addressing the entire conversational question.

This changes how to research search opportunities. Identify the individual information needs behind complex questions and determine which existing resources satisfy each need. Use [Search Intent](../../keyword-research/search-intent/) and [Keyword Clustering](../../keyword-research/keyword-clustering/) to distinguish related wording from genuinely different tasks.

### Candidate retrieval and ranking

Retrieval narrows the searchable collection to a set of relevant sources. A system can match words, meaning, entities, or other representations of a query and document. Google's published hybrid retrieval research demonstrates how combining lexical and semantic matching can improve recall in a retrieval experiment.[^hybrid-retrieval]

A retrieved page still competes for attention within the source set. In an October 2026 preprint, Chen and Koudas replayed commercial questions through search-enabled model APIs. Their ChatGPT analysis found an average of 26 consulted pages and three cited pages per question.[^retrieval-study]

| Position in ChatGPT's returned source list | Share of pages cited in the study |
| --- | ---: |
| 1 | 43.8% |
| 2 | 35.5% |
| 6 through 10 | 12.2% |
| 11 through 20 | 3.5% |

The study also found that retrieval explained 32% of the within-website variation in 90-day citation counts for a sample of 6,178 pages across 362 websites, compared with 2.8% for the measured page characteristics.

The source-list positions describe the observed API ranking. They cannot be interpreted as a universal citation probability or the equivalent of a traditional Google or Bing position. The study is a preprint based on particular markets, models, and observation periods.

Build pages that closely match useful searches and strengthen the website's ability to compete for them. See [SEO Relevance](../../seo-fundamentals/relevance/) and [SEO Authority](../../seo-fundamentals/authority/).

### Search, page retrieval, and context selection

Search results often supply selected passages. Perplexity's Search API returns query-dependent excerpts, so different searches can return different text from the same page.[^perplexity-search]

OpenAI's Responses API exposes search, page-opening, and within-page search actions. Its source metadata can include consulted URLs beyond those displayed as citations. The API also provides controls for live access and the amount of returned search content.[^openai-api]

Anthropic's February 2026 web-search tool introduced dynamic filtering for supported models. Search results can be filtered before they enter the model's context, reducing irrelevant material and token use.[^claude-search]

These public interfaces establish distinct retrieval and context-selection operations. Consumer products may use different implementations, and providers have not disclosed universal document-chunk sizes, context-selection formulas, or minimum content lengths.

## Configure crawler and content permissions

Choose which public resources should be available for search, model training, and user-requested retrieval. These are separate purposes.

| Provider | Search | Training or other model uses | User-directed fetch |
| --- | --- | --- | --- |
| OpenAI | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` |
| Anthropic | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | Neither of its documented bots serves foundation-model training | `Perplexity-User` |
| Google | Googlebot, Search generative AI control | `Google-Extended` | Product-specific |
| Microsoft | Bingbot | Bing content-use directives | Product-specific |

These identities and controls have different contracts.[^openai-bots][^anthropic-bots][^perplexity-bots][^google-extended][^google-control][^bing-controls]

### Separate search access from training access

A publisher who wants OpenAI search visibility while declining model training can use these groups in robots.txt:

```text
User-agent: OAI-SearchBot
Allow: /

User-agent: GPTBot
Disallow: /
```

Adapt the example to the site's existing policies. A specific crawler group takes precedence over the wildcard group under standard robots matching rules. Preserve relevant path restrictions in the applicable groups.[^robots]

OpenAI may reuse one crawl for both purposes when both are permitted. Its documented search-policy propagation time is approximately 24 hours. That time concerns robots.txt changes; URL discovery, reprocessing, and citation timing remain separate.[^openai-bots]

OpenAI and Perplexity describe exceptions to robots.txt for user-initiated fetches. Anthropic documents robots.txt compliance for its search, training, and user fetcher agents.[^openai-bots][^perplexity-bots][^anthropic-bots] Protect confidential resources with authentication or server-side access control.

### Google and Microsoft content-use controls

Google's `Google-Extended` product token governs applicable foundation-model training and grounding outside Search. The Search Console generative AI control manages inclusion in Google Search's AI features independently. Blocking Googlebot or excluding a page from Google's index also affects its ability to participate in those Search experiences.[^google-extended][^google-control][^google-attribution]

Microsoft's September 2023 announcement established `noarchive` and `nocache` controls for Bing Chat. The former excludes content from that experience, and the latter limits its use to result metadata such as the title, URL, and snippet.[^bing-controls]

> [!NOTE]
> Microsoft announced replacement training and grounding preferences on October 30, 2026. The new controls begin taking effect on February 1, 2027, as Microsoft recrawls pages. Publishers relying on the existing directives should review the March 1, 2027 transition deadline and the temporary grounding settings in Bing Webmaster Tools. The new `DisallowExtended` grounding preference allows Microsoft-operated grounding while restricting its third-party grounding services.[^bing-transition]

Always check the current provider contract before implementing content restrictions.

### Verify actual crawler access

A valid robots.txt policy can coexist with a firewall that rejects the crawler.

- Verify crawler identity using the provider's published IP ranges or supported DNS validation procedure.
- Inspect CDN, firewall, and application logs for blocked requests, rate limits, redirects, and errors.
- Check the response body as well as its status. An HTTP 200 response can contain a challenge page or an empty application shell.
- Allow the verified search crawlers you intend to serve while preserving rate limits and protection for restricted resources.

A user-agent header can be imitated. Use the provider's supported verification mechanisms before creating security exceptions. See [Crawlability](../../technical-seo/crawlability/) for discovery paths, robots matching, and crawl diagnostics.

## Make the useful information retrievable

### Rendering and initial HTML

Important content should be present in the initial HTML response wherever practical. This includes titles, meaningful page text, product details, links, and factual information that a search system needs to understand the resource.

The December 2024 MERJ and Vercel crawler study found no evidence of JavaScript execution by the tested OpenAI, ClaudeBot, and PerplexityBot crawlers across its monitored websites. Googlebot had different rendering capabilities.[^crawler-study]

These observations describe the tested crawlers and period. Current search systems can use other acquisition routes, and their rendering capabilities may evolve.

Use static generation, server rendering, or other delivery methods that expose the essential information without requiring client-side interaction. Compare initial and rendered HTML for representative page types. [JavaScript SEO](../../technical-seo/javascript-seo/) covers rendering and search-visible content in more detail.

### Extracted content

Acquiring a page and extracting the relevant information are separate operations. Parsers can remove surrounding interface content, retain selected text, or produce excerpts based on a query.

Extraction quality varies with page structure and parser. The 2026 Web Content Extraction Benchmark contains 2,008 annotated pages across seven page types. Its results demonstrate differences in extraction accuracy across articles, products, and other templates.[^extraction-benchmark]

Inspect representative resources for missing information after extraction. A useful audit checks whether headings, table labels, units, links, and conditions remain understandable together.

One diagnostic option is the open-source [View as AI](https://github.com/serbyte-development/view-as-ai) project. Its publisher reports calibration against over 100 observed ChatGPT page representations and 99.94% content-selection F1 on a 22-page development benchmark used for tuning.[^view-as-ai] The tool approximates observed browsing output. That development-set result provides no independent estimate of accuracy across all websites, and the tool cannot establish index inclusion or citation eligibility.

Compare parser previews with actual search observations whenever possible.

## Improve discovery and freshness

Give new resources stable URLs and crawlable internal links. Keep canonical annotations, redirects, sitemaps, and the content served at each URL consistent.

Use available indexing inspection and submission tools. Google Search Console and Bing Webmaster Tools can help diagnose participation in their respective indexes. They cannot establish inclusion in every downstream retrieval system.

### IndexNow

IndexNow distributes verified URL-change notifications to participating engines. The participant registry on December 3, 2026 listed Bing, Yandex, Seznam, Naver, Yep, Internet Archive, and Amazonbot.[^indexnow-participants]

Notify participants when important URLs are created, materially updated, moved, or removed. An accepted notification gives an engine the opportunity to evaluate the URL for crawling and indexing. Each recipient retains its own selection and scheduling decisions.[^indexnow]

Bing's index can supply information to AI experiences, so faster discovery of changes can benefit downstream search consumers. The published registry provides no direct submission endpoint for OpenAI, Google, Anthropic, or Perplexity. A successful IndexNow request cannot establish a refresh in those systems.

### Distinguish cached information from live retrieval

A search answer may use an older document representation even after the live page has changed. OpenAI's Responses API provides an indexed/cache-only mode through `external_web_access: false`. Its live-enabled mode permits external retrieval without guaranteeing a fresh origin request for every returned URL.[^openai-api]

Offline search for eligible ChatGPT workspaces explicitly uses OpenAI's indexed and cached content. Coverage and freshness vary across resources.[^offline-search]

When correcting stale information, record the change date, old value, and replacement value. Check the current server response, subsequent verified crawler visits, and the content returned in repeated searches. A changed answer by itself leaves the acquisition route uncertain.

Use supported removal tools or directives when a resource should no longer be searchable. For obsolete URLs, return the appropriate redirect or removal status. Refer to [Indexability](../../technical-seo/indexability/) and [Redirects & Status Codes](../../technical-seo/redirects-and-status-codes/) for these workflows.

## Diagnose missing AI search visibility

Start with the precise URL, the target provider, the search question, and the outcome you want to observe.

| Observation | Next investigation |
| --- | --- |
| No verified search-crawler visits appear in the logs. | Check discovery paths, crawler permissions, and logging coverage. |
| The crawler is blocked or receives a challenge. | Inspect CDN and application security rules for the verified crawler. |
| The page loads but its essential content is absent. | Compare the response HTML, rendered content, and extraction output. |
| The URL is accessible but cannot be found through relevant searches. | Investigate available index reports, canonical selection, and query relevance. |
| The source is retrieved with outdated information. | Check the live resource, last observed crawl, cached material, and refresh opportunities. |
| The URL is consulted but omitted from citations. | Investigate relevance, competing sources, and support for the answer. |

Use complementary tests:

1. Check the resource's accessibility and correct content through an ordinary public request.
2. Inspect index status where the search provider offers a publisher-side tool.
3. Search for the page's title, distinctive subject matter, and domain. A restricted query is a useful observation with incomplete coverage.
4. Run independent searches representing the customer task without supplying the target URL.
5. Open the URL directly where supported and compare the returned information with the current page.
6. Record consulted sources and displayed citations when the product exposes both.

For example, a newly published acoustic-panel calculator might be accessible through its direct URL but absent from searches about restaurant acoustics. Verify search-crawler access and the calculator's indexable explanatory text, then investigate its relevance to actual searches. Successful direct access establishes one prerequisite. Repeated independent retrieval is stronger evidence of search discoverability.

Investigate answer inclusion after establishing retrieval. A page that consistently enters the source set has a different optimization problem from a page that never appears among consulted sources.

## Evidence boundaries

Public crawler specifications and search APIs establish concrete differences in search access, indexing, retrieval, and context selection. Independent research provides useful observations of source ranking and extraction quality within defined experiments.

Complete index inventories, provider-specific ranking weights, parser rules, and guaranteed refresh intervals remain undisclosed. Verify the actual behavior of the target surface and date every diagnostic observation.

[^openai-index]: [Cloudflare and OpenAI: making AI discovery better for everyone](https://blog.cloudflare.com/cloudflare-openai-discovery-agentic-web/), October 15, 2026, discovery and indexing pilot.
[^chatgpt-search]: [OpenAI: Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt), search reformulation, context and search partners, checked December 3, 2026.
[^offline-search]: [OpenAI: Offline web search for ChatGPT workspaces](https://help.openai.com/en/articles/20001203-offline-web-search-for-chatgpt-workspaces), indexed and cached content, coverage and freshness, checked December 3, 2026.
[^enterprise-search]: [OpenAI: ChatGPT search for Enterprise and Edu](https://help.openai.com/en/articles/10093903-chatgpt-search-for-enterprise-and-edu), Bing and Healthcare workspace distinctions, checked December 3, 2026.
[^google-attribution]: [Google: Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality), Search retrieval and supporting-link requirements, checked December 3, 2026.
[^copilot]: [Microsoft: Data, privacy, and security for web search in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/data-privacy-security-web-search), Bing-based grounding.
[^perplexity-search]: [Perplexity: How Search Works](https://docs.perplexity.ai/docs/search/overview), Search API contract, query-specific snippets, checked December 3, 2026.
[^claude-search]: [Anthropic: Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), iterative retrieval and dynamic filtering, checked December 3, 2026.
[^hybrid-retrieval]: [Google Research: Leveraging Semantic and Lexical Matching to Improve the Recall of Retrieval Systems: A Hybrid Approach](https://research.google/pubs/leveraging-semantic-and-lexical-matching-to-improve-the-recall-of-retrieval-systems-a-hybrid-approach/), experimental retrieval mechanism.
[^retrieval-study]: Mahe Chen and Nick Koudas, [What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO)](https://arxiv.org/html/2610.15033v1), October 10, 2026, preprint, sections 6.1 through 6.4 and Table 3.
[^openai-api]: [OpenAI: Web search API guide](https://developers.openai.com/api/docs/guides/tools-web-search), output and citations, source metadata, returned-token budget and live access, checked December 3, 2026.
[^openai-bots]: [OpenAI: Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), crawler roles, independent controls, IP lists, user-initiated requests, checked December 3, 2026.
[^anthropic-bots]: [Anthropic: Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), crawler roles and robots.txt behavior, checked December 3, 2026.
[^perplexity-bots]: [Perplexity: Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers), crawler and user fetcher behavior, checked December 3, 2026.
[^google-extended]: [Google: Overview of the Google-Extended token](https://developers.google.com/crawling/docs/google-extended), content-use controls, checked December 3, 2026.
[^google-control]: [Google: Search generative AI control](https://support.google.com/webmasters/answer/16908024), global availability from August 31, 2026 and scope of feature exclusion.
[^bing-controls]: Fabrice Canel, [Announcing new options for webmasters to control usage of their content in Bing Chat](https://blogs.bing.com/webmaster/2023/9/Announcing-new-options-for-webmasters-to-control-usage-of-their-content-in-Bing-Chat/), September 2023.
[^bing-transition]: Krishna Madhavan, [Your content, your choice: clearer preferences for training and grounding](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/), October 30, 2026, forthcoming controls and transition schedule.
[^robots]: [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309), September 2022, section 2.2, user-agent groups and rule matching.
[^crawler-study]: Giacomo Zecchini et al., [The rise of the AI crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler), December 17, 2024, observed rendering behavior across monitored websites.
[^extraction-benchmark]: [Web Content Extraction Benchmark](https://webcontentextraction.org/), April 2026, 2,008 annotated pages, seven page types and extractor comparisons.
[^view-as-ai]: [View as AI: public package methodology](https://pypi.org/project/view-as-ai/), publisher-reported calibration and development benchmark, checked December 3, 2026.
[^indexnow-participants]: [IndexNow: participant registry](https://www.indexnow.org/searchengines.json), checked December 3, 2026.
[^indexnow]: [IndexNow: FAQ](https://www.indexnow.org/faq), URL notification, crawl scheduling and independent indexing decisions.
