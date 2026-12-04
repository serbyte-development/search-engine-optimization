# Google AI Overviews & AI Mode

AI Overviews and AI Mode combine generative models with Google's search index, retrieval, and ranking systems. Both can synthesize information from multiple sources and present supporting links.

## AI Overviews vs. AI Mode

AI Overviews appear in standard search results when Google determines a generated answer is appropriate. AI Mode is a dedicated conversational search experience for complex questions and follow-up requests.

| Characteristic | AI Overviews | AI Mode |
| --- | --- | --- |
| Entry point | Standard Google Search results | AI Mode or a transition from an AI Overview |
| Activation | Automatic feature selection | User-initiated experience |
| Search context | The current search and its available context | The current request and conversation context |
| Response | A generated summary alongside other Search results | A generated response supporting further exploration |
| Sources | Ranked Search results and additional retrieved evidence | Related searches and other relevant information sources |

Both use customized Gemini models. Google announced AI Mode's ability to search across related subtopics in May 2025 and described carrying conversation context from an AI Overview into AI Mode for follow-up questions in May 2026.[^ai-mode][^follow-ups]

The Gemini app is a separate product with separate content-use controls. See [AI Search Retrieval & Indexing](../ai-search-retrieval-and-indexing/) for retrieval systems across providers.

## How Google decides when to show an AI Overview

Feature triggering and answer generation are separate operations.

Google's whole-page ranking system, Tangram, combines signals to select Search features. Paragraph 86 of the plaintiffs' May 2025 proposed findings of fact cites expert Gregory Durrett's testimony connecting Glue signals to Tangram's decision to display an AI Overview.[^remedies-proposed]

Glue records historical interactions with results and features. The testimony concerns feature triggering. Glue's role in selecting supporting links and the exact feature-selection formula remain unknown.

Google applies safety checks and a higher quality threshold for sensitive questions. It may withhold a response when reliable evidence is insufficient or an answer would violate applicable safety or Search policies.[^attribution]

AI Overview activation varies by query. Xu, Iqbal, and Montgomery collected 55,393 trending searches across 19 categories between March 13 and April 21, 2026. AI Overviews appeared for 13.7% of sampled searches overall and 64.7% of question-form queries.[^activation-study]

This trending-query sample leaves overall Google Search activation rates and the causal effect of question wording unknown.

Measure AI Overview prevalence for your audience's searches. See [Google Glue](../../how-google-search-works/whole-page-ranking/glue/) and [Whole-Page Ranking](../../how-google-search-works/whole-page-ranking/) for the underlying systems.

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

The diagram shows disclosed information flows. Execution order, model routing, and the timing of feature-selection and safety checks remain partly undisclosed.

### Ranked retrieval

Google supplies relevant snippets from the ranked web results as initial evidence for AI Overviews. Its search infrastructure makes topicality, freshness, and broader quality signals available to generative Search.[^attribution]

**FastSearch** is a lower-latency retrieval system. Finding 44 of the September 2025 remedies opinion describes FastSearch retrieving fewer documents and producing abbreviated ranked results using RankEmbed signals, trading result quality for speed.[^remedies-opinion]

The plaintiffs' proposed finding 85 describes an AI Overview architecture using FastSearch and MAGIT, a fine-tuned Gemini model, based on Durrett's testimony and cited Google exhibits.[^remedies-proposed] This describes the architecture presented during the 2025 trial. Current implementation and routing across all AI Overview and AI Mode requests remain unknown.

Visible organic results provide an incomplete view of generative retrieval. See [Google Retrieval](../../how-google-search-works/retrieval/) and [RankEmbed](../../how-google-search-works/retrieval/rankembed/).

### Query fan-out

Google can generate additional searches for different parts of a question. AI Mode can run related searches in parallel and combine their results.[^ai-mode][^attribution]

For example, someone researching acoustic panels for a restaurant might ask which materials work best with exposed concrete walls and high ceilings. Potential information needs include:

- Reverberation and absorption requirements for the room.
- Suitable panel materials and measured acoustic performance.
- Installation options for concrete surfaces and ceilings.
- Project costs and applicable safety requirements.

A page providing measured absorption coefficients could contribute evidence to the answer even if it ranks poorly for the full conversational question.

Google patent US12639300B2 describes generating and selecting related subqueries using criteria including relevance and diversity.[^fanout-patent] Its precise production use remains unverified.

Build resources around the questions and tasks behind a search. Use [Keyword Research](../../keyword-research/) and [Information Architecture](../../seo-fundamentals/information-architecture/) to choose resource boundaries. Treat hypothesized fan-out searches as research ideas. Actual executed queries require direct evidence.

### Grounding and corroboration

Grounding supplies external evidence to the model. Corroboration checks whether sources support statements in the response. Initially retrieved documents may inform the answer, while additional documents may provide stronger support for individual claims.

