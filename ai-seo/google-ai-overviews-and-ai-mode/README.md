# Google AI Overviews & AI Mode

AI Overviews and AI Mode use generative models integrated with Google's search index, retrieval systems, and ranking infrastructure. Both can synthesize information from multiple sources and present supporting links. They introduce additional decisions about when an answer appears, which evidence informs it, and which sources receive attribution.

## AI Overviews vs. AI Mode

AI Overviews appear within the standard search results when Google determines that a generated response is appropriate. AI Mode provides a dedicated conversational search experience that can investigate complex questions and follow-up requests.

| Characteristic | AI Overviews | AI Mode |
| --- | --- | --- |
| Entry point | Standard Google Search results | AI Mode or a transition from an AI Overview |
| Activation | Automatic feature selection | User-initiated experience |
| Search context | The current search and its available context | The current request and conversation context |
| Response | A generated summary alongside other Search results | A generated response supporting further exploration |
| Sources | Ranked Search results and additional retrieved evidence | Related searches and other relevant information sources |

Both use customized Gemini models. Google's May 2025 product announcement describes AI Mode's ability to conduct multiple searches across related subtopics. Its May 2026 update describes carrying conversation context from an AI Overview into AI Mode for follow-up questions.[^ai-mode][^follow-ups]

The Gemini app is a separate product with separate content-use controls. See [AI Search Retrieval & Indexing](../ai-search-retrieval-and-indexing/) for retrieval systems across providers.

## How Google decides when to show an AI Overview

Generating a possible answer and selecting a feature for display are separate operations.

Google's whole-page ranking system, Tangram, combines signals to determine which Search features to present. The plaintiffs' May 2025 proposed findings of fact identify a specific AI Overview use case: paragraph 86 cites expert Gregory Durrett's testimony connecting Glue signals to Tangram's decision to show an AI Overview.[^remedies-proposed]

Glue records historical interactions with search results and features. The disclosed relationship establishes a role in feature triggering. It leaves Glue's involvement in choosing individual supporting links and the exact feature-selection formula unknown.

Google also describes safety checks and a higher quality threshold for sensitive questions. A response may be withheld when reliable evidence is insufficient or the answer would violate applicable safety or Search policies.[^attribution]

Activation varies considerably across queries. Xu, Iqbal, and Montgomery collected 55,393 trending searches across 19 categories between March 13 and April 21, 2026. AI Overviews appeared for 13.7% of the sampled searches overall and 64.7% of question-form queries.[^activation-study]

These are observations of a trending-query corpus. They provide no general estimate of the share of all Google searches that trigger an AI Overview or proof that question wording alone causes activation.

Assess actual feature prevalence across the searches your audience uses. For the underlying whole-page ranking mechanisms, see [Google Glue](../../how-google-search-works/whole-page-ranking/glue/) and [Whole-Page Ranking](../../how-google-search-works/whole-page-ranking/).

## How Google generates answers and selects sources

Google's attribution and factuality documentation describes four operations: initial ranked retrieval, related searches, grounding and corroboration, and link presentation.[^attribution]

```mermaid
flowchart TD
    Q[Question and context] --> R[Ranked Search results]
    Q --> F[Related searches]
    I[Google Search index] --> R
    I --> F
    R --> E[Retrieved evidence]
    F --> E
    D[Knowledge Graph and other data] --> E
    E --> G[Grounded answer generation]
    G --> C[Corroboration]
    E --> C
    C --> L[Supporting-link selection and layout]
    L --> A[Presented response]
    T[Feature selection and safety checks] -.-> A
```

The diagram represents disclosed information flows. Exact execution order, model routing, and the timing of feature-selection and safety checks remain partly undisclosed.

### Ranked retrieval

Google supplies relevant snippets from the ranked web results as initial evidence for AI Overviews. Its search infrastructure makes topicality, freshness, and broader quality signals available to generative Search.[^attribution]

Court records also identify a lower-latency retrieval system called **FastSearch**. The September 2025 remedies opinion, finding 44, describes FastSearch retrieving fewer documents and generating abbreviated ranked results using RankEmbed signals. The court describes a tradeoff between retrieval speed and result quality.[^remedies-opinion]

