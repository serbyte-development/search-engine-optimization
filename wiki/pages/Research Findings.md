# Research Findings

Verified 2026-08-22.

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

The locked initial root ontology contains 13 authority hubs. There are currently no second-level folders; the previous scaffold was removed before fresh Level 2 ontology research. See [Topical Graph](./Topical%20Graph.md).

## Current interpretation

The experiment should target long-tail and subtopic visibility first rather than expect the root repository to outrank entrenched authorities for `SEO` itself.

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
