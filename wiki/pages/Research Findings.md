# Research Findings

Verified 2026-08-24.

## Search architecture

- Google guidance supports crawlable internal links, descriptive anchor text, and logical site relationships as ways to help search engines discover and understand pages.
- Current major SEO learning taxonomies consistently treat keyword research, content, on-page, links, technical SEO, local SEO, and AI search as durable subject boundaries.
- This supports testing GitHub folders as hubs, but does not prove directory structure itself provides a ranking advantage.

## Demand signals

Google Ads Keyword Planner was used directionally, not as a rule for taxonomy design. Selected US monthly-search estimates found during second-level research include:

- `google search console`: ~450K
- `google ai overviews`: ~22.2K
- `generative engine optimization`: ~5.4K
- `seo audit`: ~5.4K
- `core web vitals`: ~2.9K
- `ai seo tools`: ~2.9K
- `seo automation`: ~2.4K
- `competitor keyword research`: ~1.9K
- `long tail keywords`: ~1.6K
- `image seo`: ~1.3K
- `seo copywriting`: ~1.3K
- `internal linking seo`: ~1K
- `google maps seo`: ~880
- `javascript seo`: ~720
- `keyword clustering`: ~480
- `search intent`: ~480

Keyword Planner can be noisy and seasonal, so exact numbers should not determine hierarchy. Low-volume concepts such as canonicalization, crawl budget, hreflang, and structured data remain important entities because topical completeness matters independently of exact-match demand.

## Ontology decision

The graph favors concepts over query variants. High-volume products and tools do not receive root status merely because of demand; tool entities should live with the discipline they support or be surfaced through a cross-cutting index. Cross-cutting concepts get one primary home and contextual links from related branches.

The locked initial root ontology contains 13 authority hubs. The previous child scaffold was removed before fresh Level 2 research; `how-google-search-works/` now has substantive Level 2 pages for crawling, indexing, query understanding, retrieval, ranking, and Knowledge Graph. See [Topical Graph](./Topical%20Graph.md).

## Current interpretation

The experiment should target long-tail and subtopic visibility first rather than expect the root repository to outrank entrenched authorities for `SEO` itself.

## SEO Fundamentals ontology

The original Fundamentals page over-compressed SEO into `relevance × authority` and mixed foundational concepts with Google internals, practitioner tactics, and strategy workflow. A blank-slate review replaced that model with a broader system: search demand → participation → query/resource matching → competitive selection → search presentation → measured outcomes.

Only three concepts currently justify standalone Level 2 Fundamentals pages: `relevance`, `authority`, and `information-architecture`. They are cross-disciplinary abstractions rather than Google-specific systems or implementation disciplines. Search intent, demand, eligibility, competition, search surfaces, and measurement remain on the parent or in their owning roots to avoid duplicate ontology.

The `relevance/` evidence review supports a hard definition of relevance as a query-resource relationship. The landing page owns query dependence, dimensions of search-resource fit, and the distinction between relevance and neighboring concepts. Google-specific query transformation, retrieval, topicality, learned systems, interaction systems, and ranking mechanisms remain under How Google Search Works; intent research stays under Keyword Research; resource-level implementation stays under On-Page SEO and SEO Content. No separate Relevance children are currently justified.

## How Google Search Works Level 2 research

Fresh primary-source research initially identified 13 plausible child topics. Drafting the first five landing pages exposed an abstraction problem: topicality, quality, PageRank, Navboost, RankEmbed, and Twiddlers are mechanisms already explained coherently inside retrieval or ranking rather than peer stages.

The second-pass Level 2 graph therefore retains seven durable topics: six pipeline/serving boundaries (`crawling`, `indexing`, `query-understanding`, `retrieval`, `ranking`, `whole-page-ranking`) plus one independently coherent cross-stage system (`knowledge-graph`). This repository nests RankEmbed under retrieval because trial evidence explicitly gives RankEmbedBERT a retrieval role while other disclosed evidence also gives RankEmbed a ranking role. Ranking owns QBST, topicality/T*, Quality/Q*, Navboost, RankBrain, DeepRank, and Twiddlers, with PageRank nested beneath ranking quality. Whole-page ranking owns Glue and Tangram/Tetris. Cross-stage behavior is referenced contextually instead of creating duplicate system homes.

Keyword Planner remains a naming/intent check rather than a hierarchy rule. Named internal systems are promoted only when they define a distinct reader-facing mechanism instead of fragmenting a stronger parent landing page.

The seven-page `how-google-search-works/` Level 2 cluster is now complete. Whole-page ranking is kept separate from web ranking because trial evidence distinguishes web-result scoring from Search-feature scoring and identifies Tangram/Tetris as a page-level system for ranking and organizing SERP items, with Glue as one input.

## Related

- [Topical Graph](./Topical%20Graph.md)
- [GitHub SEO Hypothesis](./GitHub%20SEO%20Hypothesis.md)
- [Current Plan](./Current%20Plan.md)


## Root ontology decision

The initial root authority graph is locked at 13 hubs. Root selection favors durable, independently coherent SEO knowledge domains over raw query volume.

- `seo-analytics/` is separate from `seo-strategy/`: analytics measures and explains performance; strategy chooses priorities and actions.
- `international-seo/` is a root despite modest direct US query volume because it has distinct multilingual, multiregional, localization, targeting, and architecture problems.
- `ai-seo/` is the parent for GEO, AEO, AI search visibility, AI crawlers, citations, and related emerging entities.
- `link-building/` remains the authority root rather than broader `off-page-seo`; off-page concepts can be modeled beneath or across relevant branches.
- `seo-tools/` is not an authority root. Tools are a cross-cutting entity/resource class and should be placed where they naturally support a discipline or exposed later through a cross-cutting index.