The plaintiffs' proposed finding 85 specifically describes an AI Overview architecture using FastSearch and MAGIT, a fine-tuned Gemini model, based on Durrett's testimony and cited Google exhibits.[^remedies-proposed] That record establishes the architecture described during the 2025 trial. It does not establish that every current AI Overview or AI Mode request follows that exact implementation.

The practical implication is that the visible organic results provide an incomplete view of generative retrieval. See [Google Retrieval](../../how-google-search-works/retrieval/) and [RankEmbed](../../how-google-search-works/retrieval/rankembed/) for the underlying mechanisms.

### Query fan-out

Google can generate additional searches to obtain information for different parts of a question. AI Mode can run multiple related searches in parallel, then use their results to build a response.[^ai-mode][^attribution]

For example, someone researching acoustic panels for a restaurant might ask which materials work best with exposed concrete walls and high ceilings. Potential information needs include:

- Reverberation and absorption requirements for the room.
- Suitable panel materials and measured acoustic performance.
- Installation options for concrete surfaces and ceilings.
- Project costs and applicable safety requirements.

A page providing measured absorption coefficients could contribute evidence to the answer even if it ranks poorly for the full conversational question.

Google patent US12639300B2 describes generating and selecting related subqueries using evaluation criteria that include relevance and diversity.[^fanout-patent] This is a documented design; its precise production use remains unverified.

Build resources around the meaningful questions and tasks behind the search. Use [Keyword Research](../../keyword-research/) and [Information Architecture](../../seo-fundamentals/information-architecture/) to choose appropriate resource boundaries. A list of hypothesized fan-out searches provides research ideas. The actual searches executed by Google require direct evidence.

### Grounding and corroboration

Grounding supplies external evidence to the model. Corroboration checks whether sources support statements in the response. A document retrieved during the initial search may help formulate the answer, and other documents may supply stronger support for particular claims.

Google's patent US11886828B1 describes generating summaries from search results and identifying documents that support generated content. Google's AGREE research investigates training language models to ground their own statements and cite retrieved passages, including additional retrieval when needed.[^summary-patent][^agree]

These sources illustrate ways that generative search can operate at the level of individual passages and claims. The patent and research implementation establish possible mechanisms. Current Search deployment of their specific algorithms remains unverified.

Make important facts understandable with their conditions, units, dates, and supporting evidence. A claim about an acoustic panel's performance should identify the tested configuration and measurement standard so a reader can interpret it correctly.

### Source selection and presentation

Google balances relevance, quality, source diversity, and presentation when selecting supporting links. Links can appear inline, in source cards, or in expandable groups.[^attribution]

A page can contribute evidence without receiving a prominent link. Several pages may support the same claim. Different sources may also be used for distinct parts of the answer.

RESONEO's October 2026 analysis of reconstructed Google schemas reports separate representations for passages, freshness, duplicate content, ranking constraints, and corroboration. Its reported identifiers include `PassageSignals`, `FreshnessSignals`, `DedupeSignals`, `MagiInputRankingConstraint`, and `CorroborationRankingSignals`.[^schemas]

These declarations provide additional mechanism-level evidence. Their present activation, weights, and precise relationships remain unverified. A recorded freshness field, for example, supplies no evidence for a universal recency bonus.

## Google can answer with several kinds of information

Generative Search can draw from web pages, data feeds, and the Knowledge Graph. Shopping and local searches can incorporate structured product and business information.

RESONEO's reconstruction distinguishes linked web sources from Knowledge Graph-derived information, user reviews, and shopping data in the reported `MagiSourceType` declarations. The published Knowledge Graph schemas also distinguish restrictions on Search grounding, non-Search grounding, and training. The provenance schema includes a `REQUIRES_CITATION` restriction.[^schemas] These structures represent different source and attribution roles.

A business recommendation may depend on its products, location, offerings, reviews, and related independent information. Its official website is one possible source for those facts.

Keep business information accurate across relevant Google products and public sources. [Local SEO](../../local-seo/) covers business profiles, reviews, and business data. [Google Knowledge Graph](../../how-google-search-works/knowledge-graph/) covers entity information and its underlying mechanisms.

### Citations require verification

