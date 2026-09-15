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
- `on-page-seo/` is complete at Level 2. Its root landing page and all four children are substantive: Page Content & Structure, Titles & Snippets, Internal Linking, and Image SEO. No Level 3 On-Page children are currently justified.
- No placeholder child scaffold exists. New public topic directories are created only when substantive `README.md` content is ready.

## Remaining Work

The On-Page SEO research, editorial, and myth sequence is complete. Research and build the remaining root graphs from a blank slate:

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

The Internal Linking editorial pass from `seo-web-editor-v6` was applied and reviewed against substantive commit `dd2a41f`; the accepted changes preserved factual meaning, citations, evidence boundaries, and the no-Level-3 decision. The Image SEO editorial pass from `seo-web-editor-v6` was applied and accepted against substantive commit `f9b4a8c`; the accepted changes preserved factual meaning, citations, the mechanism-first and source-balanced evidence model, ownership boundaries, and the no-Level-3 decision.

## Myth Handoff

Use the persistent myth scout `seo-myth-scout-v2` after each completed editorial pass. The scout reads the finished public page and supporting wiki research, searches Reddit and other practitioner discussion for conflicting recurring beliefs, and returns candidates to the primary agent. The primary agent owns truth validation, the private [SEO Myths](./seo-myths.md) backlog, and any separate public root-page myth commit.

The Technical SEO myth passes are complete through Web Performance. The sitemap-indexing, structured-data-ranking, and Core Web Vitals ranking-growth myths are published on the Technical SEO root. The Titles & Snippets myth pass is complete: the On-Page SEO root publishes the generated-title-control myth and the meta-description-ranking myth, with the 60-character title rule and rewritten-description-pointless belief verified and retained privately. The Internal Linking myth pass is complete: the root publishes the PageRank-sculpting myth and exact-match internal-anchor myth; fixed internal-link count, fixed placement multiplier, and universal three-click rules are verified and retained privately; first-link-priority and orphan-pages-as-invisible were rejected as standalone myths. The Image SEO myth pass is complete: the root publishes the keyword-or-location-in-every-alt-text myth; image-understanding-without-alt, universal-non-empty-alt, and filename-ranking-lever findings are verified and retained privately; geotagging/EXIF ranking claims are deferred to Local SEO; reused-image penalties and fixed-dimension formulas were rejected as standalone myths. The full On-Page SEO research, editorial, and myth sequence is complete. Content-score formulas, longer-content rules, repeated-boilerplate penalties, rich-result-guarantee, and perfect-PageSpeed-score findings remain private.

## Working Rule

Research each substantive page with the [Editorial Source Methodology](./editorial-source-methodology.md), write it with [Content Authoring](./content-authoring.md), follow the two-commit [Editorial Agent](./editorial-agent.md) workflow, run the required [SEO Myth Scout](./myth-scout.md) pass after the editorial result is committed, and add child folders only where the evidence supports a distinct reader-facing topic.
