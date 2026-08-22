# Topical Graph

Verified 2026-08-22.

## Purpose

The public repository is modeled as an SEO site: root folders are primary navigation/topic hubs, second-level folders are subtopic landing pages, and each folder has a `README.md` so GitHub renders content directly on the directory URL.

The current scaffold contains 12 root hubs and 141 previously scaffolded second-level topic hubs. Selection favors durable SEO entities over keyword variants; search volume is a prioritization signal, not the ontology itself.

## Root graph

### How Search Works

Foundational mechanism layer. Children are intentionally not scaffolded yet; research should determine the correct entities and boundaries before folders are created.

### SEO Fundamentals

Foundational conceptual layer. Children are intentionally not scaffolded yet; research should determine which concepts deserve independent pages.

### Keyword Research

`search-intent`, `search-volume`, `keyword-difficulty`, `long-tail-keywords`, `seed-keywords`, `keyword-types`, `competitor-keyword-research`, `keyword-gap-analysis`, `keyword-clustering`, `keyword-mapping`, `keyword-prioritization`, `keyword-cannibalization`

### Technical SEO

`crawling`, `indexing`, `robots-txt`, `xml-sitemaps`, `canonicalization`, `redirects`, `http-status-codes`, `structured-data`, `core-web-vitals`, `page-speed`, `javascript-seo`, `rendering`, `mobile-seo`, `crawl-budget`, `site-architecture`, `faceted-navigation`, `pagination`, `hreflang`, `log-file-analysis`, `duplicate-content`

### On-Page SEO

`title-tags`, `meta-descriptions`, `heading-tags`, `url-optimization`, `image-seo`, `internal-linking`, `keyword-placement`, `semantic-seo`, `featured-snippets`, `on-page-seo-checklist`

### Link Building

`backlinks`, `backlink-analysis`, `anchor-text`, `link-quality`, `link-prospecting`, `outreach`, `guest-posting`, `broken-link-building`, `digital-pr`, `link-reclamation`, `competitor-backlinks`, `unlinked-mentions`, `resource-page-link-building`, `linkable-assets`

### SEO Content

`content-strategy`, `seo-copywriting`, `content-briefs`, `content-optimization`, `topical-authority`, `topic-clusters`, `pillar-pages`, `content-audits`, `content-refresh`, `content-decay`, `content-pruning`, `eeat`, `helpful-content`, `content-types`

### Local SEO

`google-business-profile`, `google-maps-seo`, `local-keyword-research`, `local-citations`, `nap-consistency`, `local-reviews`, `local-link-building`, `local-pack`, `location-pages`, `service-area-pages`, `local-schema`, `multi-location-seo`, `local-rank-tracking`, `local-seo-audit`

### SEO Strategy

`seo-audit`, `competitor-analysis`, `seo-roadmap`, `seo-kpis`, `seo-reporting`, `seo-forecasting`, `seo-testing`, `seo-prioritization`, `programmatic-seo`, `enterprise-seo`, `international-seo`, `saas-seo`, `site-migrations`, `seo-budgeting`

### SEO Tools

`google-search-console`, `google-analytics`, `bing-webmaster-tools`, `keyword-research-tools`, `rank-tracking-tools`, `backlink-tools`, `technical-seo-tools`, `seo-audit-tools`, `content-optimization-tools`, `local-seo-tools`, `ai-seo-tools`, `browser-extensions`, `seo-apis`, `seo-automation`, `free-seo-tools`

### Ecommerce SEO

`ecommerce-keyword-research`, `ecommerce-site-architecture`, `category-page-seo`, `product-page-seo`, `ecommerce-internal-linking`, `ecommerce-content`, `product-schema`, `product-feeds`, `google-merchant-center`, `out-of-stock-products`, `shopify-seo`, `woocommerce-seo`, `amazon-seo`, `etsy-seo`

### AI SEO

`google-ai-overviews`, `google-ai-mode`, `generative-engine-optimization`, `answer-engine-optimization`, `llm-optimization`, `chatgpt-seo`, `perplexity-seo`, `llms-txt`, `ai-crawlers`, `ai-citations`, `ai-visibility`, `entity-seo`, `brand-mentions`, `ai-content`

## Architecture is provisional

The current folder structure is a working hypothesis and research queue, not a permanent information architecture. A folder existing today does not justify keeping it. As topics are researched and written, the graph should freely change to reflect the strongest evidence, clearest entities, and real search intent.

Allowed changes include deleting weak nodes, merging overlapping concepts, renaming entities, moving topics to better parents, splitting distinct intents, and adding entirely new branches. The target is the best possible SEO knowledge graph, not preservation of the original scaffold or a fixed page count.

**Principle:** content and evidence determine the graph; the scaffold does not determine the content.

## Boundary rules

- Give each concept one primary home and use contextual links for cross-cutting relationships instead of duplicating identical topic folders.
- Tool/product entities live under `seo-tools/` even when their demand exceeds parent-category terms.
- Specialized variants can exist under a specialization when their intent is materially different, such as ecommerce internal linking versus general internal linking.
- Folder depth should represent a useful semantic hierarchy, not be manufactured merely to create URLs.

## Related

- [Research Findings](./Research%20Findings.md)
- [Current Plan](./Current%20Plan.md)
- [GitHub SEO Hypothesis](./GitHub%20SEO%20Hypothesis.md)
