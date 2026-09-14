---
summary: "Historical inventory of research sources used for SEO ontology and public-content evidence decisions, with interpretation boundaries."
---

# Source Manifest

## 2026-08-22 planning and ontology research

- **Google Ads Keyword Planner via Search Console MCP** — US demand used directionally for root and second-level topic prioritization.
- **Google Search documentation** — used only during earlier evaluation of GitHub crawl/navigation architecture; explicitly excluded from the editorial evidence base for claims about how to rank.
- **Ahrefs SEO Guide** (`https://ahrefs.com/seo/`) — current high-level taxonomy spanning search engines, keyword research, SEO content, on-page, links, technical, local, and AI search.
- **Semrush SEO Blog** (`https://www.semrush.com/blog/category/seo/`) — supporting current taxonomy for keyword research, on-page, link building, local, technical, and general SEO.
- **Repository scaffold** — implementation truth for the public graph (`README.md` and topic directories).

Known conflicts: none. Keyword Planner estimates are directional and may contain seasonal spikes.

## 2026-08-22 editorial source policy (superseded)

Historical source policy retained for project history. It was superseded on 2026-08-25 by `wiki/pages/editorial-source-methodology.md`, which defines the current broader evidence methodology.

At the time, approved evidence sources were:

- Google DOJ trial exhibits, testimony, depositions, engineer interviews, and related court-released materials.
- Google Content Warehouse leak/source material.
- Reddit SEO posts/comments authored by `0_2_hero` or `Weblinkr`.
- Project synthesis, clearly distinguished from direct evidence.

Public Google SEO documentation is not an approved source for ranking-mechanism guidance.

## 2026-08-22 foundational search research

- **DOJ UPX0004** — internal Google "3 Pillars of Ranking" presentation: Body, Anchors, User-interactions.
- **DOJ PXR0356** — 2025 Hyung-Jin Kim interview: ABC signals, T* topicality, Q* quality, PageRank, index structure, query-time signals.
- **DOJ PXR0357** — 2025 Pandu Nayak interview: 100+ raw signals, query expansion/decomposition, Q*, Navboost, PageRank, Final IR, RankEmbed, Twiddlers.
- **Content Warehouse `AnchorsAnchor`** — anchor text, context, source quality, locality, PageRank weight, history metadata.
- **Content Warehouse `CompressedQualitySignals`** — Q*-related per-document/site signals including `siteAuthority`, authority/quality fields, and topic embeddings.
- **r/SEO: WebLinkr** — practitioner model of relevance, PageRank, topical authority, and deliberate link architecture.
- **r/SEO: 0_2_Hero** — practical page-targeting/internal-link questions and observations used as practitioner context.

Interpretation rule: court evidence supports system-level claims; Content Warehouse establishes fields and relationships but not current weights; Reddit remains practitioner evidence.


## 2026-08-22 root ontology lock review

Planning-only inputs used to challenge and name the root graph:

- **Google Ads Keyword Planner via Search Console MCP** — light US demand checks for root/category terminology including AI SEO/GEO, analytics/measurement, international SEO, link building/off-page SEO, and specialization terms. Volume was used as a naming/prioritization signal, not as an ontology rule.
- **Ahrefs SEO Guide** — current public learning taxonomy used as an external structural prior, including How Search Engines Work, SEO Basics, Keyword Research, SEO Content, On-Page SEO, Link Building, Technical SEO, Local SEO, and AI-search chapters.
- **Semrush current SEO/marketing taxonomy** — supporting structural prior across keyword research, on-page, link building, local, technical, ecommerce, analytics, and AI.
- **Search Engine Land SEO library** — supporting current structural prior for International SEO, Ecommerce SEO, AI SEO, GEO/AEO, and adjacent measurement topics.
- **General-model taxonomy prior** — unreasoned model output supplied by the user, used only as a candidate-generator for potentially missing domains such as International SEO and SEO Analytics & Measurement.

Decision: lock 13 initial authority roots; remove `seo-tools/` as a root; add `seo-analytics/` and `international-seo/`. External taxonomy sources above are planning aids and do not change the editorial evidence hierarchy for substantive ranking-mechanism claims.


## 2026-08-24 How Google Search Works Level 2 ontology

Primary evidence used to derive the child graph:

- **DOJ UPX0004 — Life of a Click / 3 Pillars of Ranking** — Body, Anchors, and User Interactions as ranking pillars.
- **DOJ PXR0356 — Hyung-Jin Kim interview** — ABC/T* topicality, Q* quality, PageRank, search-index structure, query-time signals, user-side data, Tangram/Tetris, and Knowledge Graph.
- **DOJ PXR0357 — Pandu Nayak interview** — 100+ raw signals, query expansion/decomposition, Final IR, Q*, Navboost, RankEmbed, PageRank, and Twiddlers.
- **DOJ closing deck / trial record** — distinct crawling, indexing, query-refinement, retrieval, ranking, and search-feature uses of user-side data; RankEmbed BERT retrieval evidence.
- **DOJ proposed findings** — retrieval-stage testimony and RankEmbedBERT candidate retrieval; Navboost/QBST as traditional ranking systems; RankBrain/DeepRank; Glue and Tangram/Tetris whole-page ranking.
- **Content Warehouse Navboost structures** — query/document counts, impressions, long clicks, locale/device segmentation, and related Navboost/Glue data structures.

Planning-only structural checks:

- **Current Google Search Central documentation** — crawling/indexing/serving stages and current named ranking systems, used to test taxonomy completeness rather than as evidence for undisclosed ranking weights.
- **Google Ads Keyword Planner** — light US demand checks for naming and prioritization only.
- **Current industry analyses** — used to challenge system boundaries and identify potentially missing internal entities; not treated as Google ground truth.

Initial decision: retain 13 plausible Level 2 candidates while drafting begins; create no folders until substantive landing-page content is ready. Second-pass drafting review later collapsed the current Level 2 ontology to seven durable boundaries: crawling, indexing, query understanding, retrieval, ranking, whole-page ranking, and Knowledge Graph.

## 2026-08-24 Google Crawling landing page

- **DOJ Closing Deck B-55** — Giannandrea testimony that user data can help a search engine choose crawl frequency.
- **Google Search Central How Search Works / JavaScript SEO** — documented URL discovery, crawl scheduling, Googlebot fetching, rendering, and link extraction behavior. Used for observable crawling mechanics, not undisclosed ranking claims.
- **Content Warehouse `RepositoryWebrefDocumentMetadata` / `WWWDocInfo`** — per-document crawl timestamps, robots state, document identifiers, and related metadata.

## 2026-08-24 Google Indexing landing page

- **DOJ PXR0356** — core organic index described as crawled titles/bodies in an inverted index; specialized indexes and query-time signal separation.
- **DOJ Closing Deck B-55** — plaintiff expert Douglas Oard testified that Google uses user-side behavior to train systems involved in deciding whether to keep future pages in the index.
- **Google Search Central How Search Works / Canonicalization** — documented processing, indexing, duplicate clustering, and canonical selection behavior. Used for observable indexing mechanics.
- **Content Warehouse `CompositeDoc` structures** — forwarding/extra duplicate relationships, alternate and localized variants, anchors, robots information, quality signals, and indexing metadata.

## 2026-08-24 Google Query Understanding and Retrieval landing pages

- **DOJ PXR0357** — internal query expansion/decomposition debugger; BM25-style historical ranking; RankBrain/DeepRank/RankEmbed transition; RankEmbed dual-encoder query/document embedding used in retrieval and ranking.
- **DOJ Plaintiffs' Proposed Findings of Fact** — RankEmbedBERT retrieval testimony; Navboost and QBST as traditional ranking/memorization systems; RankBrain/DeepRank deep-learning ranking context.
- **DOJ UPXD105** — training-data overview for Navboost, RankBrain, DeepRank, QBST, term weighting, and RankEmbedBERT.

## 2026-08-24 Google Ranking landing page

- **DOJ PXR0356** — ABC/topicality, Navboost, and Quality as high-level buckets composing Final IR; Q* and PageRank relationship; engineered-signal development.
- **DOJ PXR0357** — 100+ raw signals, top-level signal aggregation, Final IR, RankEmbed, Twiddlers, and the transition from BM25-style ranking toward learned signals.

## 2026-08-24 Google Knowledge Graph landing page

- **DOJ PXR0356** — Knowledge Graph is used beyond the visible SERP panel; Kim's relational-query example shows relationship/person information supplied to traditional search to improve results. Does not disclose retrieval/ranking routing or weights.
- **Google Knowledge Graph launch / product explanations** — public descriptions of entities, facts, attributes, relationships, source inputs, disambiguation, summaries, related entities, and knowledge panels. Used only for observable/product-described behavior, not undisclosed ranking mechanisms.

## 2026-08-24 Google Whole-Page Ranking landing page

- **DOJ PXR0356** — blue links and other Search features have their own ranking; Tangram/Tetris spans Search features; Kim said click/query logs could reveal when features are shown.
- **Pandu Nayak liability-trial testimony** — Search features receive scores distinct from web IR scores; Tangram, formerly Tetris, handles adding Search features using multiple inputs; Glue is one signal feeding Tangram.
- **DOJ Plaintiffs' Remedies Proposed Findings of Fact** — summarizes Tangram as determining ranking across SERP items; Glue extends interaction data to non-web SERP elements and affects Tangram output; separately documents AI Overview triggering as a concrete Tangram/Glue use case.

Interpretation boundary: evidence supports Tangram/Tetris as a distinct page-level ranking/organization system and Glue as one input. It does not disclose a complete execution sequence, full production formula, universal feature thresholds or placement rules, or individual signal weights.

## 2026-08-25 SEO Relevance landing page

- **DOJ UPX0197** — internal Google email defines relevance as determining whether a document and query are about the same thing; also discusses deep-learning relevance systems.
- **DOJ UPX0004** — Body, Anchors, and User Interactions as three ranking pillars.
- **DOJ PXR0356** — topicality/T* is query-dependent; Anchors, Body, and Clicks are described as fundamental signals and key topicality components.
- **DOJ PXR0357** — query expansion/decomposition, learned query-document representations, RankEmbed, and the transition from BM25-style ranking toward combined learned and traditional signals.
- **DOJ Plaintiffs' Proposed Findings / Nayak testimony** — retrieval is preliminary candidate selection before later ranking; RankEmbedBERT retrieves documents for subsequent scoring.
- **Content Warehouse `AnchorsAnchor`** — anchor words, surrounding context, source information, locality, and ranking-related metadata corroborate links as relevance/context evidence.

Interpretation boundary: relevance is treated as a query-resource relationship, not a universal page score. Literal terms remain important; learned representations and query transformation make keyword-only models incomplete. Raw CTR, keyword density, LSI-keyword formulas, topical-completeness claims, and rigid search-intent taxonomies are not presented as Google relevance mechanisms.