Google's patent US11886828B1 describes generating summaries from search results and identifying documents that support generated content. Google's AGREE research investigates training language models to ground their own statements and cite retrieved passages, including additional retrieval when needed.[^summary-patent][^agree]

These are possible mechanisms for grounding individual passages and claims. Current Search deployment of the specific algorithms remains unverified.

Make important facts understandable with their conditions, units, dates, and supporting evidence. A claim about an acoustic panel's performance should identify the tested configuration and measurement standard so a reader can interpret it correctly.

### Source selection and presentation

Google balances relevance, quality, source diversity, and presentation when selecting supporting links. Links can appear inline, in source cards, or in expandable groups.[^attribution]

A page can contribute evidence without receiving a prominent link. Several pages may support the same claim. Different sources may also be used for distinct parts of the answer.

RESONEO's October 2026 analysis of reconstructed Google schemas reports separate representations for passages, freshness, duplicate content, ranking constraints, and corroboration. Its reported identifiers include `PassageSignals`, `FreshnessSignals`, `DedupeSignals`, `MagiInputRankingConstraint`, and `CorroborationRankingSignals`.[^schemas]

Current activation, weights, and relationships between these reconstructed signals remain unverified. A freshness field alone establishes no universal recency bonus.

## Google can answer with several kinds of information

Generative Search can draw from web pages, data feeds, and the Knowledge Graph. Shopping and local searches can incorporate structured product and business information.

RESONEO's reconstruction distinguishes linked web sources from Knowledge Graph-derived information, user reviews, and shopping data in the reported `MagiSourceType` declarations. The published Knowledge Graph schemas also distinguish restrictions on Search grounding, non-Search grounding, and training. The provenance schema includes a `REQUIRES_CITATION` restriction.[^schemas] These structures represent different source and attribution roles.

A business recommendation may draw on products, location, offerings, reviews, and independent information. The official website is one possible source for these facts.

Keep business information accurate across relevant Google products and public sources. [Local SEO](../../local-seo/) covers business profiles, reviews, and business data. [Google Knowledge Graph](../../how-google-search-works/knowledge-graph/) covers entity information and its underlying mechanisms.

### Citations require verification

The 2026 Xu et al. study evaluated 98,020 individual claims extracted from AI Overviews and classified 11.0% as unsupported by the cited pages. Its source-quality and claim-fidelity assessments were largely independent. The results depend on the study's automated claim-evaluation methodology.[^activation-study]

Check whether attributed statements are accurate, supported by the linked page, and preserve important qualifications.

## How organic rankings relate to citations

Ahrefs' March 2, 2026 study of 863,000 keyword result pages and approximately four million AI Overview URLs measured where cited pages appeared in the standard organic results for the original search.[^rank-overlap]

| Organic position for the original query | Share of cited URLs |
| --- | ---: |
| Top 10 | 37.1% |
| 11 through 100 | 26.2% |
| Outside the top 100 | 36.7% |

Pages can receive citations without ranking on the first organic results page for the original query. Rankings for related searches and retrieval routes remain unknown. The earlier July 2025 study used a narrower citation extraction method, leaving the size of any subsequent change in Google's source selection uncertain.

In a study published September 2024, Rich Sanger and Authoritas examined 11,163 searches, including 2,358 with AI Overviews. Comparing citations against additional search result sets increased the observed overlap:[^related-query-study]

| Search result sets compared | Share of AI Overview links found |
| --- | ---: |
| Original query | 46.3% |
| Original and related queries | 60.4% |
| Original, related, and reformulated queries | 67.3% |

The researchers used Google's related-query suggestions and constructed their own reformulations. These results identify additional opportunities, with Google's actual fan-out unknown.

Use [SEO Strategy](../../seo-strategy/) to compete across relevant searches, including narrower queries your website can serve especially well.

### AI Mode and AI Overviews cite different sources

Ahrefs compared both experiences using September 2025 US data. Its citation analysis of 540,000 paired responses reported 13.7% URL overlap. A separate content comparison across 730,000 pairs found an average semantic similarity score of 0.86.[^surface-overlap]

Similar answers can cite different sources. These comparisons use single response generations; repeated observations may reveal a larger shared source pool.

Measure both surfaces separately where possible. A citation in one leaves inclusion in the other unconfirmed.

## Control eligibility and content use

Google requires indexed, snippet-eligible pages participating in its Search generative AI features for supporting-link eligibility.[^attribution]

Use [Indexability](../../technical-seo/indexability/), [Crawlability](../../technical-seo/crawlability/), and [Canonicalization](../../technical-seo/canonicalization/) to verify URL eligibility and content access.

### Search generative AI control

