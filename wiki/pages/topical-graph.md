---
summary: "Canonical public SEO ontology: root authority hubs, current Google Search and Fundamentals hierarchy, and ownership boundaries."
paths:
  - README.md
  - how-google-search-works/
  - seo-fundamentals/
  - keyword-research/
  - technical-seo/
  - on-page-seo/
  - seo-content/
  - link-building/
  - local-seo/
  - seo-strategy/
  - seo-analytics/
  - ecommerce-seo/
  - international-seo/
  - ai-seo/
---

# Topical Graph

Verified 2026-09-14.

## Purpose

The public repository is modeled as an SEO site: root folders are primary navigation/topic hubs, second-level folders are subtopic landing pages, and each folder has a `README.md` so GitHub renders content directly on the directory URL.

The locked initial ontology contains 13 root authority hubs. The current Level 2 ontology for `how-google-search-works/` has seven durable children. Six are pipeline or serving boundaries: `crawling/`, `indexing/`, `query-understanding/`, `retrieval/`, `ranking/`, and `whole-page-ranking/`. `knowledge-graph/` is the one cross-cutting Level 2 system because it spans query interpretation and Search features while remaining independently coherent. All seven Level 2 pages are substantive. Deeper mechanism pages now exist for Topicality, Navboost, Quality, PageRank, Twiddlers, RankEmbed, and Glue.

## Root graph

### How Google Search Works
Google-specific discovery, indexing, query understanding, retrieval, relevance, quality, ranking, interaction, and result systems.

Current Level 2 ontology:

`crawling`, `indexing`, `query-understanding`, `retrieval`, `ranking`, `whole-page-ranking`, `knowledge-graph`

Level 2 uses durable pipeline/serving boundaries or independently coherent cross-stage Google systems. URL discovery stays inside `crawling`; post-fetch processing and canonical/index construction stay inside `indexing`; web-result re-ranking stays inside `ranking`. `whole-page-ranking` owns Tangram's page-level ranking and organization across web results and other Search features, while feature-specific generation/ranking remains with the relevant Search system. Remedies evidence ties Tangram/Glue to AI Overview triggering; broader AI-mediated retrieval, generation, ranking, and optimization remain under `ai-seo/`. This repository models `knowledge-graph` outside the serial pipeline because disclosed behavior spans traditional search and visible Search features.

Named mechanisms stay nested under their primary owner when evidence supports that assignment. Current substantive deeper pages are `retrieval/rankembed/`, `ranking/topicality/`, `ranking/navboost/`, `ranking/quality/`, `ranking/quality/pagerank/`, `ranking/twiddlers/`, and `whole-page-ranking/glue/`. QBST, RankBrain, and DeepRank remain beneath Ranking conceptually without standalone pages. PageRank belongs beneath Ranking Quality. Tangram/Tetris remains represented by the Whole-Page Ranking parent because a dedicated child would currently duplicate that landing page. Cross-stage behavior is linked contextually from secondary stages rather than creating duplicate homes.

### SEO Fundamentals
Shared conceptual layer beneath the SEO disciplines. The current Level 2 ontology is `relevance`, `authority`, and `information-architecture`; all three pages are substantive and currently have no justified children. `authority` covers link-derived/source-level authority concepts rather than Google's broader quality system. `information-architecture` covers conceptual resource organization, hierarchy, relationships, overlap, consolidation, and identity; implementation stays in the relevant discipline roots. Search intent and demand stay primarily with Keyword Research; Google ranking mechanisms stay under How Google Search Works; operating workflow stays in SEO Strategy.

### Keyword Research
Discovery, characterization, grouping, evaluation, and selection of search-demand opportunities.

Current Level 2 ontology:

`keyword-discovery`, `search-demand`, `search-intent`, `keyword-clustering`, `keyword-selection`

Keyword Research ends at the search-opportunity decision. `keyword-discovery` finds candidate searches and audience language; `search-demand` measures how much, where, and when people search; `search-intent` analyzes the need or task behind a search; `keyword-clustering` groups related queries into research objects; `keyword-selection` evaluates and selects search opportunities using demand, intent fit, SERP evidence, feasibility, business value, and uncertainty.

`keyword-discovery` is substantive. Its current scope covers candidate generation from first-party search data, Google query surfaces, competitor search footprints, audience language, third-party databases, and assisted expansion. It has no justified Level 3 children yet.

`search-demand` is substantive. Its current scope covers search volume, query-frequency distribution, seasonality and temporal change, geography, close-variant scope, first-party observed demand, and measurement uncertainty. It has no justified Level 3 children yet.

`search-intent` is substantive. Its current scope covers query interpretation versus user task, intent taxonomies, mixed intent, context, reformulations, SERP evidence, and confidence. It has no justified Level 3 children yet.

`keyword-clustering` is substantive. Its current scope covers lexical and semantic similarity, intent evidence, SERP overlap, reformulations, query-document relationships, embedding-based grouping, ambiguity, and confidence. It has no justified Level 3 children yet.

