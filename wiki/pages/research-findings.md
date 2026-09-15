---
summary: "Durable research conclusions behind the repository ontology, GitHub-site hypothesis, and placement of SEO and Google Search concepts."
paths:
  - README.md
  - how-google-search-works/
  - seo-fundamentals/
  - keyword-research/
  - technical-seo/
  - on-page-seo/
---

# Research Findings

Verified 2026-09-14.

## GitHub as Site Architecture

Google's public crawling guidance supports crawlable links, descriptive anchors, and logical page relationships as useful discovery and interpretation signals. That supports testing GitHub folders, directory READMEs, breadcrumbs, and contextual links as website-like information architecture. It does not establish that GitHub directory structure itself creates a ranking advantage.

The experiment should expect long-tail and subtopic visibility before competing for broad head terms.

## Ontology Principles

- Query demand is a naming and prioritization signal, not the rule that determines hierarchy.
- Durable, independently coherent SEO domains outrank product/tool search volume when choosing authority roots.
- Tools are cross-cutting entities rather than a dedicated root.
- Cross-cutting concepts get one primary home and contextual links from related branches.
- Content and evidence determine the graph; inherited scaffolding does not.

These principles produced the locked 13-root initial ontology documented in [Topical Graph](./topical-graph.md).

## SEO Fundamentals Boundary

A blank-slate review replaced the earlier `relevance × authority` shorthand with a broader SEO system. Only three cross-disciplinary concepts currently justify standalone Fundamentals pages: Relevance, Authority, and Information Architecture.

Google-specific mechanisms remain under How Google Search Works. Search demand and intent research belong under Keyword Research. Page/content implementation belongs under On-Page SEO and SEO Content.

## How Google Search Works Boundary

Fresh primary-source research initially produced a flatter list mixing pipeline stages with internal mechanisms. Drafting exposed the abstraction mismatch.

The durable Level 2 model is six pipeline/serving boundaries plus Knowledge Graph: crawling, indexing, query understanding, retrieval, ranking, whole-page ranking, and Knowledge Graph. Named mechanisms nest under their primary owner: RankEmbed under Retrieval; Topicality, Navboost, Quality/Q*, PageRank, and Twiddlers under Ranking; Glue under Whole-Page Ranking.

Mechanisms receive standalone pages only when evidence supports a distinct reader-facing system. Tangram/Tetris remains represented by the Whole-Page Ranking parent because a separate child would currently duplicate that page.

## Keyword Research Boundary

Blank-slate research produced five durable Level 2 concepts: Keyword Discovery, Search Demand, Search Intent, Keyword Clustering, and Keyword Selection.

The central boundary is the search opportunity. Keyword Research discovers queries, measures demand, infers intent, groups related queries, and selects opportunities. Information Architecture then decides what resources should exist and how they should relate. This keeps query-to-URL mapping, resource overlap, consolidation, and cannibalization decisions out of the Keyword Research ontology.

Google's own data products reinforce the need to separate measurement types. Keyword Planner averages searches for a keyword and close variants and reports paid-advertiser competition. Google Trends reports normalized relative interest from a sampled dataset. Search Console reports queries that intersect a property's observed Search visibility while omitting anonymized and some lower-priority rows. No one source is a complete measure of search demand.

Search intent is contextual. Google research documents query reformulation, intent-based query-refinement clustering, multi-query search tasks, and intent shifts over time. Court-released Pandu Nayak testimony separately shows the same literal query carrying different likely intent by device. Fixed intent labels are useful analytical categories rather than universal Search-system buckets.

Current practitioner research consistently treats opportunity selection as multi-dimensional. Demand, intent fit, SERP composition, ranking feasibility, traffic or click opportunity, and business value all contribute. Third-party keyword-difficulty scores remain proprietary estimates and should be explained through their documented methodology rather than treated as Google metrics.

A second pass through patents, Content Warehouse, Search Quality Rater Guidelines, broader court evidence, and independent search research strengthened the five-node model without adding another Level 2 concept. Google patents support query-log frequency and co-occurrence for suggestions, session and click evidence for query grouping, and contextual intent inference. Content Warehouse exposes query counts, impression estimates, long-click counts, and query-document interaction counts. Court evidence directly defines tail queries as individually rare but collectively significant and shows device, location, and freshness changing the value and interpretation of query data.