Google's checks and evaluation processes aim to improve factual accuracy and attribution. Errors remain possible.

The 2026 Xu et al. study evaluated 98,020 individual claims extracted from AI Overviews and classified 11.0% as unsupported by the cited pages. Its source-quality and claim-fidelity assessments were largely independent. The results depend on the study's automated claim-evaluation methodology.[^activation-study]

Inspect the actual passage an answer attributes to your website. Check its factual accuracy, whether the linked resource supports it, and whether important qualifications remain intact.

## How organic rankings relate to citations

Organic visibility contributes to Google's initial retrieval, and fan-out creates additional opportunities to retrieve relevant pages.

Ahrefs' March 2, 2026 study of 863,000 keyword result pages and approximately four million AI Overview URLs measured where cited pages appeared in the standard organic results for the original search.[^rank-overlap]

| Organic position for the original query | Share of cited URLs |
| --- | ---: |
| Top 10 | 37.1% |
| 11 through 100 | 26.2% |
| Outside the top 100 | 36.7% |

The result establishes that first-page organic rankings for the original query are unnecessary for an individual citation. It leaves the page's rankings for related searches and its retrieval route unknown. The earlier July 2025 study used a narrower citation extraction method, so its higher overlap figure cannot establish the size of a subsequent change in Google's source selection.

Rich Sanger and Authoritas investigated 11,163 searches in September 2024, including 2,358 with AI Overviews. Comparing citations against additional search result sets increased the observed overlap:[^related-query-study]

| Search result sets compared | Share of AI Overview links found |
| --- | ---: |
| Original query | 46.3% |
| Original and related queries | 60.4% |
| Original, related, and reformulated queries | 67.3% |

The related queries came from Google's suggestions and the researchers constructed the reformulations. The study identifies an expanded opportunity set; Google's actual internal fan-out remains unknown.

Prioritize competitive [SEO Strategy](../../seo-strategy/) across relevant search needs, including narrower queries where the website can supply especially useful information.

### AI Mode and AI Overviews cite different sources

Ahrefs compared both experiences using September 2025 US data. Its citation analysis of 540,000 paired responses reported 13.7% URL overlap. A separate content comparison across 730,000 pairs found an average semantic similarity score of 0.86.[^surface-overlap]

Similar answers can therefore appear with different citations. These comparisons use single response generations; repeated observations may reveal a larger shared pool of sources.

Measure the two surfaces separately where possible. A citation in AI Mode provides no guarantee of one in AI Overviews.

## Control eligibility and content use

Google requires indexed, snippet-eligible pages participating in its Search generative AI features for supporting-link eligibility.[^attribution]

Begin with [Indexability](../../technical-seo/indexability/), [Crawlability](../../technical-seo/crawlability/), and [Canonicalization](../../technical-seo/canonicalization/). Verify the intended URL is eligible and the relevant content is accessible.

### Search generative AI control

Since August 31, 2026, the separate Search generative AI control has been available worldwide. In Search Console, select **Settings > Search generative AI**.[^ai-control]

| Setting | Effect |
| --- | --- |
| Include | Allows eligible content and links to participate in the covered AI features. |
| Exclude | Prevents the site's crawled content from serving as grounding input and its links from appearing in the covered features. |
| Inherit | Applies the relevant parent property's setting unless overridden. |

The control covers AI Overviews, AI Mode, and generative Discover features. Exclusion preserves eligibility for ordinary Search results. Child properties can override inherited settings, and propagation may take several days.

Content and references from other websites can still inform an answer about the same subject or business. Separate product agreements and participation choices also retain their own scope.

### Page-level and passage-level restrictions

Use Google's supported directives to manage individual resources and portions of content.[^robots-meta]

| Control | Documented effect |
| --- | --- |
| `noindex` | Excludes the resource from Google Search once processed. |
| `nosnippet` | Prevents text snippets and direct use of page content as input to AI Overviews and AI Mode. |
| `max-snippet:N` | Limits textual preview length and how much page content may be used directly in AI Search. A value of zero is equivalent to `nosnippet`. |
| `data-nosnippet` | Excludes specified text in supported HTML elements from snippet presentation, including applicable AI Search displays. |

