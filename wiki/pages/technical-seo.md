---
summary: "Research synthesis for Technical SEO: Level 2 ontology, publisher-side search participation controls, implementation boundaries, and supporting evidence."
paths:
  - technical-seo/
---

# Technical SEO

Verified 2026-09-04.

## Scope

Technical SEO owns the publisher-side systems that determine whether search engines can discover, access, render, interpret, index, consolidate, and efficiently serve a site's resources.

The boundary is implementation. How Google Search Works explains Google's crawling and indexing mechanisms. Information Architecture decides what resources should exist and which URLs represent the same or different resources. Technical SEO implements the controls and delivery behavior that expose those decisions to search engines.

The working system is:

`discover and access URLs → control index participation → resolve duplicate URL signals → return correct HTTP behavior → render accessible content → expose structured machine-readable data → deliver performant pages`

## Current Level 2 Ontology

Seven concepts justify durable standalone coverage:

1. `crawlability/`
2. `indexability/`
3. `canonicalization/`
4. `redirects-and-status-codes/`
5. `javascript-seo/`
6. `structured-data/`
7. `web-performance/`

No public child directories should be created until each landing page is substantive.

## Crawlability

Crawlability owns publisher controls and site behavior that determine whether search crawlers can discover and fetch URLs efficiently.

Substantive coverage includes:

- crawlable internal links and URL discovery
- `robots.txt`
- XML sitemaps as discovery hints
- crawl traps and unbounded URL spaces
- faceted-navigation crawl controls
- crawl budget and crawl efficiency for large or rapidly changing sites
- server availability and crawler access
- log-file analysis as a diagnostic method

Google's public documentation treats URL discovery, robots controls, sitemaps, crawler access, and crawl efficiency as related implementation concerns. Court evidence independently documents the resource cost of crawling and the ability of publishers to control crawler access. Google-assigned sitemap patents describe discovery and scheduling mechanisms using sitemap information and document-change signals.

How Google Search Works / Crawling owns Google's crawler behavior and scheduling mechanisms. Technical SEO / Crawlability owns what the publisher exposes and controls.

## Indexability

Indexability owns publisher-side eligibility and directives that determine whether fetched resources can be considered for Google's searchable index.

Substantive coverage includes:

- `noindex` through robots meta and `X-Robots-Tag`
- supported and indexable content responses
- authentication and access barriers
- indexing diagnostics
- accidental deindexing controls
- the distinction between crawl blocking and index exclusion

Google's current technical requirements separate crawler access, successful HTTP responses, and indexable content as minimum technical conditions for Search eligibility. Google also explicitly documents that a `noindex` directive must be crawlable for Google to see it. Blocking a URL in `robots.txt` and excluding it from indexing are therefore different technical controls.

Canonicalization stays separate because it asks which representative URL should be selected among duplicate or highly similar resources. Indexability asks whether a resource can participate in the searchable corpus at all.

## Canonicalization

Canonicalization owns implementation of preferred-URL signals for duplicate or highly similar resources.

Substantive coverage includes:

- `rel="canonical"`
- redirect and sitemap canonical signals
- internal-link consistency around canonical URLs
- conflicting canonical signals
- protocol, hostname, parameter, and duplicate URL variants
- diagnosing Google-selected versus user-declared canonicals

Google describes canonicalization as duplicate clustering followed by canonical selection. Publishers can provide signals through redirects, canonical elements, sitemap inclusion, and internal linking, while Google retains final selection.

Information Architecture owns the conceptual decision that two URLs represent the same resource or genuinely different resources. Technical SEO implements preferred representative signals after that identity decision exists.

## Redirects and Status Codes

This branch owns HTTP response behavior and URL lifecycle signaling.

Substantive coverage includes:

- successful `2xx` responses
- permanent and temporary `3xx` redirects
- `4xx` and `5xx` behavior
- soft 404s
- redirect chains and loops
- protocol, host, domain, and path migrations
- URL-change mappings
- server response diagnostics