The additional evidence changes the treatment of several subordinate concepts. Long-tail queries are a genuine search-demand distribution concept rather than merely industry terminology. Search context is cross-cutting evidence across Search Demand and Search Intent. Query clustering is best modeled as a multi-signal inference problem rather than a fixed SERP-overlap formula. None of these findings currently justify another Level 2 child.

The Search Demand depth pass further separates demand magnitude from the broader demand profile. Keyword Planner, Trends, and Search Console operate over different populations and aggregation rules; monthly averages can hide seasonality and spikes; Trends regional scores are relative rather than absolute; close-variant grouping can change the unit being measured; and Search Console observes only demand intersecting a property's visibility. The durable model is magnitude plus distribution, time, geography, query scope, and uncertainty. Traffic potential remains a selection problem rather than a demand metric.

The Search Intent depth pass reinforces that intent is an inference about a query in context. Court testimony shows the same literal query carrying different likely needs by device. Google research, patents, rater guidance, internal semantic-parsing schemas, and independent search-log research all support ambiguity, reformulation, mixed needs, location, session context, and temporal change. The familiar informational, navigational, commercial, and transactional labels remain useful practitioner shorthand rather than a disclosed universal Google taxonomy.

The Keyword Selection depth pass confirms that opportunity selection is a publisher decision layer rather than a Google mechanism. Demand, intent fit, click opportunity, ranking feasibility, and business value answer different questions and should remain separate evidence dimensions. Google engineer evidence and internal artifacts show a multi-signal ranking system, while Google click research shows that clicks are affected by position, examination, SERP layout, and direct-on-SERP satisfaction. Third-party keyword difficulty and traffic-potential scores are therefore useful proxies rather than ground truth. The durable output is a pursue, reject, or defer decision with explicit confidence and rationale; portfolio sequencing remains with SEO Strategy.

The Keyword Clustering depth pass strengthens the multi-signal model. Google research and patents combine session transitions and clicked-document relationships to group query refinements by likely information need, while independent search research corroborates reformulation, shared-click, and learned-intent representations. Current practitioner tools often reduce this into SERP overlap or semantic clustering. Those are useful signals, but no evidence supports one universal threshold. A query cluster remains a research object; resource identity belongs to Information Architecture.

## Technical SEO Boundary

Blank-slate Technical SEO research produced seven durable Level 2 concepts: Crawlability, Indexability, Canonicalization, Redirects and Status Codes, JavaScript SEO, Structured Data, and Web Performance.

The central boundary is publisher implementation. How Google Search Works owns Google's crawler, renderer, indexing pipeline, duplicate clustering, and canonical selection mechanisms. Technical SEO owns the controls and delivery behavior publishers use to expose resources to those systems. Information Architecture owns resource identity and conceptual hierarchy before canonical, redirect, parameter, or duplicate-control implementation begins.

The evidence supports separating crawlability from indexability because Google explicitly distinguishes crawler access from index exclusion. Canonicalization is also distinct from indexability because it resolves preferred representatives among duplicate or highly similar resources rather than merely deciding whether a resource is eligible for the searchable corpus. HTTP status behavior and redirects form a coherent URL-lifecycle layer used for successful responses, removals, moves, and migrations.

JavaScript SEO remains independently coherent because rendering can change visible content, links, metadata, canonical signals, structured data, and indexability at once. Structured Data also clears the standalone threshold through dedicated Search feature requirements, machine-readable semantics, validation, and a substantial Google/Schema.org implementation surface. Web Performance remains durable above individual Core Web Vitals metrics because Google can change the metric set while technical delivery performance remains the underlying system.

High-demand terms such as XML sitemaps, technical audits, canonical tags, crawl budget, and Core Web Vitals influenced naming and depth but did not determine hierarchy. XML sitemaps, robots.txt, crawl budget, and log analysis remain under Crawlability; technical audits and site migrations remain cross-cutting workflows; hreflang stays primarily International SEO; site architecture stays with Information Architecture.