## 2026-08-26 SEO Authority landing page

- **DOJ PXR0356** — Q* is largely site-related; PageRank is tied to known-good-source distance and feeds Quality.
- **DOJ PXR0357** — PageRank remains an input to page-quality signals.
- **Content Warehouse `GDocumentBase.PagerankNS`** — production PageRank-NearestSeeds value.
- **Content Warehouse `CompressedQualitySignals`** — `siteAuthority`, Qstar-related page/site fields, and broader quality signals.
- **Content Warehouse `AnchorsAnchor`** — anchor context, source-quality data, and PageRank-related weighting.
- **Brin & Page PageRank research** — historical corroboration that PageRank is weighted link-graph authority evidence; not treated as the current production formula.

Interpretation boundary: authority is link-derived and source-level evidence of strength, distinct from Google's complete Quality/Q* system and from third-party authority metrics.

## 2026-08-26 SEO Information Architecture landing page

- **Google Search Central link guidance** — internal links support discovery, contextual interpretation, and site understanding.
- **Google ecommerce site-structure guidance** — link relationships are used to infer site structure and relative importance; URL structure alone does not define Google's site model.
- **Google canonicalization and breadcrumb documentation** — duplicate clustering/canonical representation and explicit hierarchical paths.
- **Content Warehouse `AnchorsAnchor` / `CompositeDoc`** — internal anchor, duplicate, variant, and document-relationship structures.
- **Brin & Page link-graph research** — foundational evidence that resource relationships are computationally meaningful.

Interpretation boundary: resource identity, hierarchy, consolidation, and semantic graph design are project synthesis grounded in documented search behavior. They are not presented as one disclosed Google ranking score.

## 2026-08-26 How Google Search Works Level 3 mechanism batch

- **Topicality/T*** — PXR0356, UPX0004, and `AnchorsAnchor`: query-dependent topicality with Anchors, Body, and Clicks as fundamental inputs.
- **Navboost** — PXR0356, PXR0357, DOJ findings/opinion, and Content Warehouse Navboost structures: historical query-document interaction aggregation, segmentation, and ranking role.
- **Quality/Q*** — PXR0356, PXR0357, `CompressedQualitySignals`, `QualityNsrPQData`, and `GDocumentBase`: largely query-independent quality, mixed page/site scope, and PageRank as one input.
- **RankEmbed** — PXR0357, DOJ proposed findings/remedies findings, and UPXD105: dual-encoder query-document representation used in retrieval and ranking, with RankEmbedBERT explicitly retrieving additional candidates.
- **Glue** — Nayak testimony, DOJ findings/remedies opinion, and PXR0356: broader SERP interaction data related to Navboost, input to Tangram, and disclosed participation in AI Overview triggering.

Interpretation boundary: these pages document named Google mechanisms only where evidence is strong enough for standalone treatment. Exact weights, thresholds, formulas, and undisclosed routing remain omitted.

## 2026-08-26 PageRank and Twiddlers depth review

- **PageRank** — PXR0356 and PXR0357 establish current PageRank use and its role as an input to Quality; Content Warehouse `GDocumentBase.PagerankNS` identifies PageRank-NearestSeeds as the production PageRank value; Brin/Page research provides the historical algorithm; Google patent US9165040B1 documents a compatible seed-distance mechanism without proving exact production equivalence.
- **Twiddlers** — PXR0357 directly establishes only that Twiddlers re-rank an already selected result set. PXR0356 and DOJ findings support surrounding ranking and whole-page boundaries but do not disclose Twiddler-specific mechanics. Decision: retain Twiddlers on the Ranking parent rather than create a standalone page.

## 2026-08-29 Twiddlers standalone page review

- **DOJ PXR0357 — 2025 Pandu Nayak interview** — independently establishes Twiddlers as re-ranking a set of already selected results, supporting their current architectural role without relying on leaked documentation.
- **Google Superroot Twiddler Quick Start Guide, updated 2018-01-26** — leaked internal documentation defines the Twiddler framework, predoc and lazy Twiddlers, `Boost` and `BoostAboveResult`, and the framework's isolation/reconciliation model. It states that the framework supported hundreds of Twiddlers and that more than 65 were active in production in WebMixer alone at that time.
- **Personalized User Model v. Google 2014 trial record** — Google document PTX-44, titled `Twiddler Catalog`, was admitted into evidence, independently corroborating historical use of multiple named Twiddlers.
- **Google Content Warehouse API reference** — contains internal references to Twiddler implementations and Twiddler code paths, providing additional structural corroboration. Content Warehouse establishes internal fields/components but does not by itself prove current activation.

Interpretation boundary: the evidence now supports a substantive `ranking/twiddlers/` page. Twiddlers are modeled as smaller specialized ranking components that operate on already selected results and can apply a boost to a document. Historical evidence directly supports many different Twiddlers; the repository does not assert a current active count. This supersedes the 2026-08-26 decision to keep Twiddlers only on the Ranking parent.

## 2026-09-01 Keyword Research Level 2 ontology

Primary and near-primary evidence:

