# AI Search Retrieval & Indexing

AI search retrieval finds information to help a language model answer a question. Indexing makes web resources searchable in advance. Some systems can also fetch content directly from a URL during a conversation.

Verify that your website is accessible, accurately represented, and discoverable through relevant searches.

## How information enters AI search

AI search systems acquire information from indexed web documents, ranked results from search partners, on-demand page fetches, and specialized services supplying business listings or product details.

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

This conceptual model covers common operations. Acquisition routes, stored representations, ranking stages, and live retrieval vary by system.

| Stage | What it establishes |
| --- | --- |
| Discovery | A system knows the URL exists. |
| Crawling | A crawler or fetcher obtains a response. |
| Processing | The system extracts information and interprets the resource. |
| Indexing | Information is retained in a searchable collection. |
| Retrieval | A particular query returns the resource or a representation of it. |
| Context selection | Relevant material is made available for answer generation. |
| Attribution | A source receives a displayed reference in the answer. |

A crawler request confirms a visit. Indexing makes a page a potential search candidate. A citation confirms attribution in a particular answer.

Model training is a separate process. Knowledge acquired during training may influence answers and searches. Search inclusion requires evidence beyond a training-crawler visit.

See [AI SEO](../) for the broader relationship between model knowledge, retrieval, grounding, and recommendations.

## Which search indexes do AI systems use?

| System | Documented retrieval infrastructure |
| --- | --- |
| ChatGPT Search | OpenAI's indexed and cached web content, search partners, and additional retrieval during a search.[^openai-index][^chatgpt-search][^offline-search] |
| [Google AI Overviews and AI Mode](../google-ai-overviews-and-ai-mode/) | Google's Search index and its information retrieval and ranking systems.[^google-attribution] |
| Microsoft Copilot | Bing provides web-grounding infrastructure for Microsoft AI products. Copilot Studio explicitly supports searches over Bing-indexed content.[^copilot] |
| Perplexity | Perplexity's own Search API retrieves ranked pages from its web index and returns relevant excerpts.[^perplexity-search] |
| Claude | Anthropic provides iterative web search, a separate web-fetch tool, and a search crawler. Its complete provider mix remains undisclosed.[^claude-search][^anthropic-bots] |

### OpenAI has its own search index

In October 2026, Cloudflare and OpenAI described a discovery pilot that covered approximately 1% of Cloudflare's network and enabled OpenAI to discover and index hundreds of millions of additional web pages.[^openai-index]

OpenAI also documents the use of Bing in Enterprise and Edu search configurations. Its Healthcare workspaces exclude Bing. Eligible workspaces can use offline search based on OpenAI's existing indexed and cached material.[^enterprise-search][^offline-search]

The partner mix and ranking architecture for individual ChatGPT searches remain undisclosed. Test ChatGPT Search directly, since public Bing results reveal only one potential retrieval path.

Maintain visibility across relevant search indexes. See [Google Retrieval](../../how-google-search-works/retrieval/) for the underlying candidate-selection mechanisms of web search.

## How AI systems retrieve information for a question

### Query rewriting and fan-out

The model can use the user's question, conversation context, location, and other available information to formulate focused searches. It can issue additional queries based on the results it receives.[^chatgpt-search]

Suppose a customer asks:

> Which acoustic panels should I install in a large restaurant with exposed concrete walls and a $5,000 budget?

Possible searches include restaurant acoustic treatment, reverberation in concrete rooms, panel absorption coefficients, installation costs, and suppliers. A product specification or installation guide could contribute a useful fact without addressing the entire conversational question.

Identify the information needs behind complex questions and the resources that satisfy each need. Use [Search Intent](../../keyword-research/search-intent/) and [Keyword Clustering](../../keyword-research/keyword-clustering/) to group related wording and identify distinct tasks.

### Candidate retrieval and ranking

Retrieval selects relevant sources by matching words, meaning, entities, or other query and document representations. Combining lexical and semantic matching improved recall in a Google hybrid retrieval experiment.[^hybrid-retrieval]

Retrieved pages compete for inclusion in the answer. An October 2026 preprint by Chen and Koudas replayed commercial questions through search-enabled model APIs. Its ChatGPT analysis found an average of 26 consulted pages and three cited pages per question.[^retrieval-study]

