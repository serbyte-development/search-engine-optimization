---
summary: "Current implementation state, remaining root research, and publication prerequisites for the SEO repository experiment."
paths:
  - how-google-search-works/
  - seo-fundamentals/
  - keyword-research/
  - technical-seo/
  - on-page-seo/
---

# Current Plan

Verified 2026-09-14.

## Current State

- The 13-root initial ontology is locked. [Topical Graph](./topical-graph.md) owns the canonical hierarchy and boundaries.
- `how-google-search-works/` has seven substantive Level 2 pages: crawling, indexing, query understanding, retrieval, ranking, whole-page ranking, and Knowledge Graph.
- Deeper Google mechanism pages are substantive for Topicality, Navboost, Quality/Q*, PageRank, Twiddlers, RankEmbed, and Glue.
- `seo-fundamentals/` is complete at Level 2 with Relevance, Authority, and Information Architecture. No deeper Fundamentals pages are currently justified.
- `keyword-research/` is complete at Level 2. Its root landing page and all five Level 2 children are substantive: Keyword Discovery, Search Demand, Search Intent, Keyword Clustering, and Keyword Selection.
- `technical-seo/` is complete at Level 2. Its root landing page and all seven children are substantive: Crawlability, Indexability, Canonicalization, Redirects and Status Codes, JavaScript SEO, Structured Data, and Web Performance. No Level 3 Technical SEO children are currently justified.
- `on-page-seo/` has a substantive root landing page plus substantive Page Content & Structure and Titles & Snippets children. Its remaining researched Level 2 children are Internal Linking and Image SEO; those public directories remain uncreated until each landing page is substantive.
- No placeholder child scaffold exists. New public topic directories are created only when substantive `README.md` content is ready.

## Remaining Work

Research and build the two remaining On-Page SEO Level 2 pages one at a time, starting with `internal-linking/`, followed by `image-seo/`. After On-Page SEO, research and build the remaining root graphs from a blank slate:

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

The Page Content & Structure editorial pass from `seo-web-editor-v5` was applied and reviewed against substantive commit `b6b4832`; its changes preserved factual meaning, citations, evidence boundaries, and the no-Level-3 decision. The 2026-09-12 connector reset made that editor conversation unavailable. Titles & Snippets now has an accepted substantive draft with no Level 3 split. Its writing-only editorial pass remains pending after the root baseline commit. Initialize a replacement persistent editor from [Editorial Agent](./editorial-agent.md) before that pass.

## Myth Handoff

Use the persistent myth scout `seo-myth-scout-v2` after each completed editorial pass. The scout reads the finished public page and supporting wiki research, searches Reddit and other practitioner discussion for conflicting recurring beliefs, and returns candidates to the primary agent. The primary agent owns truth validation, the private [SEO Myths](./seo-myths.md) backlog, and any separate public root-page myth commit.

The Technical SEO myth passes are complete through Web Performance. The sitemap-indexing, structured-data-ranking, and Core Web Vitals ranking-growth myths are published on the Technical SEO root. The On-Page SEO root now publishes fixed keyword density, E-E-A-T as a ranking factor, content agnosticism, and mandatory exact-match placement as myths. The Titles & Snippets myth pass remains pending until its editorial pass is complete. Content-score formulas, longer-content rules, repeated-boilerplate penalties, title-length, meta-description-ranking, exact-match internal-anchor, and keyword-stuffed-alt-text findings remain private candidates. The rich-result-guarantee and perfect-PageSpeed-score findings also remain private.

## Working Rule

Research each substantive page with the [Editorial Source Methodology](./editorial-source-methodology.md), write it with [Content Authoring](./content-authoring.md), follow the two-commit [Editorial Agent](./editorial-agent.md) workflow, run the required [SEO Myth Scout](./myth-scout.md) pass after the editorial result is committed, and add child folders only where the evidence supports a distinct reader-facing topic.