Google's technical requirements explicitly require working HTTP responses for indexing eligibility, and its status-code documentation gives different Search behavior to successful, redirected, unavailable, and server-error responses. Site-move guidance makes redirects, canonicals, sitemaps, internal links, and monitoring part of a coordinated migration workflow.

Site migrations remain a workflow rather than a Level 2 concept because they combine several Technical SEO systems rather than define a separate mechanism.

## JavaScript SEO

JavaScript SEO owns technical implementation for sites whose search-visible content, links, metadata, or navigation depends on client-side execution.

Substantive coverage includes:

- rendering and Web Rendering Service behavior
- client-side rendering, server-side rendering, and prerendering
- JavaScript-generated content and links
- SPA URL handling and History API behavior
- JavaScript-generated metadata, canonicals, and structured data
- lazy loading and rendered-resource access
- raw HTML versus rendered HTML diagnostics

Google's JavaScript documentation and Martin Splitt's engineering material establish a distinct crawl-render-index workflow for JavaScript-dependent pages. Google can render JavaScript with Chromium, but rendering introduces additional dependencies and failure modes compared with directly parseable server HTML.

JavaScript SEO cross-cuts crawlability, indexability, canonicalization, and structured data, but it remains independently coherent because the rendering layer can change all of them at once.

## Structured Data

Structured Data owns publisher implementation of machine-readable markup used by Google to understand eligible page information and support Search features.

Substantive coverage includes:

- Schema.org vocabulary used by Google Search
- JSON-LD, Microdata, and RDFa implementation
- required and recommended properties for Search features
- markup validation and debugging
- structured-data generation through JavaScript
- feature eligibility and manual-action boundaries
- general implementation patterns shared across verticals

Google states that structured data provides explicit clues about page meaning and can make pages eligible for supported rich-result experiences. Valid markup does not guarantee a Search feature. Current feature retirements also show that individual Search appearances are less durable than the underlying structured-data implementation discipline.

Vertical-specific applications can live primarily in the relevant specialization. Product markup can receive deeper treatment in Ecommerce SEO; local-business markup can receive deeper treatment in Local SEO. General implementation remains here.

## Web Performance

Web Performance owns technical delivery performance that materially affects user experience and Search, including Core Web Vitals.

Substantive coverage includes:

- Largest Contentful Paint (LCP)
- Interaction to Next Paint (INP)
- Cumulative Layout Shift (CLS)
- field versus lab measurement
- server response and resource-loading performance
- rendering and main-thread cost
- performance diagnostics and remediation
- the limits of performance as a ranking consideration

Google currently states that Core Web Vitals are used by ranking systems while also clarifying that there is no single page-experience ranking signal. The durable ontology concept is therefore Web Performance rather than a branch named only after the current Core Web Vitals metrics.

Core Web Vitals has stronger direct query demand and should be prominent on the eventual public page, but the metrics and thresholds can change while web delivery performance remains the underlying technical domain.

## Shared Workflows and Methods That Stay on the Parent

Several important Technical SEO topics cut across multiple children:

- **Technical SEO audits** inspect all Technical SEO systems and are a workflow rather than a mechanism.
- **Site migrations** coordinate redirects, canonicals, sitemaps, internal links, crawl access, and monitoring.
- **Log-file analysis** is primarily a crawlability diagnostic method.
- **Search Console and crawler tools** are cross-cutting implementations and data sources.
- **Faceted navigation** combines crawl-space control, canonicalization, URL design, and often JavaScript. Its general technical treatment begins under Crawlability; ecommerce-specific facet architecture belongs with Ecommerce SEO where appropriate.
- **URL structure** crosses Information Architecture and technical implementation. Resource hierarchy and identity belong to Information Architecture; parameter syntax, crawling behavior, redirects, and canonical signals belong in the relevant Technical SEO branches.