- **Google Ads Help: [Use Keyword Planner](https://support.google.com/google-ads/answer/7337243) / [About Keyword Planner forecasts](https://support.google.com/google-ads/answer/3022575)** — Keyword Planner discovers keyword ideas and estimates search demand. Average monthly searches include close variants and depend on time range, geography, and Search Network settings. The Competition field measures advertiser competition, not organic ranking difficulty.
- **Google Trends Help: [FAQ about Google Trends data](https://support.google.com/trends/answer/4365533)** — Trends uses an anonymized, categorized, aggregated sample of searches, normalizes interest against total searches for the selected geography/time, scales values from 0–100, suppresses very low-volume terms, and includes statistical noise.
- **Google Trends Help: [Find related searches](https://support.google.com/trends/answer/4355000)** — top related searches are terms frequently searched with the entered term in the same session; rising searches expose terms with significant growth.
- **Google Trends Help: [Compare search terms and topics](https://support.google.com/trends/answer/17309543)** — distinguishes literal search-term analysis from broader topic aggregation.
- **Google Search Console Help: [Performance report query dimensions and data groupings](https://support.google.com/webmasters/answer/17011259)** — Search Console queries are observed search terms that led to the property; anonymized queries and some lower-priority rows are omitted.
- **Google Search Blog: [How Google Autocomplete predictions are generated](https://blog.google/products-and-platforms/products/search/how-google-autocomplete-predictions-work/)** — Autocomplete begins from real searches but is conditioned by language, location, freshness, and policy systems; predictions are not a direct popularity ranking.
- **Google Research: [A taxonomy of web search](https://research.google/pubs/a-taxonomy-of-web-search/) (Broder, 2002)** — historical informational, navigational, and transactional intent taxonomy.
- **Google Research: [Learning to Attend, Copy, and Generate for Session-Based Query Suggestion](https://research.google/pubs/learning-to-attend-copy-and-generate-for-session-based-query-suggestion/) (2017)** — users reformulate queries during sessions to articulate complex information needs.
- **Google Research: [Clustering Query Refinements by User Intent](https://research.google/pubs/clustering-query-refinements-by-user-intent/) (2010)** — query refinements can be clustered by likely underlying intent using session and click evidence.
- **Google Research: [Adapting to the shifting intent of search queries](https://research.google/pubs/adapting-to-the-shifting-intent-of-search-queries/) (2009)** — the intent associated with the same literal query can shift with events and time.
- **Google Research: [Toward Whole-session Relevance](https://research.google/pubs/toward-whole-session-relevance-exploring-intrinsic-diversity-in-web-search/) (2013)** — a significant fraction of queries participate in broader tasks spanning multiple queries or sessions.
- **DOJ [PXR0357: 2025 Pandu Nayak interview](https://www.justice.gov/atr/media/1398866/dl)** — internal Search debugger directly demonstrates query expansion/decomposition and interpretation beyond literal query strings.
- **DOJ [UPXD104](https://www.justice.gov/d9/2023-10/417254.pdf) / Nayak 2022 deposition testimony** — the same `Bank of America` query can imply stronger local/ATM intent on mobile and online-banking/research intent on desktop.

Planning and practitioner evidence:

- **Google Ads Keyword Planner via Search Console MCP** — US demand checks for candidate Keyword Research concepts and naming. Demand was used directionally, not as an ontology rule. The `keyword research` head term showed unusually large monthly spikes in the sampled 12-month history.
- **Ahrefs [Keyword Research](https://ahrefs.com/seo/keyword-research) / [Keyword Strategy](https://ahrefs.com/blog/keyword-strategy/) / [Keyword Clustering](https://ahrefs.com/blog/keyword-clustering/) / [SEO metrics](https://ahrefs.com/academy/how-to-use-ahrefs/ahrefs-seo-metrics/keyword-and-search-traffic)** — current practitioner workflow spanning discovery, traffic potential, business potential, intent, ranking difficulty, clustering, competitor evidence, and selection. Ahrefs documents its Keyword Difficulty metric as primarily backlink-based and recommends manual SERP review.
- **Semrush [2026 Keyword Research](https://www.semrush.com/blog/keyword-research/) / [Keyword Strategy Builder](https://www.semrush.com/kb/1058-keyword-strategy-builder) / [Keyword Difficulty](https://www.semrush.com/analytics/keywordoverview/)** — current practitioner workflow spanning discovery, search demand, trend, click potential, conversion potential, intent, competition, clustering, and prioritization. Semrush uses different generic and domain-specific difficulty models, corroborating that third-party difficulty scores are proprietary estimates.

Decision: use five direct Level 2 concepts under Keyword Research: `keyword-discovery`, `search-demand`, `search-intent`, `keyword-clustering`, and `keyword-selection`. Keep SERP analysis as a cross-cutting research method; keep keyword difficulty inside Keyword Selection; keep competitor research, seed terms, long-tail terms, and query modifiers inside Keyword Discovery; do not create a tool-specific branch. Query-to-URL mapping, resource overlap, and cannibalization remain primarily under Information Architecture. Keyword Research selection ranks search opportunities within a research set; SEO Strategy owns portfolio-level prioritization, sequencing, and resource allocation.

## 2026-09-02 Keyword Research deep-source second pass

The initial Keyword Research pass filtered patents and internal artifacts too aggressively based on apparent direct relevance. This second pass intentionally searched every preferred evidence family for direct or inferential value before rejecting it.

Additional primary and internal evidence:

- **DOJ Plaintiffs' Proposed Findings of Fact, paragraphs 978-1009** (`https://www.justice.gov/atr/media/1340251/dl`) — user-side data includes the query, ranked results, interactions, location, and device type. Google witness testimony defines tail queries as individually rare queries that collectively form a significant part of the query stream; head/tail status is relative to a search engine's query stream. The record also documents different mobile/desktop query mixes, location-specific intent, and fresh-query systems.
- **Google Content Warehouse `ResearchScienceSearchNavboostQueryInfo`** (`https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ResearchScienceSearchNavboostQueryInfo.html`) — internal structure containing query string, estimated impression count, query count, long-click count, and query-document long-click count. Establishes internal query-level measurement and interaction representations, not publisher-accessible volume metrics or current weights.
- **Google patent US8706750B2, Predictive query completion and predictive search results** (`https://patents.google.com/patent/US8706750B2/en`) — documents query suggestions based on query-log frequency, co-occurrence, stemming, and search history. Patent evidence establishes a documented mechanism, not current production use.
- **Google patent US20220245178A1 / US12554750B2, Predictive Generation of Search Suggestions** (`https://patents.google.com/patent/US20220245178A1/en`) — documents query suggestions using query logs, selected results, current location, and query popularity within geographic regions and time windows. Supports location- and time-sensitive discovery/demand inference without proving current Autocomplete implementation.
- **Google patent US8868548B2, Determining user intent from query patterns** (`https://patents.google.com/patent/US8868548B2/en`) — documents intent inference from query refinements, result interactions, session history, language, and location. Supports contextual and behavioral intent models without establishing current deployment.
- **Google patent US9582766B2, Clustering query refinements by inferred user intent** (`https://patents.google.com/patent/US9582766B2/en`) — models query-refinement clustering using query-to-query session relationships and query-to-clicked-document relationships to identify distinct information needs.
- **Search Quality Rater Guidelines** (`https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf`) — separates query interpretation from user intent, recognizes multiple possible intents for one interpretation, and instructs raters to consider locale and user location. Evaluation guidance only; not direct ranking-signal evidence.

Independent and practitioner corroboration:

- **Microsoft Research, Learning web search intent representations from massive web search logs** (`https://www.microsoft.com/en-us/research/blog/learning-web-search-intent-representations-from-massive-web-search-logs/`) — production Bing research uses shared clicked URLs and large-scale search logs to learn intent representations and specifically documents tail-query sparsity and unseen-query handling.
- **Microsoft Research, Inferring Query Intent from Reformulations and Clicks** (`https://www.microsoft.com/en-us/research/publication/inferring-query-intent-from-reformulations-and-clicks/`) — independent corroboration that reformulations and click behavior can reveal popular query meanings more completely than expert-only labeling.
- **Microsoft Research, Understanding Temporal Query Dynamics** (`https://www.microsoft.com/en-us/research/publication/understanding-temporal-query-dynamics/`) — shows query popularity, query-document relationships, and intent changing over time in search-log data.
- **Named-practitioner scan** — WebLinkr material reinforced intent-first targeting and preference for first-party Search Console observations over treating third-party estimates as ground truth. Used only as field context; it did not change the ontology.

Second-pass decision: retain the five Level 2 children. The additional evidence materially strengthens `search-demand`, `search-intent`, `keyword-discovery`, and `keyword-clustering`. Long-tail queries remain under Search Demand because the court record defines tail status through relative query frequency. Device, locale, location, and time remain cross-cutting context rather than a separate child. No Google evidence supports a universal publisher-side keyword opportunity score, so `keyword-selection` remains an explicitly practitioner decision layer.

## 2026-09-04 Keyword Discovery landing page

The Keyword Discovery research pass checked every preferred evidence family for direct or inferential value before the public child page was created.

- **DOJ and court-released Google evidence:** Plaintiffs' Proposed Findings of Fact establishes Google's unusually broad query stream, defines tail queries as individually rare but collectively significant, and documents fresh and context-sensitive query classes. PXR0357 independently demonstrates query expansion and decomposition inside Google's Search debugger. These sources support an open-ended discovery model while leaving Google's internal query processing under How Google Search Works.
- **Google internal technical artifacts:** `ResearchScienceSearchNavboostQueryInfo` stores query strings, counts, estimated impressions, long clicks, and query-document relationships. This establishes internal query-level behavioral representations without exposing a publisher discovery system or complete query universe.
- **Google patents:** `US8706750B2`, `US20220245178A1`, and related query-prediction patents describe candidate generation from query-log frequency, co-occurrence, search history, selected results, location, and regional popularity. Used as mechanism-level support only; current deployment is not inferred from patent publication.
- **Google Search engineer material:** Pandu Nayak's 2019 public explanation states that roughly 15% of daily searches are queries Google has not seen before and explains the difficulty users have expressing information needs. His court interview provides stronger internal evidence for expansion and decomposition.
- **Google-authored Search and IR research:** session-based query suggestion and related-query research show users reformulating searches and query relationships emerging from sessions, clicks, and shared documents. This supports behavioral and contextual expansion alongside lexical variation.
- **Search Quality Rater Guidelines:** reviewed for discovery implications. Locale and query interpretation guidance reinforces contextual analysis already owned by Search Intent and did not change the Keyword Discovery ontology.
- **Public Google technical implementations and documentation:** Search Console exposes exact observed queries with privacy and row limitations; current Insights can group similar queries; Autocomplete exposes context-conditioned predictions; Trends exposes related and rising searches; Keyword Planner generates ideas from keyword, URL, and website seeds. These sources directly establish the different selection biases of publisher-visible discovery surfaces.
- **High-quality independent research:** Microsoft query-suggestion research corroborates reformulation graphs, click relationships, long-tail sparsity, and the difficulty of generating useful candidates for rare queries.
- **Named practitioner and current field evidence:** Austin Serb's Bespoke case study documents competitor search-term analysis and reverse-engineering of successful competitor content as discovery inputs. WebLinkr material was reviewed but contributed more to targeting and measurement than candidate generation. Ahrefs and Semrush were used for current practitioner workflows and tool boundaries.

Directional US Keyword Planner checks found `competitor keyword research` at about 1,900 average monthly searches, `find competitor keywords` at about 720, and lower demand for exact terms such as `seed keywords`, `keyword ideas`, `question keywords`, and `keyword discovery`. Demand supports competitor research as an important method but does not override the ontology boundary.

Decision: publish `keyword-research/keyword-discovery/` as a substantive Level 2 landing page with no Level 3 children. Model discovery as candidate generation plus provenance preservation. Search Console, Google query surfaces, competitor footprints, audience language, third-party databases, and AI-assisted expansion contribute different candidate evidence. Search Demand measures magnitude; Search Intent interprets need; Keyword Clustering groups candidates; Keyword Selection evaluates opportunity; Information Architecture owns resource decisions.

## 2026-09-04 Search Demand landing page

The Search Demand research pass checked every preferred evidence family before the public child page was created.

- **DOJ and court-released Google evidence:** Plaintiffs' Proposed Findings of Fact records Google witness testimony defining tail queries as individually rare but collectively significant and relative to the size and composition of a search engine's query stream. The record separately discusses fresh queries, location-specific queries, mobile/desktop query differences, and the value of fresh user-side data. This directly supports demand as a distribution with temporal and contextual dimensions.
- **Google internal technical artifacts:** `ResearchScienceSearchNavboostQueryInfo` contains query strings, query counts, estimated impression counts, long-click counts, and query-document counts. It establishes internal query-level count and interaction representations without exposing publisher-accessible Google query totals or metric equivalence.
- **Google patents:** Google-assigned `US8515975B1` describes query popularity over time and geography, including significant increases in popularity and query-share measures by region. Used as mechanism-level support only; patent publication does not establish current deployment.
- **Google Search engineer material:** Google Trends engineering material and public Search explanations were reviewed for how Google treats fresh and aggregate search behavior. They reinforce time-sensitive and aggregate query analysis without exposing a publisher-side absolute-demand dataset.
- **Google-authored Search and IR research:** Google's influenza-trends research demonstrates that relative query frequency can be analyzed over time and region and correlate with changing real-world activity. This supports the usefulness of temporal and geographic demand shape without turning Trends values into absolute counts.
- **Search Quality Rater Guidelines:** reviewed for demand-specific mechanisms. The guidelines provide query interpretation and locale evaluation concepts but no publisher-facing demand measurement model, so they did not change the Search Demand ontology.
- **Public Google technical implementations and documentation:** Keyword Planner historical metrics define approximate average monthly searches over keywords and close variants under selected time/geography/network settings; Google Trends defines sampled, normalized relative interest with low-volume and noise limits; Search Console exposes site-observed query impressions/clicks with privacy and row limits. Google Ads API documentation also establishes close-variant deduplication/grouping in historical metrics.
- **High-quality independent research:** Microsoft work on temporal query dynamics and seasonal-query detection independently corroborates stable, seasonal, spiking, and changing query-frequency patterns across time.
- **Named practitioner and current field evidence:** named-practitioner material was checked but did not add a stronger demand-measurement model than the primary evidence. Current Ahrefs and Semrush methodology was used as field corroboration for treating search volume as an estimate, preserving monthly history, and separating relative Trends interest from absolute search volume.

Directional US Keyword Planner naming checks found approximately 2,900 average monthly searches for `search trends`, 1,600 for `long tail keywords`, 1,000 for `keyword search volume`, 590 for `search volume`, and 40 for `search demand`. The demand supports making search volume highly visible on the page but does not override the ontology: volume measures magnitude, while Search Demand owns magnitude, distribution, time, geography, query scope, and uncertainty.

Decision: publish `keyword-research/search-demand/` as a substantive Level 2 landing page with no Level 3 children. Treat `search-volume` as the strongest subordinate concept, long-tail queries as a frequency-distribution concept, seasonality/trends as temporal dimensions, and Google Trends/Keyword Planner/Search Console as measurement sources. Demand ends at a demand profile; traffic potential and business value remain inside Keyword Selection.

## 2026-09-04 Search Intent landing page

The Search Intent research pass checked every preferred evidence family before the public child page was created.

- **DOJ and court-released Google evidence:** UPXD104 records Pandu Nayak's testimony that the same `Bank of America` query carries stronger local/ATM intent on mobile and stronger online-banking/research intent on desktop. PXR0357 separately demonstrates Google's internal expansion and decomposition of queries. This directly supports context-sensitive intent while keeping Google's internal transformations under Query Understanding.
- **Google internal technical artifacts:** Content Warehouse `KnowledgeAnswersIntentQuery` schemas expose structured intent-query tokens, arguments, provenance, location and contextual signals, previous-task references, and semantic markers including commands and question types. These schemas establish explicit intent representations inside Knowledge Answers/semantic-parsing systems, not a universal four-class web-ranking taxonomy or direct ranking signal.
- **Google patents:** Google-assigned `US8868548B2` describes inferring intent from query refinements across sessions and using result interactions, language, location, and history. Used as mechanism-level support only; patent publication does not establish current production use or weight.
- **Google Search engineer material:** Pandu Nayak's public Search explanations emphasize the difficulty users have expressing needs and Google's use of language-understanding systems to infer meaning beyond literal word matching. Court testimony provides the stronger device/context example used in the public page.
- **Google-authored Search and IR research:** work on intent-based query-refinement clustering, shifting query intent, and whole-session relevance establishes that intent can be ambiguous, behavioral, temporal, and part of broader multi-query tasks. Broder's historical taxonomy is retained as a useful research prior, not a current Google production taxonomy.
- **Search Quality Rater Guidelines:** the guidelines separate query interpretation from user intent, use Know/Do/Website/Visit-in-person categories, recognize one or more intents, and instruct raters to consider locale, user location, and changing query meaning over time. Evaluation guidance only; not direct ranking-signal evidence.
- **Public Google technical implementations and documentation:** current result pages and Search features were reviewed as observable evidence of how Google resolves a query at a point in time. No public Google implementation exposes a publisher-facing universal intent score, so SERP composition is treated as observational evidence rather than ground truth about every user's need.
- **High-quality independent research:** Microsoft work using reformulations, clicks, shared URLs, sessions, and intent representations independently corroborates ambiguity and behavioral intent inference and shows that expert-only labels can miss popular user meanings.
- **Named practitioner and current field evidence:** named-practitioner material was checked but did not add a stronger general intent model than the primary evidence. Current Ahrefs and Semrush methods were used as field corroboration for the four common practitioner labels, mixed intent, SERP analysis, and automated classification limits. Semrush documents using SERP features, intent words, and branded status; Ahrefs allows multiple intent classifications based on SERP evidence.

Directional US Keyword Planner checks found approximately 480 average monthly searches for `search intent`, 320 for `keyword intent`, 170 for `search intent optimization`, 140 for `informational keywords`, 110 for `transactional keywords`, and 110 for `user intent seo`. Exact terms for individual intent categories were substantially smaller. Demand supports one comprehensive Search Intent page rather than separate intent-type children.

Decision: publish `keyword-research/search-intent/` as a substantive Level 2 landing page with no Level 3 children. Model intent as an evidence-backed profile containing interpretation, task, primary/secondary needs, context, SERP/behavioral evidence, and confidence. Treat informational/navigational/commercial/transactional as practitioner tags; Google's rater categories and internal semantic representations are separate systems with different purposes. Search Intent interprets need; Query Understanding owns Google's transformations; Relevance owns query-resource correspondence; Clustering and Information Architecture own grouping and resource decisions.

## 2026-09-04 Keyword Clustering landing page

The Keyword Clustering research pass checked every preferred evidence family before the public child page was created.

- **DOJ and court-released Google evidence:** PXR0357 was reviewed for query-relationship evidence. It directly establishes query expansion/decomposition and broader non-literal query processing, but does not disclose a publisher-style keyword-clustering system or universal grouping threshold. Used as supporting boundary evidence only.
- **Google internal technical artifacts:** `ResearchScienceSearchNavboostQueryInfo` exposes query counts, long-click counts, and query-document counts. These structures establish internal query-specific and query-document relationships without disclosing clustering rules, weights, or a content-mapping system.
- **Google patents:** Google-assigned `US9582766B2` describes clustering query refinements using a graph of query transitions, co-occurring queries, and clicked documents to identify clusters likely to represent distinct information needs. Used as mechanism-level support only; patent publication does not establish current production use.
- **Google Search engineer/researcher material:** Google researchers Jayant Madhavan and Alon Halevy publicly explained the query-refinement clustering work, emphasizing ambiguity, query-session logs, clicked-document logs, and the benefit of combining multiple evidence types. No separate current Search-engineer disclosure of a publisher-side clustering threshold was found.
- **Google-authored Search and IR research:** `Clustering Query Refinements by User Intent` directly demonstrates combining session and click evidence to group related queries by likely underlying intent and documents failure modes of single-signal approaches.
- **Search Quality Rater Guidelines:** reviewed for clustering implications. The guidelines recognize multiple interpretations and multiple likely intents for one query and caution against inferring meaning solely from top results. This supports ambiguity handling but does not define a clustering mechanism.
- **Public Google technical implementations and documentation:** Search Console Insights currently groups similar queries for properties with sufficient data while preserving individual queries in the Performance report. Google does not publish the grouping algorithm, so this is used as evidence that query-level and grouped representations are distinct analytical views.
- **High-quality independent research:** Microsoft work on reformulations, clicks, shared URLs, and intent representations independently corroborates behavioral grouping and shows that click/reformulation signals can recover user-centric meanings missed by surface language alone.
- **Named practitioner and current field evidence:** Austin Serb material was reviewed and supports intent-mapped/content-cluster practice but did not add a stronger general clustering mechanism. Current Ahrefs and Semrush methods were used as practitioner evidence for SERP-overlap, semantic, intent, manual, and automated clustering and as evidence that tools apply proprietary grouping rules.

Directional US Keyword Planner checks found approximately 720 average monthly searches for `keyword cluster tool`, 480 for `keyword clustering`, 210 for `keyword mapping`, 170 for `keyword grouping`, 70 for `topic clustering`, and 50 for `semantic keyword clustering`. Demand supports `keyword clustering` as the durable page name while keeping tool, semantic, SERP, and mapping concepts subordinate or in neighboring ontology domains.

Decision: publish `keyword-research/keyword-clustering/` as a substantive Level 2 landing page with no Level 3 children. Model clustering as evidence-backed query grouping using lexical/semantic similarity, intent, SERP overlap, behavioral relationships, learned representations, and manual judgment. Preserve ambiguity and confidence. A cluster does not automatically imply one page; Information Architecture owns resource identity and mapping.

## 2026-09-04 Keyword Selection landing page

The Keyword Selection research pass checked every preferred evidence family before the public child page was created.

- **DOJ and court-released Google evidence:** PXR0357 describes more than 100 raw ranking signals, top-level signal aggregation, Q*, Navboost, RankEmbed, PageRank, and an explicit position-bias problem in early click-based measures. This supports the conclusion that publisher ranking feasibility is multidimensional and that raw clicks cannot be treated as an unbiased opportunity metric. It does not expose a publisher-side keyword selection formula.
- **Google internal technical artifacts:** `CompressedQualitySignals` exposes multiple page/site quality fields including `siteAuthority`, Q*-related fields, page-quality data, authority promotion/demotion fields, and topic embeddings; `ResearchScienceSearchNavboostQueryInfo` exposes query counts, impressions, long clicks, and query-document counts. These structures establish multiple underlying evidence dimensions without revealing current weights or a keyword opportunity score.
- **Google patents:** `US8938463B1`, `US8661029B1`, and related click-feedback patents were reviewed for selection implications. They model presentation and position bias in user clicks and support treating CTR/click data as context-dependent evidence. Patent publication does not establish current deployment and none supplies a publisher keyword-selection model.
- **Google Search engineer material:** Pandu Nayak's court-released engineer interview was the strongest useful engineer evidence for this pass. Public Search engineer material was also searched but did not surface a publisher-side opportunity framework. The useful conclusion is the complexity and query dependence of ranking, not a direct selection score.
- **Google-authored Search and IR research:** work on relevance versus examination, position bias, click debiasing, and SERP satisfaction shows that clicks depend on result examination, position, perceived relevance, snippets, layout, and direct-on-SERP utility. This materially strengthens the separation between search demand and organic click opportunity.
- **Search Quality Rater Guidelines:** Needs Met guidance was reviewed as evidence about satisfying query intent, ambiguity, and user need. It supports relevance/intent fit as a selection gate but remains evaluation guidance rather than a ranking signal or keyword-selection formula.
- **Public Google technical implementations and documentation:** Keyword Planner provides advertising-oriented demand and forecast metrics; its Competition metric is advertiser competition. Search Console provides observed impressions, clicks, CTR, position, queries, pages, countries, devices, and search appearances for a site's existing visibility. These are useful selection inputs with different populations and limitations.
- **High-quality independent studies and experiments:** SISTRIX CTR research across large SERP datasets shows materially different organic click curves across result layouts and features. Used to corroborate that search volume is not equivalent to organic traffic opportunity.
- **Named practitioner and current field evidence:** Austin Serb's Bespoke case study documents selecting high-value competitor keyword opportunities inside a conversion-focused program and evaluating results through traffic, bookings, conversion, and revenue outcomes. WebLinkr/community material was searched for additional selection models but did not provide stronger evidence than the primary and named field sources. Ahrefs and Semrush were used as current practitioner methodology for traffic potential, business/conversion potential, generic and personalized keyword difficulty, and multi-factor selection.

Directional US Keyword Planner checks found approximately 1,000 average monthly searches for `keyword competition`, 480 for `best keywords for seo`, 390 for `keyword difficulty`, 210 for `choose keywords for seo`, 170 for `how to choose keywords`, 170 for `keyword opportunity`, 170 for `low competition keywords`, 110 for `buyer intent keywords`, and 70 for `keyword selection`. Exact terms such as `keyword prioritization`, `traffic potential seo`, and `business potential keywords` had very low or no measurable demand. Demand informs terminology but does not justify splitting the selection model into metric-specific children.

Decision: publish `keyword-research/keyword-selection/` as a substantive Level 2 landing page with no Level 3 children. Use relevance and intent fit as early gates, then evaluate demand, click/traffic opportunity, site-relative feasibility, business value, and evidence confidence. Allow pursue, reject, and defer outcomes. Treat third-party difficulty/opportunity scores as proxies, keep resource mapping with Information Architecture, and keep portfolio sequencing and resource allocation with SEO Strategy.

## 2026-09-03 Keyword Research root landing page

The public `keyword-research/README.md` synthesizes the completed ontology research into a standalone explanation of the practitioner workflow: discovery, demand analysis, intent inference, clustering, and opportunity selection.

Evidence carried into the root page:

- **Google Keyword Planner documentation:** average monthly searches, close-variant aggregation, geographic/time settings, and advertiser Competition boundaries.
- **Google Trends documentation:** sampled and normalized relative interest, temporal/geographic analysis, and related searches.
- **Google Search Console documentation:** property-specific query impressions/clicks, anonymized-query omission, and row truncation.
- **DOJ PXR0357 and Plaintiffs' Proposed Findings of Fact:** contextual query interpretation, query expansion/decomposition, long-tail query distribution, device/location differences, and query-stream evidence.
- **Content Warehouse `ResearchScienceSearchNavboostQueryInfo`:** query-level count, impression, long-click, and query-document interaction structures.
- **Google research and patents on query suggestions, intent inference, and query-refinement clustering:** behavioral, session, click, language, location, and temporal relationships used as mechanism-level support without asserting current patent deployment.
- **Ahrefs and Semrush methodology:** practitioner evidence for multi-dimensional opportunity selection and the proprietary nature of third-party difficulty models.

Interpretation boundary: the root page explains the search-opportunity decision system. Query-to-URL mapping and resource identity remain with Information Architecture; page execution remains with On-Page SEO and SEO Content; portfolio prioritization remains with SEO Strategy; longitudinal performance remains with SEO Analytics. No child directories were created during the root-page pass.

## 2026-09-04 Technical SEO Level 2 ontology

The Technical SEO root pass deliberately checked every preferred evidence family before settling the Level 2 model.

- **DOJ and court-released Google evidence:** trial material on crawling and indexing establishes that web-scale crawling consumes publisher resources, publishers can control crawler access, and crawl/index quality depends on large-scale Search data. PXR0357 and related Search evidence were reviewed for technical boundaries but do not expose a publisher-side Technical SEO scoring system.
- **Google internal technical artifacts:** Content Warehouse `CompositeDoc` and `IndexingDocjoinerDataVersion` structures expose duplicate/forwarding relationships, robots information, canonical URL annotations, sitemap signals, mobile/page-speed data, JavaScript information, smartphone classification, rich-snippet data, and broader indexing metadata. These structures establish internal technical representations without proving individual weights or current causal importance.
- **Google patents:** Google-assigned sitemap and crawler-scheduling patents including `US7769742B1` and `US9355177B2` describe URL discovery, sitemap information, crawl scheduling, document-change signals, and crawl-resource constraints. Used as mechanism-level support only; patent publication does not establish current deployment.
- **Google Search engineer material:** Martin Splitt's JavaScript SEO and evergreen Googlebot material establishes rendering as a distinct technical layer; John Mueller's canonical guidance reinforces publisher canonical suggestions versus Google-selected canonicals; Gary Illyes' faceted-navigation/crawling material reinforces URL-space and crawl-efficiency problems.
- **Google-authored Search and IR research:** Google research on web crawling, crawler stability, incremental indexing, deep-web crawling, structured-data extraction, and Dataset Search corroborates crawling/indexing and machine-readable structured data as independently coherent technical systems.
- **Search Quality Rater Guidelines:** deliberately reviewed for Technical SEO relevance. The guidelines primarily evaluate page quality and needs satisfaction and do not define publisher crawlability, indexability, canonicalization, rendering, sitemap, HTTP, structured-data, or Core Web Vitals implementation. They did not change the Technical SEO ontology.
- **Public Google technical implementations and documentation:** current Search technical requirements and crawling/indexing documentation explicitly separate crawler access, successful HTTP responses, indexable content, robots controls, sitemaps, canonicalization, redirects/status codes, mobile indexing, JavaScript rendering, structured data, and Core Web Vitals/page experience. This was the strongest direct source family for publisher-side ownership boundaries.
- **High-quality independent studies:** the 2025 HTTP Archive Web Almanac SEO chapter independently treats crawlability/indexability, canonicalization, structured data, and Core Web Vitals as distinct measurable implementation layers across millions of sites. Historical JavaScript rendering experiments were reviewed as corroboration but current Google documentation was given greater weight.
- **Named practitioner and current field evidence:** Patrick Stox's current Technical SEO and JavaScript SEO material, Aleyda Solis' technical audit framework, and Jamie Indigo's rendering work independently reinforce crawl/index controls, canonicalization, redirects, JavaScript rendering, structured data, performance, migrations, and faceted navigation as the main practitioner implementation areas. Austin Serb, WebLinkr, and 0_2_Hero were also searched but did not add a stronger general Technical SEO ontology for this pass.

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `core web vitals`, 1,600 for `technical seo`, 1,600 for `xml sitemap`, 1,300 for `technical seo audit`, 880 for `canonical tags`, 720 for `javascript seo`, 720 for `redirects seo`, 590 for `mobile seo`, 480 for `canonicalization seo`, 480 for `indexability`, 320 for `structured data seo`, 320 for `schema markup seo`, 260 for `robots txt seo`, 210 for `crawlability`, 170 for `crawl budget`, and 140 for `faceted navigation seo`. Demand informed naming and depth only.

Decision: use seven Level 2 concepts under Technical SEO: `crawlability`, `indexability`, `canonicalization`, `redirects-and-status-codes`, `javascript-seo`, `structured-data`, and `web-performance`. Keep XML sitemaps, robots.txt, crawl budget, faceted navigation, log analysis, audits, and migrations subordinate or cross-cutting. Keep hreflang primarily under International SEO and conceptual site architecture under Information Architecture. No public Technical SEO child directories were created during this ontology pass.

## 2026-09-06 Indexability landing page

The Indexability research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** PXR0356, printed page 3, describes the organic Search index as crawled titles and bodies and separately describes query-time information. It supports the boundary between stored index content and later Search decisions but supplies no publisher-side `noindex` contract.
- **Google internal technical artifacts:** Content Warehouse `WWWDocInfo` separately records `isRoboted`, `seenNoindex`, crawl time, and serving directives. `CompositeDoc` separately records duplicate/forwarding relationships and robots information. These structures support treating crawl access, index directives, and duplicate handling as distinct states without establishing current weights or decision rules.
- **Google patents:** Google-assigned `US7984054B2` describes duplicate-document processing and representative selection in a crawler/index system. It supports keeping representative selection with Canonicalization/Google Indexing. Targeted searches did not surface a stronger Google-assigned patent for current publisher `noindex` semantics; no deployment claim was inferred.
- **Google Search engineer material:** Gary Illyes' 2019 robots.txt explanation distinguishes supported `noindex`, password protection, URL removal, and crawl blocking. November 2022 office-hours guidance states that many intentionally `noindex` pages do not by themselves create unintended crawling or indexing behavior. Current technical documentation governs implementation details.
- **Google-authored Search and IR research:** Google's Percolator paper documents a deployed system used to create the Google web search index through incremental processing. Indexing and near-duplicate research were reviewed as system-boundary evidence, not publisher control documentation.
- **Search Quality Rater Guidelines:** deliberately rechecked for Indexability. The guidelines supply evaluation concepts rather than publisher indexing controls and did not change the page.
- **Public Google technical implementations and documentation:** current technical requirements, `noindex`, robots meta/X-Robots-Tag, indexable file types, mobile-first indexing, URL Inspection, Page Indexing, removals, robots.txt, and Indexing API documentation establish the public behavior used on the landing page.
- **High-quality independent studies:** the 2025 HTTP Archive SEO chapter independently separates crawlability from indexability and measures robots-directive implementation. Adoption rates were not treated as causal indexing or ranking evidence.
- **Named practitioner and current field evidence:** Patrick Stox's `Indexed, though blocked by robots.txt` troubleshooting flow corroborates the crawl-block/`noindex`/canonicalization distinction. Targeted searches for Austin Serb, WebLinkr, 0_2_hero, and Joey Hopkins did not surface stronger attributable Indexability evidence for this pass.

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `page indexing`, 590 for `noindex`, 480 for `indexability`, 320 for `indexing seo`, 320 for `noindex tag`, 320 for `x robots tag`, 260 for `google indexing api`, 210 for `robots meta tag`, and 10 for `indexifembedded`.

Decision: publish `technical-seo/indexability/` as a substantive Level 2 landing page with no Level 3 children. Treat `noindex`, robots directives, indexing diagnostics, removals, and Indexing API limitations as subordinate mechanisms or workflows. Indexability ends at publisher-side eligibility and directives; Google's selective inclusion, duplicate clustering, and canonical selection remain with their existing owners.

## 2026-09-06 Canonicalization landing page

The Canonicalization research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** the September 2, 2025 remedies opinion describes Search Index data containing DocIDs plus notation for duplicates and concludes that duplicate information helps competitors identify and crawl useful pages more efficiently. This establishes duplicate relationships as explicit Search Index data without exposing current publisher canonical signal weights.
- **Google internal technical artifacts:** Content Warehouse `CompositeDoc`, `CompositeDocExtraDup`, and `CompositeDocForwardingDup` expose forwarding duplicates, extra duplicates, alternate names, localized alternate names, and canonical-relative duplicate structures. These schemas establish internal duplicate/canonical relationships without proving current selection precedence or weights.
- **Google patents:** Google-assigned `US8868559B2` describes content-fingerprint duplicate grouping and representative-document selection. It is historical mechanism evidence; publication does not establish the current production canonicalization algorithm.
- **Google Search engineer material:** John Mueller's 2019 canonical URL guidance directs publishers to URL Inspection for Google-selected canonical diagnosis. November 2022 office-hours guidance describes canonicalization as a multi-signal process using redirects, sitemaps, internal links, external links, and other inputs. Current Search documentation remains the implementation authority.
- **Google-authored Search and IR research:** Google's 2007 `Detecting near-duplicates for web crawling` research was reviewed as evidence that near-duplicate detection is an information-retrieval and crawling problem. It does not establish current Search deployment or publisher signal weighting.
- **Search Quality Rater Guidelines:** deliberately checked for Canonicalization. Duplicate-result evaluation exists in the rater framework, but it supplies no publisher canonical-tag contract or production canonical-selection mechanism and did not change the page.
- **Public Google technical implementations and documentation:** current canonicalization, duplicate-URL consolidation, troubleshooting, URL Inspection, JavaScript, site-move, and related guidance establishes the public behavior used on the landing page. Google currently describes redirects and `rel="canonical"` as strong signals, sitemap inclusion as weak, and canonical preferences as non-binding.
- **High-quality independent studies:** the 2025 HTTP Archive SEO chapter independently measures HTML/HTTP canonical implementation and raw-versus-rendered canonical mismatches. Prevalence data was treated as observational implementation evidence, not ranking or canonical-selection causality.
- **Named practitioner and current field evidence:** Patrick Stox's current Ahrefs canonicalization and troubleshooting material reinforces signal alignment and raw/rendered diagnostic checks. Practitioner material was used as field evidence rather than Google ground truth.

Directional US Keyword Planner checks found approximately 1,900 average monthly searches for `canonicalization`, 1,600 for `canonical url`, 880 for `canonical tags`, 480 each for `canonical tag seo`, `canonical url seo`, and `canonicalization seo`, 320 for `rel canonical`, 260 for `duplicate content seo`, 40 for `self referencing canonical`, and 10 for `cross domain canonical`.

Decision: publish `technical-seo/canonicalization/` as a substantive Level 2 landing page with no Level 3 children. Treat canonical tags, HTTP canonicals, signal alignment, cross-domain cases, JavaScript canonical output, and diagnostics as subordinate mechanisms or scenarios. Information Architecture owns resource identity; Google Indexing owns duplicate clustering and final canonical selection.

## 2026-09-07 Redirects and Status Codes landing page

The Redirects and Status Codes research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** targeted searches of the Search antitrust record did not surface a useful publisher HTTP-status or redirect implementation contract. Existing court evidence reinforces crawl/index system boundaries but adds no stronger response-code semantics than current technical documentation.
- **Google internal technical artifacts:** Content Warehouse `HtmlrenderWebkitHeadlessProtoRedirectEvent` represents redirect events caused by HTTP redirects, scripts, refresh headers, and other client navigation. `IndexingConverterRedirectChain`, `IndexingConverterRawRedirectInfo`, and related structures establish explicit redirect representation without proving current signal weights or ranking effects.
- **Google patents:** Google-assigned `US7627613B1` distinguishes permanent and temporary redirects in a crawler/index architecture and stores permanent redirect relationships differently from temporary redirects. The patent is historical mechanism evidence; current documentation governs publisher recommendations.
- **Google Search engineer material:** Gary Illyes' 2023 crawl-rate guidance explicitly advises against `403`/`404` for rate limiting and recommends temporary server-error responses such as `500`, `503`, or `429` when overloaded.
- **Google-authored Search and IR research:** Google's `Web Crawling` survey was reviewed for HTTP fetching, failures, crawler behavior, and system context. It does not define the current publisher response contract.
- **Search Quality Rater Guidelines:** the source family was deliberately searched for redirect and HTTP-status implementation evidence. No useful publisher protocol or production mechanism was found, so it did not determine technical recommendations.
- **Public Google technical implementations and documentation:** current HTTP-status guidance, redirect documentation, site-move guidance, 404 guidance, Page Indexing reasons, and URL Inspection establish the public behavior used on the landing page. Google currently distinguishes permanent and temporary redirect signals, treats `404` and `410` equivalently for Search, treats `429` as a server error, and documents server-error crawl slowdowns.
- **High-quality independent studies:** the 2025 HTTP Archive Web Almanac was reviewed for response-code and redirect implementation context. Its prevalence observations were not treated as ranking or indexing causality.
- **Named practitioner and current field evidence:** Patrick Stox's Ahrefs redirect guide reinforces current field practice around permanent and temporary redirects, chains, loops, redirect debugging, and client-side fallbacks. Practitioner conclusions remain subordinate to Google's technical contract.

Directional US Keyword Planner checks found approximately 720 average monthly searches for `redirects seo` and `url redirect seo`, 320 for `301 redirect seo`, 320 for `site migration seo`, 260 for `soft 404`, 210 for `redirect loop`, 110 for `redirect chain`, 40 each for `302 redirect seo` and `404 seo`, and around 10 for `410 seo`, `503 seo`, `http status codes seo`, `permanent redirect seo`, and `temporary redirect seo`.

Decision: publish `technical-seo/redirects-and-status-codes/` as a substantive Level 2 landing page with no Level 3 children. Treat redirect types, error families, soft 404s, chains/loops, migrations, and response diagnostics as mechanisms or workflows within one URL-lifecycle domain.

## 2026-09-07 JavaScript SEO landing page

The JavaScript SEO research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** targeted review of the Search antitrust record did not surface a JavaScript-specific publisher rendering contract. Existing court evidence supports the broader crawl/index system boundary but adds no stronger WRS implementation guidance than current technical documentation.
- **Google internal technical artifacts:** Content Warehouse HTML-render structures expose render responses, DOM/render trees, rendered text, referenced resources, JavaScript console errors, and redirect events. These schemas establish internal rendering representations and failure states without proving current weights or activation of every field.
- **Google patents:** Google-assigned `US9785720B2` describes batch browser rendering that may feed indexing, including scripting-on/off comparisons, DOM/outlink differences, embedded resources, and script errors. It provides historical mechanism evidence and does not establish the current Web Rendering Service algorithm.
- **Google Search engineer material:** Martin Splitt's evergreen Googlebot material establishes Chromium-based rendering and current JavaScript Search guidance. Gary Illyes' March 2026 fetching explanation reinforces stateless rendering and dependence on resources WRS actually retrieves.
- **Google-authored Search and IR research:** Google's `Web Crawling` research was reviewed for crawler-system context. Targeted Google Research searches did not surface a stronger modern WRS publisher-contract paper; current Search documentation is more directly applicable.
- **Search Quality Rater Guidelines:** deliberately checked for JavaScript/rendering implementation evidence. The guidelines supply page-quality evaluation concepts rather than WRS protocol, SPA routing, or publisher rendering requirements and did not determine technical recommendations.
- **Public Google technical implementations and documentation:** current JavaScript SEO basics, troubleshooting, lazy-loading, dynamic-rendering, crawlable-link, canonical, structured-data, URL Inspection, and related guidance establishes the public behavior used on the landing page. Google documents a crawl-render-index flow, evergreen Chromium, JavaScript-generated links/metadata, SPA routing requirements, rendering limitations, and current diagnostic tools.
- **High-quality independent studies:** the 2025 HTTP Archive SEO chapter measures raw-versus-rendered implementation differences, including canonical changes. The 2024 MERJ/Vercel rendering study analyzed more than 100,000 Googlebot fetches and found strong modern rendering capability without a universal relationship between JavaScript complexity and rendering delay in its main Next.js-heavy sample. Both were treated as observational evidence rather than universal rendering or ranking guarantees.
- **Named practitioner and current field evidence:** Patrick Stox's 2025 JavaScript SEO guide reinforces raw/rendered comparison, JavaScript canonical diagnosis, Search Console testing, and rendering-strategy review. Jamie Indigo's rendering work was reviewed as additional field context. Targeted searches did not surface stronger attributable evidence from Austin Serb, WebLinkr, 0_2_hero, or Joey Hopkins for this pass.

Directional US Keyword Planner checks found approximately 1,000 average monthly searches for `single page application seo`, 720 each for `javascript seo` and `spa seo`, 320 for `react seo`, 260 for `next js seo`, 170 for `googlebot javascript`, 90 for `javascript indexing`, 20 for `server side rendering seo`, and around 10 each for `client side rendering seo`, `dynamic rendering seo`, `javascript rendering seo`, `lazy loading seo`, and `web rendering service`. Some SPA terms contain large historical spikes, so demand was used directionally.

Decision: publish `technical-seo/javascript-seo/` as a substantive Level 2 landing page with no Level 3 children. Treat SPA routing, React/Next.js and other framework cases, rendering strategies, lazy loading, resource dependencies, rendered metadata, and diagnostics as mechanisms or implementation variants within one rendering domain.

## 2026-09-08 Structured Data landing page

The Structured Data research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** targeted searches of the Google Search antitrust record did not surface a useful publisher Schema.org or rich-result implementation contract. Search-record references to unrelated forms of structured data were excluded rather than conflated with schema markup.
- **Google internal technical artifacts:** Content Warehouse `CompositeDoc` includes a `richsnippet` field described as a rich snippet extracted from document content. `EmbedsProvenance` records exact parsed item types and can include Schema.org and Open Graph provenance. These structures establish internal rich-snippet and semantic-markup representations without proving ranking weight or current feature precedence.
- **Google patents:** Google-assigned `US8577897B2` documents historical generation of rich search-result presentations for book queries from information across multiple corpora. It is presentation-mechanism evidence and does not establish the current schema contract or ranking effect. Targeted Schema.org patent searches returned mostly non-Google assignees and were rejected as Google mechanism evidence.
- **Google Search engineer material:** current Search Advocate and Google Search material was reviewed, including Google's explicit 2020 statement that structured data by itself is not a generic ranking factor and John Mueller-authored feature retirement updates. No stronger engineer disclosure establishes a generic ranking benefit.
- **Google-authored Search and IR research:** Google Dataset Search research documents a search system that relies on Schema.org dataset metadata. `Dataset or Not?` found widespread inaccurate Dataset annotations and used an additional classifier to validate whether marked-up pages actually described datasets. This supports both the utility and fallibility of publisher-provided structured markup.
- **Search Quality Rater Guidelines:** deliberately checked for Schema.org, rich-result, and structured-data implementation guidance. The guidelines supply no publisher markup protocol or evidence that schema markup is a ranking factor and did not determine technical recommendations.
- **Public Google technical implementations and documentation:** current structured-data intro, Search Gallery, general guidelines, feature docs, JavaScript generation guidance, Rich Results Test, Search Console rich-result reports, unparsable structured-data reporting, and the Search documentation changelog establish the public behavior used on the landing page. Google explicitly separates generic ranking from structured-data rich-result eligibility.
- **High-quality independent studies:** the 2025 HTTP Archive SEO chapter, published January 2026 and updated June 2026, reports structured data on roughly half of tested home pages and explicitly describes it as non-ranking implementation that supports understanding and rich results. Adoption data was not treated as ranking causality.
- **Named practitioner and current field evidence:** Ahrefs' May 2026 Schema Markup guide and Patrick Stox's Technical SEO material reinforce implementing schema for useful Search features, validating markup, and avoiding ranking-factor claims. Practitioner evidence was kept subordinate to Google's direct documentation.

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `schema markup`, 2,400 for `json ld`, 1,900 for `structured data`, 1,000 each for `rich results` and `rich snippets`, 880 for `faq schema`, 390 for `microdata`, 320 each for `local business schema`, `schema markup seo`, and `structured data seo`, 260 for `product schema`, 210 each for `breadcrumb schema` and `review schema`, 170 for `rdfa`, and 140 for `article schema`.

Decision: publish `technical-seo/structured-data/` as one substantive Level 2 landing page with no Level 3 children. Treat Search-feature types, JSON-LD/Microdata/RDFa, JavaScript generation, rich-result validation, and policy diagnostics as mechanisms or vertical implementations within one Structured Data domain. The seeded ranking myth remains for the required post-editor myth-scout pass.

## 2026-09-08 Web Performance landing page

The Web Performance research pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** targeted searches of the Search antitrust record did not surface a useful Core Web Vitals implementation contract or signal magnitude. PXR0357 and related Search evidence establish a large multi-signal ranking system but add no Web Performance-specific publisher rule stronger than current documentation.
- **Google internal technical artifacts:** Content Warehouse `IndexingMobileVoltCoreWebVitals` records LCP, INP, CLS, and historical FID as 75th-percentile field metrics carried in Volt. The v0.2.0 API reference documents `IndexingMobileVoltVoltPerDocData` as data used for ranking changes and says only CWV signals and the secure signal are stored there. These structures corroborate ranking use without exposing current weight or practical effect size.
- **Google patents:** Google-assigned `US9229989B1` describes using resource load times in ranking search results. It is historical mechanism evidence and does not establish today's CWV implementation or signal weight.
- **Google Search engineer material:** Martin Splitt's INP introduction documents the FID-to-INP transition and reiterates that good CWV reports do not guarantee good rankings. Search engineering material from the 2018 Speed Update through current page-experience guidance consistently places performance inside a larger ranking system. Current Google guidance says CWV are used by ranking systems while relevance remains the stronger concern; Gary Illyes' 2023 Pubcon comments, preserved in practitioner coverage, characterize practical benefit as small for most sites.
- **Google-authored Search and IR research:** Google's `EYEORG` research found that common page-load-time metrics can fail to represent human-perceived load quality. Broader Google latency and user-experience measurement work was reviewed as context. These papers support user-centered measurement and do not establish current Search weight.
- **Search Quality Rater Guidelines:** deliberately checked for Core Web Vitals, page-speed, and performance implementation rules. The guidelines supply no publisher CWV protocol or ranking magnitude and did not determine technical recommendations.
- **Public Google technical implementations and documentation:** current Core Web Vitals, page-experience, Web Vitals, Search Console Core Web Vitals report, PageSpeed Insights, CrUX, Lighthouse/DevTools, and LCP/INP/CLS optimization documentation establish the public measurement and diagnostic behavior used on the landing page.
- **High-quality independent studies:** the 2025 HTTP Archive Performance chapter combines lab and CrUX field data across millions of websites and documents device/network/page-complexity differences. Historical SISTRIX, Semrush, and Ahrefs ranking analyses were reviewed with correlation and overlapping-update limitations. Web.dev business case studies provide observational and experimental evidence for conversion and engagement effects.
- **Named practitioner and current field evidence:** Patrick Stox's current Core Web Vitals guide describes CWV as a small ranking consideration in practice and reports little expectation of ranking gains from CWV work alone. His diagnostic material supports combining field measurement with lab investigation. Practitioner conclusions remain subordinate to Google's direct ranking-use statement.

Directional US Keyword Planner checks found approximately 27,100 average monthly searches for `pagespeed insights`, 8,100 for `google pagespeed`, 2,900 for `core web vitals`, 720 for `largest contentful paint`, 390 for `cumulative layout shift`, 320 each for `page speed seo`, `site speed seo`, and `website speed seo`, 170 for `interaction to next paint`, 30 each for `lcp seo` and `cls seo`, and around 10 each for `inp seo`, `page experience seo`, and `time to first byte seo`.

Decision: publish `technical-seo/web-performance/` as one substantive Level 2 landing page with no Level 3 children. Core Web Vitals remains the primary Search-facing measurement framework; PageSpeed Insights, LCP/INP/CLS, TTFB, RUM, delivery optimization, and performance budgets remain subordinate. The seeded Core Web Vitals ranking-growth myth remains for the required post-editor myth-scout pass.

## 2026-09-08 On-Page content-quality myth adjudication

The user challenged whether Google's Quality/Q* evidence actually demonstrated content-reading quality evaluation or could be explained mainly through links, authority, and behavioral inputs. A focused follow-up pass separated those questions.

- **Court evidence:** PXR0356 states that the majority of ranking signals are developed using relevant data including webpage content and structure, user clicks, and human-rater label data, then regression. The same exhibit describes Quality as a high-level ranking bucket, Q* as page quality/trustworthiness, and PageRank as one Quality input. PXR0357 independently describes Q* as Google's measure of document quality. This proves a live composite quality system while showing that non-content inputs remain important.
- **Current public Google systems:** the ranking-systems guide documents original-content systems, reliable-information systems, the Reviews system for high-quality reviews, and the former Helpful Content system as work incorporated into core ranking systems in March 2024. Current people-first guidance says automated systems use multiple factors to prioritize helpful content. These are production statements, not rater-only concepts.
- **Internal content-derived quality features:** `QualityNsrPQData.contentEffort` is documented as an LLM-based effort estimation for article pages. `CompressedQualitySignals` contains `ugcDiscussionEffortScore`, product-review high-quality/low-quality classification and promotion/demotion fields, plus broader Q* inputs such as `lowQuality`, `siteAuthority`, `scamness`, and `unauthoritativeScore`. These structures establish direct content-derived quality modeling but do not disclose universal deployment or weights for every field.
- **Originality:** Content Warehouse `PerDocData.OriginalContentScore` documents an originality score for pages with little content. Field existence establishes that originality can be algorithmically represented; its exact current ranking role remains unproven from the field alone.
- **Community evidence:** current Reddit discussions explicitly argue that Google is "content agnostic" and relies on links, authority, or user behavior to determine quality, making the misconception materially recurrent.

Decision: publish **"Google is content agnostic"** as the On-Page myth. Correct it with the evidence for production content-quality systems and content-derived classifiers. Preserve the boundary that Google has disclosed no single universal model that reads every page like an editor and assigns a simple prose-quality score.

## 2026-09-08 On-Page SEO root ontology and landing page

The On-Page SEO root pass researched the domain from a blank slate and deliberately checked all nine preferred evidence families before locking the Level 2 model.

- **DOJ and court-released Google evidence:** PXR0356 and PXR0357 were reviewed for document inputs and relevance. The evidence describes crawled titles and bodies, anchors inside ABC/topicality context, historical BM25-style ranking, term weighting, and a large modern multi-signal stack. It supports treating titles, body text, and anchors as substantive document evidence while exposing no current publisher element weights.
- **Google internal technical artifacts:** Content Warehouse `AnchorsAnchor`, title-candidate systems, snippet features, entity annotations, heading/section structures, salient terms, boilerplate, page-structure models, and image data were reviewed. These schemas establish detailed processing surfaces and relationships without proving current ranking weight or causal effect.
- **Google patents:** Google-assigned `US7716216B1` and related document-zone, anchor-context, and boilerplate patents document historical mechanisms for semantic distance, term proximity, titles/headings/body zones, and reference context. Patent publication does not establish current deployment or weighting.
- **Google Search engineer material:** current Search Advocate and Search Central explanations of titles, snippets, links, images, helpful content, and spam behavior were reviewed. No current engineer source supplies universal title length, heading count, keyword density, placement percentage, or page-element weight formulas.
- **Google-authored Search and IR research:** classic Google retrieval work and modern lexical/semantic research were reviewed for document representation, anchor evidence, semantic matching, and passage-level retrieval. These sources support a hybrid relevance model without defining today's Web Search formula.
- **Search Quality Rater Guidelines:** the September 11, 2025 guidelines were retrieved and visually checked at printed pages 13 and 21. They treat the page title as Main Content and evaluate Main Content through purpose, effort, originality, skill, and accuracy. Rater guidance was kept separate from direct ranking evidence.
- **Public Google technical implementations and documentation:** current Search Essentials, title-link, snippet, link, Google Images, web-developer, helpful-content, and spam documentation establishes the strongest publisher guidance. Search Essentials explicitly recommends the words people use in prominent locations such as title/main heading and descriptive locations such as alt text/link text.
- **High-quality independent studies and experiments:** the 2025 HTTP Archive SEO chapter independently measures titles, meta descriptions, headings, images, and links across large web datasets. SearchPilot and other controlled tests were reviewed selectively; title, meta, internal-link, and alt-text changes show context-dependent outcomes rather than universal formulas.
- **Named practitioner and current field evidence:** current Ahrefs and Semrush On-Page material, Search Engine Land taxonomy, and practitioner discussions were reviewed. They consistently cover titles/meta, page content/headings, internal links, and images, while often mixing schema, speed, URLs, and content creation into one checklist. Practitioner material informed workflow structure and claim challenges rather than Google ground truth.

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `on page seo`, 1,300 each for `image seo` and `seo copywriting`, 1,000 each for `internal linking seo` and `seo title`, 880 for `meta tags seo`, 720 for `content optimization seo`, 590 each for `alt text seo`, `meta description seo`, and `semantic seo`, 480 for `title tag seo`, 390 for `page title seo`, 320 each for `heading tags seo`, `keyword density`, and `on page optimization`, 260 each for `anchor text seo` and `headings seo`, 170 for `image alt text seo`, and 140 for `url structure seo`. Additional media checks found about 1,000 for `video seo` and `video search optimization`, 590 for `youtube video seo`, 390 for `image optimization seo`, and 210 for `google image seo`.

Decision: use four Level 2 concepts under On-Page SEO: `page-content-and-structure`, `titles-and-snippets`, `internal-linking`, and `image-seo`. Keep headings, title tags, snippets, meta descriptions, anchors, alt text, semantic HTML, keyword placement, and document zones subordinate. Keep target selection with Keyword Research; resource identity and URL structure with Information Architecture/Technical SEO; content planning/creation/freshness with SEO Content; schema and performance with Technical SEO; Google weighting, semantic retrieval, topicality, passage systems, and ranking with How Google Search Works. Defer Video SEO for later specialization research. No public On-Page child directories were created during this root pass.

## 2026-09-10 Page Content & Structure landing page

The Page Content & Structure depth pass deliberately checked all nine preferred evidence families before the public child page was created.

- **DOJ and court-released Google evidence:** PXR0356 defines Body as terms in the document, one of ABC's three fundamental signals and a key Topicality input. PXR0357 documents historical BM25-style relevance and modern learned query-document systems including RankEmbed. The evidence establishes direct document-text relevance without exposing keyword-density, heading, proximity, or placement formulas.
- **Google internal technical artifacts:** Content Warehouse page-region, Page Anchors, entity annotation, salient-term, boilerplate, `QualityNsrPQData`, `PerDocData`, and `CompressedQualitySignals` structures were reviewed. They establish explicit structural and content-derived representations, including headings/sections, LLM-based article effort, originality for low-content pages, UGC effort, and specialized review-quality fields. Field existence alone does not establish current ranking weight or universal deployment.
- **Google patents:** Google-assigned `US7716216B1` documents structure-aware semantic distance using headings, titles, lists, and document hierarchy. `US8538989B1` covers location-sensitive DOM weighting, and `US8898296B2` covers boilerplate detection across related pages. Patent publication does not establish current production use or weights.
- **Google Search engineer material:** current Search Relations and Search Central explanations were reviewed for headings, semantic HTML, keyword use, content construction, and helpfulness. No current source provides a one-H1 ranking rule, heading count, keyword-density percentage, first-100-words threshold, entity quota, or universal page-element weight.
- **Google-authored Search and IR research:** hybrid lexical/semantic retrieval and passage-ranking research supports combined term and learned representation models. These studies provide mechanism context and do not establish current Web Search publisher thresholds.
- **Search Quality Rater Guidelines:** current Main Content and Page Quality guidance was reviewed for page purpose, effort, originality, skill, accuracy, and satisfaction. These are evaluation concepts rather than direct ranking signals.
- **Public Google technical implementations and documentation:** current Search Essentials, SEO Starter Guide, developer guide, helpful-content guidance, ranking-systems guide, spam policies, title-link guidance, and 2026 AI optimization guidance establish the publisher-facing rules used publicly. Google recommends searcher language in prominent locations, rejects ideal word count and heading formulas, allows imperfect heading order for Search, and requires important text to be available in the DOM.
- **High-quality independent studies and experiments:** SearchPilot controlled tests were reviewed for H1 changes, HTML restructuring, content prominence, enrichment, and introductory copy. Positive and inconclusive outcomes show site/template dependence. Ahrefs content-length and content-score studies were used as observational evidence with explicit causality limits.
- **Named practitioner and current field evidence:** current Ahrefs and other practitioner guidance was reviewed for heading hierarchy, exact-match placement, semantic content tools, keyword density, word count, and content scores. Practitioner material supports clear terminology and structure while also documenting common unsupported formulas.

Directional US Keyword Planner checks found approximately 1,300 average monthly searches for `seo copywriting`, 720 for `content optimization seo`, 590 for `semantic seo`, 390 for `lsi keywords`, 320 each for `heading tags seo` and `keyword density`, 260 each for `entity seo` and `headings seo`, 90 for `keyword placement seo`, 70 for `h1 seo`, 50 for `content quality seo`, 30 for `seo content length`, 20 each for `semantic html seo`, `tf idf seo`, and `word count seo`, and around 10 for `boilerplate seo`, `content score seo`, `content structure seo`, `helpful content seo`, and `keyword prominence seo`.

Decision: publish `on-page-seo/page-content-and-structure/` as one substantive Level 2 landing page with no Level 3 children. Headings and Section Structure remains the strongest future split candidate, with Lexical/Semantic Content Optimization second; neither currently clears the threshold without duplicating the parent or Google mechanism ownership.

## 2026-09-14 Titles & Snippets landing page

The Titles & Snippets depth pass deliberately checked all nine preferred evidence families before the substantive public child page was integrated.

- **DOJ and court-released Google evidence:** PXR0356 and PXR0357 describe titles and bodies in Google's organic index, Anchors and Body terms as fundamental relevance evidence, historical BM25-style ranking, learned query-document systems, and a large multi-signal ranking stack. These exhibits establish a ranking-system boundary while leaving title-element weight, meta-description ranking use, and title-length thresholds undisclosed.
- **Google internal technical artifacts:** Content Warehouse `QualityPreviewRanklabTitle` exposes title candidates and production scoring features for title tags, headings, H1s, `og:title`, body text, anchors, boilerplate, query matching, truncation, and rendered width. `QualityPreviewRanklabSnippet` and `QualityPreviewSnippetDocumentFeatures` expose snippet candidate scoring, query coverage, and `metaBoostScore`. These structures establish title/snippet processing concepts without disclosing exact weights or universal activation.
- **Google patents:** Google-owned `US8380707B1` describes query-token-sensitive snippet selection and session-based snippet changes. It supplies historical mechanism evidence for content-derived, query-sensitive summaries. Fresh title-patent searches also surfaced Yahoo and Microsoft patents, which were rejected after assignee verification instead of being treated as Google evidence.
- **Google Search engineer material:** Search Central office-hours material says title or heading changes can produce Search changes, while meta-description changes can alter displayed snippets. Additional guidance supports query-relevant meta-description selection and high-quality programmatic descriptions. No reviewed engineer source supplies a fixed title character count, pixel target, universal rewrite percentage, or meta-description ranking weight.
- **Google-authored Search and IR research:** Google research on query-to-snippet relationships, snippet scanning behavior, generated titles for web tables, and structured snippets supports query-linked result text, user interaction with snippets, and generated presentation in specialized Search features. Current standard web title-link and snippet behavior is established more directly by Search Central and internal artifacts.
- **Search Quality Rater Guidelines:** the September 11, 2025 guidelines treat the visible page title as Main Content and value descriptive titles that summarize the page and help users decide what to visit. They provide evaluation concepts and explicitly separate ratings from direct movement of individual results.
- **Public Google technical implementations and documentation:** current title-link, snippet, robots-meta, Search update, and Starter Guide documentation provides the strongest publisher contract. Google documents multi-source title-link generation, no HTML title length limit, width-based truncation, page-content-first snippets, optional meta-description use, query-dependent snippets, and `nosnippet`, `max-snippet`, and `data-nosnippet` controls. A targeted 2026-09-14 verification confirmed that current title-link documentation explicitly lists `WebSite` structured data as a standard title-link source.
- **High-quality independent studies and experiments:** Zyppy's 80,959-title rewrite dataset and separate traffic analysis explain why 50 to 60 character conventions persist as workflow heuristics while acknowledging causal limits and Google's lack of a fixed character threshold. SearchPilot title and meta-description tests show positive, negative, and inconclusive organic outcomes across markets and templates, supporting site-specific experimentation.
- **Named practitioner and current field evidence:** current searches covered Austin Serb, WebLinkr, `0_2_hero`, Joey Hopkins, and additional practitioner material. A July 2026 WebLinkr discussion illustrates plugin-driven title and meta-description formulas and rejects one-size-fits-all title rules. Austin Serb's public cases supplied no isolated title/snippet conclusion suitable for this page, and the `0_2_hero` and Joey Hopkins searches produced no materially stronger evidence. Practitioner claims remain field evidence.

The depth pass confirms the publisher-versus-Google ownership boundary. On-Page SEO owns the HTML title, visible-title alignment, meta descriptions, snippet-eligible page text, and presentation-control choices. Page Content & Structure owns the visible headings and body as document content. Technical SEO owns crawl access, rendering, directive delivery, and structured-data implementation. Google owns title candidate generation and scoring, query processing, snippet selection, and final result assembly.

Key conclusions: title links can draw from multiple documented sources; alternate titles frequently align with inaccurate, obsolete, boilerplate, unclear, language-mismatched, or otherwise weak source signals; displayed title length depends on available rendered width; snippets are query-dependent and primarily come from page content; meta descriptions are optional snippet inputs with no established direct ranking role; and snippet controls allow publishers to constrain result previews.

Decision: publish `on-page-seo/titles-and-snippets/` as one substantive Level 2 landing page with no Level 3 children. Title Links and Snippets remain the strongest potential deeper concepts, but they share one publisher workflow and one result-presentation boundary. Title length, alternate title generation, meta descriptions, and snippet controls remain sections inside this page.

## 2026-09-14 Internal Linking landing page

The Internal Linking depth pass deliberately checked all nine preferred evidence families before the substantive public child page was integrated.

- **DOJ and court-released Google evidence:** PXR0356 identifies Anchors as one of Google's three fundamental ABC signals, defines an anchor as a source page pointing to a target page, and places Anchors inside query-dependent Topicality. PXR0356 and PXR0357 also establish that PageRank remains an input to Google's quality systems. UPX0004 describes Anchors as what the web says about a document. These sources establish link relevance and graph-quality boundaries without disclosing current internal-link weights, anchor ratios, first-link handling, or placement formulas.
- **Google internal technical artifacts:** Content Warehouse `AnchorsAnchor` records anchor words, full and hashed nearby context, source quality/type, roughly same-domain locality, fragments, source-document offset/order, history, generic weight fields, and `pagerankWeight`. These structures establish detailed link representation and same-domain processing concepts without proving current production weighting or a publisher-facing optimization formula.
- **Google patents:** Google-assigned `US8117209B1` describes a reasonable-surfer-style system that can use link position, anchor words, nearby words, font treatment, link type, source/target topics, same-domain status, and user behavior when weighting links. The patent establishes a historical mechanism Google developed. It does not establish current deployment, exact modern weights, or a universal body/navigation/footer multiplier.
- **Google Search engineer material:** Search Central office-hours material states that descriptive link text helps users and search engines understand destinations, repeated internal anchors are normal, restricting internal links to manipulate PageRank can harm discovery and site understanding, fragments usually act as in-page navigation, and important pages should be linked from indexable relevant pages. Current engineer guidance supplies no exact-match ratio, first-link priority rule, ideal link count, or universal click-depth threshold.
- **Google-authored Search and IR research:** Google's 1998 search-engine paper documents foundational use of hyperlink structure, and the 2009 SIGIR paper `Building enriched document representations using aggregated anchor text` studies anchor text as document-representation evidence. These sources establish historical and research-level importance of link graphs and anchor evidence; current Web Search behavior is corroborated separately by court evidence and current Search documentation.
- **Search Quality Rater Guidelines:** the September 11, 2025 guidelines classify navigation links as a common form of Supplementary Content that can contribute to a good user experience. This provides useful user-facing vocabulary for navigation without defining ranking weights, anchor formulas, PageRank flow, or publisher implementation thresholds. Rater judgments do not directly move individual results.
- **Public Google technical implementations and documentation:** current link best practices provide the strongest publisher contract: crawlable `<a href>` links, descriptive and reasonably concise anchor text, relevant surrounding context, and at least one internal link to every page a publisher cares about. Google says links support page discovery and relevance, and states there is no magical ideal number of links on a page. Ecommerce guidance says link relationships, incoming internal-link counts, and link distance can help Google infer site structure and relative importance. Link-qualification guidance defines `nofollow`, `ugc`, and `sponsored` behavior.
- **High-quality independent studies and experiments:** SearchPilot controlled experiments show materially different outcomes from internal-link changes across sites and templates. A 2020 ecommerce-category linking test reported a large positive organic effect, a 2021 homepage-footer test reported a positive effect, a 2024 reduced-link-block test was positive at a lower confidence threshold, and a 2026 popular-destination link block produced no noticeable effect in two source-page contexts. These tests establish that internal-link changes can affect organic outcomes while rejecting universal count, placement, or link-block formulas.
- **Named practitioner and current field evidence:** Ahrefs' March 2026 Internal Links guide by Chris Haines was reviewed for current practice around contextual links, navigation, breadcrumbs, orphan pages, link depth, anchor wording, placement, and auditing. Its numerical recommendations were treated as practitioner heuristics. Austin Serb's current Bespoke and Automedics case studies were checked and contained no isolated internal-link experiment suitable for causal use. Targeted fresh Reddit searches for WebLinkr and `0_2_hero` were blocked during this pass, so no new attributable claims from those accounts were promoted into the evidence set.

The depth pass confirms three overlapping search effects from internal links: discovery of linked URLs, relevance and relationship context through anchor words and nearby text, and relative-importance or graph evidence. PageRank and anchor-processing mechanics remain owned by How Google Search Works. Information Architecture owns which resources should exist, relate, and receive structural prominence. Technical SEO owns rendering, crawler access, URL response behavior, and indexing controls. Internal Linking owns the source-page implementation that expresses those decisions through crawlable links, wording, context, placement, and link qualification.

Key conclusions: internal links should use crawlable HTML anchors and descriptive destination wording; surrounding text contributes relationship context; navigation, contextual links, breadcrumbs, related modules, and footer links are all real internal-link surfaces; repeated anchors can be normal; important pages should receive links from relevant indexable pages; fragments primarily support in-page navigation; and `nofollow` qualifies the link relationship. Indexing controls remain a separate implementation concern. Current evidence supports no universal link-count target, three-click maximum, exact-match anchor percentage, first-link-priority rule, body-link multiplier, or mechanical PageRank-concentration formula.

Decision: publish `on-page-seo/internal-linking/` as one substantive Level 2 landing page with no Level 3 children. Anchor Text & Context and Link Placement & Distribution are the strongest deeper candidates, but both depend on the same link object, source passage, destination, navigation surface, and graph effects. Crawlable-link mechanics overlap Technical SEO when the issue becomes rendering or crawler access, internal PageRank belongs to How Google Search Works, and orphan/link-depth decisions cross into Information Architecture. Keep these concepts as sections within the Level 2 page.