| Position in ChatGPT's returned source list | Share of pages cited in the study |
| --- | ---: |
| 1 | 43.8% |
| 2 | 35.5% |
| 6 through 10 | 12.2% |
| 11 through 20 | 3.5% |

The study also found that retrieval explained 32% of the within-website variation in 90-day citation counts for a sample of 6,178 pages across 362 websites, compared with 2.8% for the measured page characteristics.

These citation rates describe observed API source-list positions within the preprint's markets, models, and observation periods. They establish no universal citation probabilities or equivalence to Google or Bing rankings.

Build relevant pages and strengthen their ability to compete in search. See [SEO Relevance](../../seo-fundamentals/relevance/) and [SEO Authority](../../seo-fundamentals/authority/).

### Search, page retrieval, and context selection

Search results often supply selected passages. Perplexity's Search API can return different excerpts from the same page for different queries.[^perplexity-search]

OpenAI's Responses API exposes search, page-opening, and within-page search actions. Its source metadata can include consulted URLs beyond those displayed as citations. The API also provides controls for live access and the amount of returned search content.[^openai-api]

Anthropic's February 2026 web-search tool introduced dynamic filtering for supported models. Search results can be filtered before they enter the model's context, reducing irrelevant material and token use.[^claude-search]

Retrieval and context selection are distinct operations. Consumer implementations can differ from these APIs. Universal chunk sizes, context-selection formulas, and minimum content lengths remain undisclosed.

## Configure crawler and content permissions

Configure access separately for search, model training, and user-requested retrieval where supported.

| Provider | Search | Training or other model uses | User-directed fetch |
| --- | --- | --- | --- |
| OpenAI | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` |
| Anthropic | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | Neither of its documented bots serves foundation-model training | `Perplexity-User` |
| Google | Googlebot, Search generative AI control | `Google-Extended` | Product-specific |
| Microsoft | Bingbot | Bing content-use directives | Product-specific |

These identities and controls have different contracts.[^openai-bots][^anthropic-bots][^perplexity-bots][^google-extended][^google-control][^bing-controls]

### Separate search access from training access

To allow OpenAI search crawling and decline model training, use these robots.txt groups:

```text
User-agent: OAI-SearchBot
Allow: /