## Boundaries

| Neighbor | Technical SEO owns | Neighbor owns |
| --- | --- | --- |
| **How Google Search Works / Crawling** | Publisher crawl access, discovery implementation, crawl traps, sitemaps, robots controls | Google's crawler architecture, scheduling, fetching, and discovery mechanisms |
| **How Google Search Works / Indexing** | Index directives, rendering implementation, canonical signals, technical eligibility | Google's document processing, duplicate clustering, canonical selection, and searchable representations |
| **Information Architecture** | Technical implementation of URL and duplicate decisions | Resource identity, hierarchy, conceptual relationships, overlap, split/merge decisions |
| **On-Page SEO** | Machine and delivery implementation around the document | Page-level relevance, titles, headings, body content, links, semantics, and presentation |
| **SEO Content** | Technical accessibility and machine-readable delivery | Editorial planning, content creation, maintenance, and topical coverage |
| **International SEO** | General technical mechanisms | Hreflang strategy, language/region targeting, localization, and international architecture |
| **Ecommerce SEO** | General crawl, canonical, rendering, structured-data, and performance mechanisms | Catalog-specific facets, products, categories, feeds, and ecommerce implementation strategy |
| **AI SEO** | Baseline Search eligibility and technical access | AI-specific discovery, retrieval, citations, answer surfaces, and generative visibility |

## Concepts Rejected as Level 2

- `xml-sitemaps/`: important discovery mechanism inside Crawlability.
- `robots-txt/`: crawler-access control inside Crawlability.
- `crawl-budget/`: large-site crawl-efficiency concept inside Crawlability.
- `faceted-navigation/`: cross-cutting implementation pattern rather than a universal standalone mechanism; general treatment begins under Crawlability.
- `site-migrations/`: coordinated Technical SEO workflow spanning several branches.
- `technical-seo-audit/`: diagnostic workflow across the entire root.
- `mobile-seo/`: mobile-first indexing is now the universal indexing model; mobile parity affects Indexability, JavaScript SEO, Structured Data, and Web Performance rather than forming one separate technical system.
- `page-experience/`: broader than technical implementation and no longer described by Google as one ranking signal. Web Performance owns the technical performance layer.
- `https/`: protocol/security implementation is important but does not justify a standalone Technical SEO domain.
- `hreflang/`: primary home is International SEO.
- `site-architecture/`: conceptual organization and resource identity belong to Information Architecture.
- `seo-tools/`: tools are cross-cutting implementations rather than ontology concepts.

## Research Data Notes

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `core web vitals`, 1,600 for `technical seo`, 1,600 for `xml sitemap`, 1,300 for `technical seo audit`, 880 for `canonical tags`, 720 for `javascript seo`, 720 for `redirects seo`, 590 for `mobile seo`, 480 for `canonicalization seo`, 480 for `indexability`, 320 for `structured data seo`, 320 for `schema markup seo`, 260 for `robots txt seo`, 210 for `crawlability`, 170 for `crawl budget`, and 140 for `faceted navigation seo`.

Demand supports prominent treatment of Core Web Vitals, XML sitemaps, audits, canonical tags, and JavaScript SEO. It does not make workflow terms or single implementation mechanisms durable Level 2 concepts by itself.

## Evidence Base

The research pass deliberately checked all nine preferred source families. Strongest direct evidence came from current Google Search technical documentation, Google Search engineer material, Content Warehouse indexing/document structures, court-released crawl/index evidence, Google-assigned crawler/sitemap patents, Google-authored crawling and structured-data research, the HTTP Archive Web Almanac, and current specialist/practitioner Technical SEO material.

Search Quality Rater Guidelines contributed little to the ontology because they evaluate page quality and needs satisfaction rather than publisher crawl, render, index, canonical, HTTP, structured-data, or performance implementation. That source family was still deliberately checked before being rejected as a major Technical SEO source.
