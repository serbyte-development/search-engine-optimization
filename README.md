# SEO: Search Engine Optimization

SEO (search engine optimization) is the practice of increasing a website's visibility in organic search by improving how search engines understand, evaluate, and rank its pages.

This guide approaches SEO as a system of **relevance, authority, and user response**, not a checklist of isolated ranking factors. The goal is to create pages that deserve to rank for specific searches, connect them into a coherent site, earn signals of authority from the web, and make those pages useful enough that searchers choose and value them.

## How Google Ranking Works

Court-released Google material gives us a useful high-level model.

A Google presentation admitted as a DOJ trial exhibit describes the **three pillars of ranking** as:

1. **Body** — what the document says about itself.
2. **Anchors** — what the web says about the document through links and anchor text.
3. **User interactions** — what users say through their behavior in search.

Later interviews with Google engineers released through the DOJ describe **Anchors, Body, and Clicks (ABC)** as fundamental inputs to topicality, Google's estimate of how relevant a document is to a query. The same material says PageRank continues to contribute to page-quality signals and describes Navboost as a query-document interaction signal used in ranking.

That does not mean Google ranks pages with three simple metrics. Google engineer Pandu Nayak described more than 100 raw signals, machine-learned systems, quality signals, and re-ranking systems working together. But the evidence gives us a more useful starting point than treating every SEO recommendation as equally important.

The 2024 Google Content Warehouse documentation adds another layer of visibility into Google's internal data structures, including extensive representations for links, anchors, click data, document quality, and site-level information. We use that material carefully: **the existence of a field proves that Google stores or processes the concept, not that the field is necessarily an active ranking factor or that we know its weight.**

## The SEO Topical Graph

SEO works across several connected disciplines. This repository organizes them as topic hubs rather than treating them as independent checklists.

### [How Search Works](./how-search-works/)

Understand the underlying search system before optimizing for it. This foundational section covers how search engines discover, interpret, score, rank, and re-rank documents, grounded in the strongest evidence available.

### [SEO Fundamentals](./seo-fundamentals/)

Learn the durable concepts that make the rest of SEO easier to reason about, including relevance, authority, search intent, site structure, measurement, and the relationship between pages, queries, links, and users.

### [Keyword Research](./keyword-research/)

Understand what people search for, how queries relate to one another, and which opportunities deserve a page. Covers search intent, search volume, keyword difficulty, long-tail keywords, competitor research, clustering, mapping, and cannibalization.

### [Technical SEO](./technical-seo/)

Make pages discoverable, indexable, interpretable, and technically accessible to search engines. Covers crawling, indexing, canonicalization, redirects, structured data, Core Web Vitals, JavaScript SEO, site architecture, crawl budget, and more.

### [On-Page SEO](./on-page-seo/)

Shape an individual page around its topic and the searches it should satisfy. Covers titles, headings, URLs, internal links, images, semantic relevance, keyword placement, and featured snippets.

### [Link Building](./link-building/)

Build and understand external authority. Covers backlinks, anchor text, link quality, outreach, digital PR, broken-link building, competitor backlinks, link reclamation, and linkable assets.

### [SEO Content](./seo-content/)

Build useful topical coverage instead of publishing disconnected articles. Covers content strategy, SEO copywriting, topical authority, topic clusters, content optimization, audits, refreshes, pruning, and content decay.

### [Local SEO](./local-seo/)

Compete for searches where geography and local entities matter. Covers Google Business Profile, Maps, citations, reviews, local links, location pages, multi-location SEO, local rank tracking, and audits.

### [SEO Strategy](./seo-strategy/)

Decide what to optimize, what to ignore, and where effort has the highest expected return. Covers SEO audits, competitor analysis, roadmaps, KPIs, forecasting, testing, programmatic SEO, enterprise SEO, international SEO, SaaS SEO, and migrations.

### [SEO Tools](./seo-tools/)

Use search data and automation to investigate, measure, and execute SEO. Covers Google Search Console, analytics, keyword tools, rank trackers, backlink tools, technical crawlers, APIs, automation, and auditing tools.

### [Ecommerce SEO](./ecommerce-seo/)

Apply SEO to product catalogs and transactional search. Covers category and product pages, ecommerce architecture, internal linking, product schema, feeds, Merchant Center, Shopify, WooCommerce, Amazon, and Etsy.

### [AI SEO](./ai-seo/)

Understand visibility across AI-mediated search without pretending the underlying search ecosystem disappeared. Covers AI Overviews, AI Mode, generative and answer engine optimization, LLM optimization, `llms.txt`, AI crawlers, citations, entities, and brand mentions.

## A Better Mental Model for SEO

A page does not rank in isolation.

Its content determines what it can be relevant for. Links help search engines discover relationships and distribute authority. The rest of the site changes the context in which the page exists. External links provide additional signals about the document. Search behavior supplies feedback about results. Different ranking and re-ranking systems then combine many signals into the final search result.

That is why strong SEO usually looks less like optimizing one page and more like building a **connected graph of useful documents around a subject**.

This repository follows that same model. Folders are topic hubs, nested folders and files cover narrower entities, GitHub supplies structural navigation and breadcrumbs, and README content creates contextual relationships where they are genuinely useful.

## How This Guide Is Researched

This project intentionally does not use Google's public SEO documentation as its primary source for claims about how Google ranks pages.

The evidence hierarchy is:

1. **Google DOJ trial material** — internal exhibits, engineer interviews, testimony, and court-released documents.
2. **Google Content Warehouse documentation** — internal systems and data structures exposed in the 2024 leak.
3. **Practitioner evidence** — especially relevant experiments and analysis from `0_2_Hero` and `Weblinkr` in SEO communities on Reddit.
4. **Synthesis** — practical conclusions drawn from the evidence, with uncertainty kept explicit.

The objective is not to turn every leaked field into a ranking factor. It is to build a practical model of SEO from the strongest evidence available and then test the parts that remain uncertain.

## Primary Sources

- [DOJ Trial Exhibit UPX0004 — The 3 Pillars of Ranking](https://www.justice.gov/d9/2023-11/417508.pdf)
- [DOJ Trial Exhibit PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ Trial Exhibit PXR0357 — Interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Google Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [Google Content Warehouse — Anchors](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.Anchors.html)
- [r/SEO — homepage targeting, PageRank, topical authority, and internal linking discussion with 0_2_Hero and WebLinkr](https://www.reddit.com/r/SEO/comments/1s2s2ce/homepage_vs_service_page_keyword_targeting_best/)
- [r/SEO — AI search discussion with 0_2_Hero and WebLinkr](https://www.reddit.com/r/SEO/comments/1nz2wp3/i_keep_hearing_that_geo_seo_but_i_dont_buy_it/)

## About This Repository

This is an open-source SEO knowledge base and a live experiment in whether a GitHub repository can function as a complete topical publication in organic search.

The repository architecture is intentional. Each directory is a topic landing page, each `README.md` supplies the content for that page, and the full folder structure forms the site's topical hierarchy.