User-agent: GPTBot
Disallow: /
```

Adapt the example to the site's existing policies. A specific crawler group takes precedence over the wildcard group under standard robots matching rules. Preserve relevant path restrictions in the applicable groups.[^robots]

OpenAI may reuse one crawl when both purposes are permitted. Its documented search-policy propagation time is approximately 24 hours. URL discovery, reprocessing, and citation timing follow separate processes.[^openai-bots]

OpenAI and Perplexity describe exceptions to robots.txt for user-initiated fetches. Anthropic documents robots.txt compliance for its search, training, and user fetcher agents.[^openai-bots][^perplexity-bots][^anthropic-bots] Protect confidential resources with authentication or server-side access control.

### Google and Microsoft content-use controls

Google's `Google-Extended` product token governs applicable foundation-model training and grounding outside Search. The Search Console generative AI control manages inclusion in Google Search's AI features independently. Blocking Googlebot or excluding a page from Google's index also affects its ability to participate in those Search experiences.[^google-extended][^google-control][^google-attribution]

Microsoft's September 2023 announcement established `noarchive` and `nocache` controls for Bing Chat. The former excludes content from that experience, and the latter limits its use to result metadata such as the title, URL, and snippet.[^bing-controls]

> [!NOTE]
> Microsoft announced replacement training and grounding preferences on October 30, 2026. The new controls begin taking effect on February 1, 2027, as Microsoft recrawls pages. Publishers relying on the existing directives should review the March 1, 2027 transition deadline and the temporary grounding settings in Bing Webmaster Tools. The new `DisallowExtended` grounding preference allows Microsoft-operated grounding while restricting its third-party grounding services.[^bing-transition]

Check current provider specifications before implementing content restrictions.

### Verify actual crawler access

A firewall can reject a crawler even when robots.txt permits access.

- Verify crawler identity using the provider's published IP ranges or supported DNS validation procedure before creating security exceptions. User-agent headers can be imitated.
- Inspect CDN, firewall, and application logs for blocked requests, rate limits, redirects, and errors.
- Check the response body as well as its status. An HTTP 200 response can contain a challenge page or an empty application shell.
- Allow the verified search crawlers you intend to serve while preserving rate limits and protection for restricted resources.

See [Crawlability](../../technical-seo/crawlability/) for discovery paths, robots matching, and crawl diagnostics.

## Make the useful information retrievable

### Rendering and initial HTML

Deliver essential titles, page text, product details, links, and factual information in the initial HTML wherever practical.

The December 2024 MERJ and Vercel crawler study found no evidence of JavaScript execution by the tested OpenAI, ClaudeBot, and PerplexityBot crawlers across its monitored websites. Googlebot had different rendering capabilities.[^crawler-study]

The findings apply to the tested crawlers and period. Search systems can use other acquisition routes, and rendering capabilities may evolve.

Use static generation, server rendering, or other methods that expose essential information without client-side interaction. Compare initial and rendered HTML across page types. See [JavaScript SEO](../../technical-seo/javascript-seo/) for rendering and search-visible content.

### Extracted content

After acquiring a page, parsers can remove surrounding interface content, retain selected text, or produce query-specific excerpts.

Extraction quality varies by parser and page structure. The 2026 Web Content Extraction Benchmark, covering 2,008 annotated pages across seven page types, demonstrates differences in accuracy across articles, products, and other templates.[^extraction-benchmark]

Inspect extracted content for missing information. Check whether headings, table labels, units, links, and conditions remain understandable together.

The open-source [View as AI](https://github.com/serbyte-development/view-as-ai) project approximates observed browsing output. Its publisher reports calibration against over 100 observed ChatGPT page representations and 99.94% content-selection F1 on a 22-page development benchmark used for tuning.[^view-as-ai] General accuracy requires independent evaluation. Index inclusion and citation eligibility require separate tests.

Compare parser previews with actual search observations whenever possible.

## Improve discovery and freshness

Give new resources stable URLs and crawlable internal links. Keep canonical annotations, redirects, sitemaps, and the content served at each URL consistent.

Use Google Search Console and Bing Webmaster Tools for available URL inspection and submission options. Verify downstream retrieval separately.

### IndexNow

IndexNow distributes verified URL-change notifications to participating engines. The participant registry on December 3, 2026 listed Bing, Yandex, Seznam, Naver, Yep, Internet Archive, and Amazonbot.[^indexnow-participants]

Notify participants when important URLs are created, materially updated, moved, or removed. An accepted notification lets each recipient evaluate the URL for crawling and indexing on its own schedule.[^indexnow]

Bing's index can supply information to AI experiences, so faster discovery can benefit downstream search consumers. The registry lists no direct submission endpoint for OpenAI, Google, Anthropic, or Perplexity. Verify refreshes in those systems independently.

### Distinguish cached information from live retrieval

A search answer may use an older document representation even after the live page has changed. OpenAI's Responses API provides an indexed/cache-only mode through `external_web_access: false`. Its live-enabled mode permits external retrieval without guaranteeing a fresh origin request for every returned URL.[^openai-api]

Offline search for eligible ChatGPT workspaces explicitly uses OpenAI's indexed and cached content. Coverage and freshness vary across resources.[^offline-search]

When correcting stale information, record the date, old value, and replacement. Check the current response, subsequent verified crawler visits, and content returned in repeated searches. A changed answer alone leaves the acquisition route uncertain.

Use supported removal tools or directives for resources that should leave search. Return the appropriate redirect or removal status for obsolete URLs. See [Indexability](../../technical-seo/indexability/) and [Redirects & Status Codes](../../technical-seo/redirects-and-status-codes/).

## Diagnose missing AI search visibility

Identify the URL, provider, search question, and desired outcome.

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

Suppose a new acoustic-panel calculator loads at its direct URL and fails to appear in searches about restaurant acoustics. Verify search-crawler access and indexable explanatory text, then investigate query relevance. Direct access establishes one prerequisite. Repeated independent retrieval provides stronger evidence of search discoverability.

Investigate answer inclusion after establishing retrieval. Prioritize discoverability when a page never appears among consulted sources.

## Evidence boundaries

Public specifications and APIs establish provider contracts. Independent studies describe observed source ranking and extraction quality within defined experiments. Complete index inventories, ranking weights, parser rules, and guaranteed refresh intervals remain undisclosed. Verify the target surface's behavior and date every diagnostic observation.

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