Separately authorized uses of content, including some structured data or licensed information, can have different rules. Keep pages crawlable so Google can process the applicable directives. Authentication is the appropriate control for confidential content.

### Google-Extended

The `Google-Extended` robots.txt token controls applicable model-training uses and grounding in Google products outside Search. Google records this preference when its crawlers fetch a resource and applies it to downstream content uses.[^google-extended]

Use the Search Console control to manage AI Search participation. Blocking Google-Extended alone leaves the site eligible for AI Overviews and AI Mode.

## Measure visibility and traffic

Google's dedicated Search generative AI performance report covers AI Overviews and AI Mode together. The December 1, 2026 update added clicks and CTR to the existing impression metrics. The report supports page, country, date, device, and text-based or multimodal search-type breakdowns.[^performance-report][^reporting-update]

Search Console Insights is also introducing AI query groups. Impression share measures the proportion of generated responses in a query group that contain at least one link to the property. The new metric uses five 20-percentage-point ranges. The December 1 announcement specifies groups exceeding 100 impressions, with rollout still in progress.[^reporting-update]

The report excludes the Gemini app and Search Labs experiments. Property-level aggregation can count several links to one property as a single impression. AI data also contributes to overall Search performance. Avoid summing these totals as independent traffic sources.[^performance-report]

Combine these reports with repeated direct observations of both experiences. A July 2026 RESONEO browser investigation reports that some previously observable grounding URLs disappeared from client payloads; across 16 captures, it found no exposed fan-out subqueries.[^browser-research] Treat browser-visible sources as an observable subset. Their absence cannot establish the complete server-side retrieval pool.

### Visibility and traffic can diverge

A citation impression creates an opportunity to visit a website. An answer may satisfy the information need without generating a visit.

Pew Research Center's July 2025 study examined browsing data from 900 US adults and 68,879 unique Google searches. Traditional-result clicks occurred on 8% of visits associated with an AI summary and 15% of visits without one. About 1% of visits with an AI summary included a click classified as an AI source click.[^pew-clicks]

The researchers reconstructed the result pages after collecting browsing activity and tracked up to three AI source URLs. Query differences and the time gap limit causal interpretation.

An August 2026 preregistered field experiment involving 1,100 participants estimated that assignment to an AI Mode-only experience reduced outbound click-through by 18.8 percentage points. Its estimated increase from removing AI Overviews and AI Mode was 8.8 percentage points among compliers, with only 51.1% of AI Overviews successfully hidden during the intervention. The preprint's short duration, desktop population, and intervention limits matter when interpreting these estimates.[^referral-experiment]

Track actual visits and qualified business outcomes alongside impressions. See [SEO Analytics & Measurement](../../seo-analytics/).

## Improve visibility in Google AI Search

Use the retrieval and attribution mechanisms to prioritize work:

1. Verify Google indexing, snippet eligibility, and the effective Search generative AI control.
2. Inspect actual AI Overviews and AI Mode responses for commercially relevant questions.
3. Identify the facts, comparisons, and supporting resources required to answer those questions. Check existing pages for relevant gaps.
4. Publish useful evidence that supports specific claims and make it available in search-visible content. Improve traditional search competitiveness for the relevant information needs.
5. Check displayed links and factual attribution across repeated observations.
6. Compare Search Console visibility with website traffic and customer outcomes.

If an answer attributes an inaccurate statement to your page, check the original content for ambiguity or outdated information. Correct it and request a recrawl where appropriate. Google also provides feedback mechanisms below generated responses for incorrect attribution.[^attribution]

Use this workflow to distinguish absent features, eligibility problems, weak search retrieval, citation selection, and limited click opportunity. Each calls for a different response.

The broader [AI SEO](../) guide covers cross-platform optimization. [AI Search Retrieval & Indexing](../ai-search-retrieval-and-indexing/) covers discovery, crawling, extraction, and retrieval diagnostics.