Root-page drafting retained the seven areas while making their interactions explicit. Crawl blocking can prevent a noindex rule from being read; rendering can affect content and canonical or structured-data output; preferred canonical signals remain subject to Google's selection. Verification distinguishes live delivery from Google's indexed state and field performance from lab diagnostics. These interactions support a symptom-led audit workflow without turning the ontology into a claimed Google execution sequence. The detailed source review is preserved in [Technical SEO](./technical-seo.md).

The Indexability depth pass confirms that publisher eligibility and Google's eventual index selection are separate problems. Current Google requirements make crawl access, a successful response, and indexable content minimum gates without guaranteeing inclusion. `noindex` must remain fetchable to be processed; authentication is the appropriate boundary for private resources; URL Inspection's live state remains distinct from Google's stored indexed state. Search Console's `Crawled - currently not indexed` status can persist after publisher controls are correct, so selective inclusion remains with How Google Search Works / Indexing rather than becoming a Technical SEO control. No Indexability Level 3 child is currently justified.

The Canonicalization depth pass confirms three separate ownership layers. Information Architecture decides whether multiple URLs represent one resource; Technical SEO implements coherent preferred-representative signals; Google's indexing systems cluster duplicates and retain final canonical selection. Current Google guidance identifies redirects and `rel="canonical"` as strong signals and sitemap inclusion as weaker, with consistent internal links and localization reinforcing the preferred URL. Canonicalization is therefore a signal-alignment discipline rather than a deindexing or crawl-block mechanism. JavaScript, migrations, regional variants, and unexpected cross-domain selections create implementation failure modes, but none currently justify a Level 3 child.

The Redirects and Status Codes depth pass confirms that HTTP responses are the publisher's URL-lifecycle contract. Permanent redirects communicate durable moves; temporary redirects preserve the source relationship; `4xx` responses represent unavailable resources; `5xx` and `429` represent temporary server failure. Soft 404s usually arise when response semantics conflict with the actual resource state. Redirect chains, loops, migration mappings, and server-error recovery are implementation and diagnostic concerns inside this same domain, so no Level 3 child is currently justified.

The JavaScript SEO depth pass confirms that rendering creates a second publisher-controlled page state between the initial response and Google's later indexing decisions. Search-visible content, links, metadata, robots directives, canonicals, structured data, and route state can all change during client execution. Current Google documentation supports client-side rendering while identifying additional dependencies around resources, browser state, routing, interactions, and rendered output. SSR, static rendering, hydration, SPA routing, framework-specific implementations, lazy loading, and rendering diagnostics remain parts of one coherent JavaScript SEO domain, so no Level 3 child is currently justified.

The Structured Data depth pass confirms that the durable domain is machine-readable Search-feature implementation rather than a ranking lever. Google directly states that structured data by itself is not a generic ranking factor, and its policies state that structured-data manual actions affect rich-result eligibility without changing ordinary web ranking. Schema.org is broader than Google's supported Search features, eligible markup does not guarantee display, and Search feature support can be retired independently of ranking. Google Dataset Search research also shows that publisher markup is useful structured evidence whose factual accuracy still requires validation. Product, LocalBusiness, Article, Recipe, JobPosting, JSON-LD, rich-result diagnostics, and feature-specific policies remain parts of one Structured Data domain, so no Level 3 child is currently justified.

The Web Performance depth pass confirms that Core Web Vitals are a real-user measurement layer inside a broader delivery-performance system. Google explicitly says CWV are used by ranking systems, and Content Warehouse Volt structures independently document field CWV data used for ranking changes; neither source discloses practical weight. Current Google guidance says perfect scores pursued purely for SEO can be poor use of time, while practitioner and independent evidence finds ranking effects small or difficult to isolate. Field data should establish the real-user problem, lab tools should diagnose the bottleneck, and business outcomes often provide the stronger prioritization case. LCP, INP, CLS, PageSpeed Insights, TTFB, RUM, caching, image/resource delivery, JavaScript cost, and performance budgets remain parts of one Web Performance domain, so no Level 3 child is currently justified.