The separate Search generative AI control has been available worldwide since August 31, 2026. In Search Console, select **Settings > Search generative AI**.[^ai-control]

| Setting | Effect |
| --- | --- |
| Include | Allows eligible content and links to participate in the covered AI features. |
| Exclude | Prevents the site's crawled content from serving as grounding input and its links from appearing in the covered features. |
| Inherit | Applies the relevant parent property's setting unless overridden. |

The control covers AI Overviews, AI Mode, and generative Discover features. Exclusion preserves ordinary Search eligibility. Child properties can override inherited settings. Propagation may take several days.

Other websites can still inform answers about the subject or business. Separate product agreements and participation choices retain their own scope.

### Page-level and passage-level restrictions

Use Google's supported directives to manage individual resources and portions of content.[^robots-meta]

| Control | Documented effect |
| --- | --- |
| `noindex` | Excludes the resource from Google Search once processed. |
| `nosnippet` | Prevents text snippets and direct use of page content as input to AI Overviews and AI Mode. |
| `max-snippet:N` | Limits textual preview length and how much page content may be used directly in AI Search. A value of zero is equivalent to `nosnippet`. |
| `data-nosnippet` | Excludes specified text in supported HTML elements from snippet presentation, including applicable AI Search displays. |

Separately authorized content uses, including some structured data or licensed information, can have different rules. Keep pages crawlable so Google can process directives. Protect confidential content through authentication.

### Google-Extended

The `Google-Extended` robots.txt token controls applicable model-training uses and grounding in Google products outside Search. Google records this preference when its crawlers fetch a resource and applies it to downstream content uses.[^google-extended]

Use the Search Console control to manage AI Search participation. Blocking Google-Extended alone leaves the site eligible for AI Overviews and AI Mode.

## Measure visibility and traffic

Google's Search generative AI performance report combines AI Overviews and AI Mode. The December 1, 2026 update added clicks and CTR to impressions. Available breakdowns include page, country, date, device, and text-based or multimodal search type.[^performance-report][^reporting-update]

Search Console Insights is also introducing AI query groups. Impression share measures the proportion of generated responses within a query group that contain at least one link to the property. It uses five 20-percentage-point ranges. The December 1 announcement specifies groups exceeding 100 impressions, with rollout still in progress.[^reporting-update]

The report excludes the Gemini app and Search Labs experiments. Property-level aggregation can count several links to one property as one impression. AI data also contributes to overall Search performance, so report these overlapping totals separately.[^performance-report]

Combine reports with repeated observations of both experiences. A July 2026 RESONEO browser investigation reports that some previously observable grounding URLs disappeared from client payloads. Across 16 captures, it found no exposed fan-out subqueries.[^browser-research] Browser-visible sources represent an observable subset of the unknown server-side retrieval pool.

### Visibility and traffic can diverge

An answer can satisfy a search without generating a website visit.

Pew Research Center's July 2025 study examined browsing data from 900 US adults and 68,879 unique Google searches. Traditional-result clicks occurred on 8% of visits associated with an AI summary and 15% of visits without one. About 1% of visits with an AI summary included a click classified as an AI source click.[^pew-clicks]

The researchers reconstructed result pages after collecting browsing data and tracked up to three AI source URLs. Query differences and the time gap limit causal interpretation.

An August 2026 preregistered field experiment involving 1,100 participants estimated that assignment to an AI Mode-only experience reduced outbound click-through by 18.8 percentage points. Its estimated increase from removing AI Overviews and AI Mode was 8.8 percentage points among compliers, with only 51.1% of AI Overviews successfully hidden during the intervention. The preprint's short duration, desktop population, and intervention limits matter when interpreting these estimates.[^referral-experiment]

Track actual visits and qualified business outcomes alongside impressions. See [SEO Analytics & Measurement](../../seo-analytics/).

## Improve visibility in Google AI Search

Prioritize work in this order:

1. Verify Google indexing, snippet eligibility, and the effective Search generative AI control.
2. Inspect actual AI Overviews and AI Mode responses for commercially relevant questions.
3. Identify the facts, comparisons, and supporting resources required to answer those questions. Check existing pages for relevant gaps.
4. Publish useful evidence that supports specific claims and make it available in search-visible content. Improve traditional search competitiveness for the relevant information needs.
5. Check displayed links and factual attribution across repeated observations.
6. Compare Search Console visibility with website traffic and customer outcomes.

If an answer attributes an inaccurate statement to your page, check the original content for ambiguity or outdated information. Correct it and request a recrawl where appropriate. Google also provides feedback mechanisms below generated responses for incorrect attribution.[^attribution]

See [AI SEO](../) for cross-platform optimization and [AI Search Retrieval & Indexing](../ai-search-retrieval-and-indexing/) for discovery, crawling, extraction, and retrieval diagnostics.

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
