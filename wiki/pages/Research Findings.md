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

The second-level graph favors concepts over query variants. High-volume products and tools are intentionally nested beneath `seo-tools/`; cross-cutting concepts get one primary home and later receive contextual links from related branches.

The current public scaffold contains 10 root hubs and 141 second-level hubs. See [Topical Graph](./Topical%20Graph.md).

## Current interpretation

The experiment should target long-tail and subtopic visibility first rather than expect the root repository to outrank entrenched authorities for `SEO` itself.

## Related

- [Topical Graph](./Topical%20Graph.md)
- [GitHub SEO Hypothesis](./GitHub%20SEO%20Hypothesis.md)
- [Current Plan](./Current%20Plan.md)