## On-Page SEO Boundary

Blank-slate On-Page SEO research produced four durable Level 2 concepts: Page Content & Structure, Titles & Snippets, Internal Linking, and Image SEO. The central boundary is page-level publisher expression after Keyword Research selects an opportunity and Information Architecture defines the resource. SEO Content owns planning, creation, quality, coverage, and maintenance; Technical SEO owns machine/delivery controls; Google-specific weighting, semantic retrieval, topicality, passage systems, and ranking remain under How Google Search Works.

The evidence supports grouping body text, headings, sections, terminology, prominence, and semantic document organization into Page Content & Structure. Titles and snippets form one Search-result-facing system because Google generates title links and query-dependent snippets from multiple publisher inputs. Internal Linking clears the standalone threshold through strong public guidance, court evidence, Content Warehouse anchor structures, and substantial practitioner implementation depth. Image SEO clears the threshold through dedicated Google Images guidance, a distinct Search surface, page-level visual semantics, and strong query demand. URL optimization, semantic SEO, meta tags, freshness, E-E-A-T, keyword density, schema, and page experience remain subordinate or owned elsewhere. Video SEO is deferred pending broader specialization research.

The Page Content & Structure depth pass confirms one integrated document system with no current Level 3 split. Court evidence establishes Body terms as fundamental query-relevance evidence while learned systems add semantic query-document matching. Current Google guidance explicitly rejects fixed word counts and ideal heading-count/order formulas, and supplies no first-100-words, keyword-density, entity-count, TF-IDF, or third-party content-score target. Internal artifacts and historical patents show substantial representation of headings, sections, document regions, boilerplate, entities, originality, and content-derived quality, while current weights remain undisclosed. Controlled field experiments show context-dependent gains and inconclusive results from heading, structure, prominence, and content changes. Headings, semantic terminology, boilerplate, word count, and optimization scores therefore remain sections inside Page Content & Structure.

The Titles & Snippets depth pass confirms one integrated Search-result presentation system with no current Level 3 split. Google documents title links as generated from multiple publisher and web sources, including the HTML title, visible title, headings, prominent text, `og:title`, anchors, incoming links, and `WebSite` structured data. Google documents width-based truncation with no fixed title character limit. Snippets remain query-dependent and primarily derive from visible page content, with meta descriptions available as optional snippet inputs. `nosnippet`, `max-snippet`, and `data-nosnippet` provide explicit presentation controls. Publisher inputs stay under On-Page SEO while Google's title and snippet generation remain under How Google Search Works.

The Internal Linking depth pass confirms one page-level relationship implementation system with no current Level 3 split. Google documents crawlable `<a href>` links, descriptive anchors, useful surrounding context, connected important pages, and no fixed ideal link count. Court evidence and Content Warehouse establish anchors as relevance evidence and expose detailed anchor context, locality, fragments, ordering, and PageRank-related data, while current weights remain undisclosed. Internal links can support discovery, relationship context, and relative importance at the same time. Repeated anchors are normal, and current evidence supports no universal three-click rule, exact-match ratio, first-link rule, or placement multiplier. Controlled tests show positive and inconclusive outcomes across different sites and templates, supporting relationship-driven implementation and site-specific testing.

The Image SEO depth pass confirms one integrated page-level visual-semantics system with no current Level 3 split. The strongest model comes from triangulation across source families: court evidence establishes Image Search as a distinct interaction and ranking surface; Content Warehouse exposes image-specific selection, canonical IDs, near-duplicate clustering, visual regions, OCR, query associations, quality fields, and click signals; Google patents and research document visual similarity, representative-image selection, clustering, canonical-image selection, and hybrid text-plus-visual retrieval. Public Google documentation then supplies the publisher implementation contract for contextual alt text, nearby page text, image links, filenames, metadata, and technical eligibility. Alt text is one semantic and accessibility input inside that broader system. Filenames are low-priority clues, embedded metadata mainly supports rights and provenance, and crawl access, discovery, rendering, lazy loading, structured data, and delivery remain Technical SEO responsibilities.
