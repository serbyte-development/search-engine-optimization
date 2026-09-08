---
summary: "Current implementation state, remaining root research, and publication prerequisites for the SEO repository experiment."
paths:
  - how-google-search-works/
  - seo-fundamentals/
  - keyword-research/
  - technical-seo/
---

# Current Plan

Verified 2026-09-08.

## Current State

- The 13-root initial ontology is locked. [Topical Graph](./topical-graph.md) owns the canonical hierarchy and boundaries.
- `how-google-search-works/` has seven substantive Level 2 pages: crawling, indexing, query understanding, retrieval, ranking, whole-page ranking, and Knowledge Graph.
- Deeper Google mechanism pages are substantive for Topicality, Navboost, Quality/Q*, PageRank, Twiddlers, RankEmbed, and Glue.
- `seo-fundamentals/` is complete at Level 2 with Relevance, Authority, and Information Architecture. No deeper Fundamentals pages are currently justified.
- `keyword-research/` is complete at Level 2. Its root landing page and all five Level 2 children are substantive: Keyword Discovery, Search Demand, Search Intent, Keyword Clustering, and Keyword Selection.
- `technical-seo/` has a substantive root landing page and substantive Crawlability, Indexability, Canonicalization, Redirects and Status Codes, JavaScript SEO, and Structured Data children. One researched Level 2 child remains: Web Performance.
- No placeholder child scaffold exists. New public topic directories are created only when substantive `README.md` content is ready.

## Remaining Work

Research and build the remaining Technical SEO Level 2 page, `web-performance/`. Validate and commit the substantive draft before sending that committed version to the persistent writing-only editor `seo-web-editor-v4`. After Technical SEO, research and build the remaining root graphs from a blank slate:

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

The Structured Data editorial pass from `seo-web-editor-v4` was applied and reviewed against substantive commit `b505a76`; the primary agent preserved the explicit generic-ranking boundary and accepted the remaining writing improvements. Continue using the same editor conversation for Web Performance and subsequent public pages with the same writing-only scope.

## Myth Handoff

Use the persistent myth scout `seo-myth-scout-v1` after each completed editorial pass. The scout reads the finished public page and supporting wiki research, searches Reddit and other practitioner discussion for conflicting recurring beliefs, and returns candidates to the primary agent. The primary agent owns truth validation, the private [SEO Myths](./seo-myths.md) backlog, and any separate public root-page myth commit.

The initial Technical SEO scout pass is complete. The sitemap-indexing myth is published on the Technical SEO root. The Structured Data post-editor pass verified and published the seeded generic-ranking myth; its rich-result-guarantee finding remains a private candidate. The Core Web Vitals seed remains pending the Web Performance research pass; other scout findings remain private candidates until separately approved for publication.

## Working Rule

Research each substantive page with the [Editorial Source Methodology](./editorial-source-methodology.md), write it with [Content Authoring](./content-authoring.md), follow the two-commit [Editorial Agent](./editorial-agent.md) workflow, run the required [SEO Myth Scout](./myth-scout.md) pass after the editorial result is committed, and add child folders only where the evidence supports a distinct reader-facing topic.
