---
summary: "Current implementation state, remaining root research, and publication prerequisites for the SEO repository experiment."
paths:
  - how-google-search-works/
  - seo-fundamentals/
  - keyword-research/
  - technical-seo/
---

# Current Plan

Verified 2026-09-06.

## Current State

- The 13-root initial ontology is locked. [Topical Graph](./topical-graph.md) owns the canonical hierarchy and boundaries.
- `how-google-search-works/` has seven substantive Level 2 pages: crawling, indexing, query understanding, retrieval, ranking, whole-page ranking, and Knowledge Graph.
- Deeper Google mechanism pages are substantive for Topicality, Navboost, Quality/Q*, PageRank, Twiddlers, RankEmbed, and Glue.
- `seo-fundamentals/` is complete at Level 2 with Relevance, Authority, and Information Architecture. No deeper Fundamentals pages are currently justified.
- `keyword-research/` is complete at Level 2. Its root landing page and all five Level 2 children are substantive: Keyword Discovery, Search Demand, Search Intent, Keyword Clustering, and Keyword Selection.
- `technical-seo/` has a substantive root landing page and substantive Crawlability and Indexability children. Five researched Level 2 children remain: Canonicalization, Redirects and Status Codes, JavaScript SEO, Structured Data, and Web Performance.
- No placeholder child scaffold exists. New public topic directories are created only when substantive `README.md` content is ready.

## Remaining Work

Research and build the five remaining Technical SEO Level 2 pages one at a time, starting with `canonicalization/`. For each page, validate and commit the substantive draft before sending that committed version to the persistent writing-only editor `seo-web-editor-v4`. After Technical SEO, research and build the remaining root graphs from a blank slate:

- `on-page-seo/`
- `seo-content/`
- `link-building/`
- `local-seo/`
- `seo-strategy/`
- `seo-analytics/`
- `ecommerce-seo/`
- `international-seo/`
- `ai-seo/`

The experiment also still needs an indexing/ranking baseline before publication and observation.

## Editor Handoff

The substantive Indexability draft has completed research and validation. After its baseline commit, send it to `seo-web-editor-v4` for the writing-only pass. Continue using the same editor conversation for subsequent public pages. The editor applies only worthwhile writing or presentation improvements directly to the target README; a no-op is valid. The primary agent reviews the resulting Git diff before the final editorial commit.

## Working Rule

Research each substantive page with the [Editorial Source Methodology](./editorial-source-methodology.md), write it with [Content Authoring](./content-authoring.md), follow the two-commit [Editorial Agent](./editorial-agent.md) workflow, and add child folders only where the evidence supports a distinct reader-facing topic.