[^ai-mode]: Elizabeth Reid, [AI in Search: Going beyond information to intelligence](https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/), May 20, 2025, AI Mode and query fan-out.
[^follow-ups]: Elizabeth Reid, [A new era for AI Search](https://blog.google/products-and-platforms/products/search/search-io-2026/), May 19, 2026, conversational Search and follow-up experience.
[^remedies-proposed]: [Plaintiffs' Remedies Proposed Findings of Fact](https://www.justice.gov/atr/media/1402141/dl#page=28), May 29, 2025, paragraphs 85 and 86, citing Durrett's remedies testimony and Google exhibits.
[^attribution]: [Google: Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality), updated November 24, 2026, source selection, safety checks, eligibility, and reporting issues.
[^activation-study]: Haofei Xu, Umar Iqbal, and Jacob M. Montgomery, [Measuring Google AI Overviews: Activation, Source Quality, Claim Fidelity, and Publisher Impact](https://arxiv.org/abs/2605.14021), ACM IMC 2026, revision October 1, 2026. Trending-query corpus and claim-fidelity measurements.
[^remedies-opinion]: [U.S. District Court Remedies Memorandum Opinion](https://www.govinfo.gov/content/pkg/USCOURTS-dcd-1_20-cv-03010/pdf/USCOURTS-dcd-1_20-cv-03010-3.pdf#page=39), September 2, 2025, finding 44, FastSearch and RankEmbed.
[^fanout-patent]: [Google patent US12639300B2](https://patents.google.com/patent/US12639300B2/en), granted May 26, 2026, candidate-subquery selection.
[^summary-patent]: [Google patent US11886828B1: Generative summaries for search results](https://patents.google.com/patent/US11886828B1/en), January 30, 2024, generated summaries and supporting documents.
[^agree]: Xi Ye et al., [Effective Large Language Model Adaptation for Improved Grounding and Citation Generation](https://aclanthology.org/2024.naacl-long.346/), NAACL 2024, AGREE research framework.
[^schemas]: [RESONEO: What AI Overviews and AI Mode read before they answer](https://think.resoneo.com/ai-overviews-ai-mode/), October 2026, reconstructed schema descriptions for generative Search signals and source types.
[^rank-overlap]: Louise Linehan, [Update: 38% of AI Overview Citations Pull From The Top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/), March 2, 2026, standard organic result comparison; citation extraction changed from the earlier study.
[^related-query-study]: Rich Sanger and Authoritas, [Google AI Overview Study: Link Selection Based on Related Queries](https://richsanger.com/google-ai-overview-study-link-selection-based-on-related-queries/), September 8, 2024, expanded-query result comparison.
[^surface-overlap]: Despina Gavoyannis, [Are AI Mode and AI Overviews Just Different Versions of the Same Answer?](https://ahrefs.com/blog/ai-overviews-vs-ai-mode/), December 15, 2025, single-generation comparison of paired September 2025 US responses.
[^ai-control]: [Google: Search generative AI control](https://support.google.com/webmasters/answer/16908024), global availability August 31, 2026, scope and inheritance.
[^robots-meta]: [Google: Robots meta tag, data-nosnippet, and X-Robots-Tag specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag), indexing and preview controls, checked December 3, 2026.
[^google-extended]: [Google: Overview of the Google-Extended token](https://developers.google.com/crawling/docs/google-extended), updated November 24, 2026, training and non-Search grounding controls.
[^performance-report]: [Google: Generative AI performance report (Search)](https://support.google.com/webmasters/answer/16984139), report scope, dimensions, and aggregation, checked December 3, 2026.
[^reporting-update]: [Google: Deeper insights into your Search generative AI and property group performance in Search Console](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), December 1, 2026, clicks, CTR, and phased query-group reporting.
[^browser-research]: [RESONEO: What Google reads, shows and hides in its AI answers](https://think.resoneo.com/aio-aim-deepdive/v2/), July 2026, browser observations and extraction limitations.
[^pew-clicks]: Athena Chapekis and Anna Lieb, [Google users are less likely to click on links when an AI summary appears in the results](https://www.pewresearch.org/short-reads/2025/07/21/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/), July 22, 2025, browsing panel and reconstructed result pages.
[^referral-experiment]: Stephanie T. Wang et al., [AI in Search Reduces Publisher Referrals Without Improving User Experience: Experimental Evidence](https://arxiv.org/abs/2608.18352), August 18, 2026, preregistered field experiment, preprint.