`keyword-selection` is substantive. Its current scope covers relevance and intent gates, demand, organic click and traffic opportunity, site-relative ranking feasibility, business value, evidence confidence, and pursue/reject/defer decisions. Keyword difficulty and other proprietary opportunity metrics remain subordinate inputs rather than standalone children.

Query-to-URL mapping is not a Keyword Research ontology boundary. Information Architecture owns the decision to create, reuse, split, merge, or consolidate resources. SEO Strategy owns portfolio-level prioritization and resource allocation. SERP analysis, competitor research, long-tail keywords, keyword difficulty, and research tools remain methods or subordinate concepts unless later evidence justifies deeper pages.

### Technical SEO
Technical systems that affect discovery, interpretation, indexing, and delivery.

Current Level 2 ontology:

`crawlability`, `indexability`, `canonicalization`, `redirects-and-status-codes`, `javascript-seo`, `structured-data`, `web-performance`

Technical SEO owns publisher-side search participation and delivery controls. Crawlability handles discovery/access and crawl efficiency; Indexability handles index directives and eligibility; Canonicalization implements preferred representative URL signals; Redirects and Status Codes handles HTTP behavior and URL lifecycle signaling; JavaScript SEO handles rendered search-visible output; Structured Data handles machine-readable Search markup; Web Performance handles delivery performance and Core Web Vitals.

The root landing page and all seven Level 2 children are substantive. `crawlability`, `indexability`, `canonicalization`, `redirects-and-status-codes`, `javascript-seo`, `structured-data`, and `web-performance` currently have no Level 3 children.

Resource identity and conceptual site structure remain with Information Architecture. Google's own crawling, rendering, indexing, duplicate clustering, and canonical selection mechanisms remain under How Google Search Works. Hreflang remains primarily International SEO. Technical audits, site migrations, crawl budget, XML sitemaps, robots.txt, faceted navigation, and mobile-first implementation remain workflows or subordinate concepts unless later evidence justifies deeper pages.

### On-Page SEO
Document-level relevance and presentation.

Current Level 2 ontology:

`page-content-and-structure`, `titles-and-snippets`, `internal-linking`, `image-seo`

On-Page SEO owns publisher-controlled implementation inside individual pages after the search opportunity and resource decision exist. Page Content & Structure handles visible body text, headings, sections, terminology, prominence, and local semantic organization. Titles & Snippets handles publisher inputs to organic title-link and snippet presentation. Internal Linking handles page-level anchor text, surrounding context, placement, and crawlable link presentation. Image SEO handles page-level visual relevance, alt text, nearby context, captions, and image integration.

Keyword Research owns target selection. Information Architecture owns resource identity, hierarchy, and conceptual relationships. SEO Content owns planning, creation, editorial quality, topical coverage, and maintenance. Technical SEO owns crawl/index controls, canonicalization, rendering, structured data, and delivery performance. How Google Search Works owns lexical/semantic retrieval, term weighting, passage systems, topicality, freshness mechanisms, and ranking.

The root landing page, `page-content-and-structure`, `titles-and-snippets`, and `internal-linking` are substantive. Page Content & Structure, Titles & Snippets, and Internal Linking currently have no Level 3 children. `image-seo` remains uncreated until its substantive landing page is ready. URL optimization, semantic SEO, meta tags, headings, title tags, snippets, freshness, E-E-A-T, keyword density, schema, and page experience do not currently justify separate On-Page Level 2 branches. Video SEO remains deferred for later specialization research.

### Link Building
External linking, anchors, authority acquisition, and link relationships.

### SEO Content
Content planning, creation, maintenance, and topical coverage.

### Local SEO
Local-search visibility and location-specific search ecosystems.

### SEO Strategy
Planning, prioritization, testing, roadmaps, and strategic decisions.

### SEO Analytics & Measurement
Observing, attributing, evaluating, and reporting organic-search performance.

### Ecommerce SEO
Search optimization for ecommerce catalogs, products, categories, feeds, and marketplaces.

### International SEO
Multilingual, multiregional, localization, targeting, and international architecture.

### AI SEO
Visibility and optimization across AI-mediated search and answer systems, including GEO/AEO.

## Root architecture is locked; child architecture is provisional

The 13 roots are the locked initial authority ontology and should remain stable during normal child research. A root may still change if substantial evidence shows the top-level model is wrong.

Below the root layer, no placeholder folder scaffold exists. Level 2 folders are created only after research locks their entities and substantive landing-page content is ready.

Future child research may add, merge, split, move, or reject candidate topics freely. The target is the best possible SEO knowledge graph, not recovery of the previous scaffold or a fixed page count.

**Principle:** content and evidence determine the graph; the scaffold does not determine the content.

## Boundary rules

- Give each concept one primary home and use contextual links for cross-cutting relationships instead of duplicating identical topic folders.
- Tool/product entities are cross-cutting. Give them a primary home under the discipline they support when appropriate, or surface them through a later cross-cutting index; query volume alone does not make `seo-tools/` an authority root.
- Specialized variants can exist under a specialization when their intent is materially different, such as ecommerce internal linking versus general internal linking.
- Folder depth should represent a useful semantic hierarchy, not be manufactured merely to create URLs.
