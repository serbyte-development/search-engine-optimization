# Source Manifest

## 2026-08-22 planning and ontology research

- **Google Ads Keyword Planner via Search Console MCP** — US demand used directionally for root and second-level topic prioritization.
- **Google Search documentation** — used only during earlier evaluation of GitHub crawl/navigation architecture; explicitly excluded from the editorial evidence base for claims about how to rank.
- **Ahrefs SEO Guide** (`https://ahrefs.com/seo/`) — current high-level taxonomy spanning search engines, keyword research, SEO content, on-page, links, technical, local, and AI search.
- **Semrush SEO Blog** (`https://www.semrush.com/blog/category/seo/`) — supporting current taxonomy for keyword research, on-page, link building, local, technical, and general SEO.
- **Repository scaffold** — implementation truth for the public graph (`README.md` and topic directories).

Known conflicts: none. Keyword Planner estimates are directional and may contain seasonal spikes.

## 2026-08-22 editorial source policy

Approved evidence sources for substantive public SEO content:

- Google DOJ trial exhibits, testimony, depositions, engineer interviews, and related court-released materials.
- Google Content Warehouse leak/source material.
- Reddit SEO posts/comments authored by `0_2_hero` or `Weblinkr`.
- Project synthesis, clearly distinguished from direct evidence.

Public Google SEO documentation is not an approved source for ranking-mechanism guidance.

## 2026-08-22 foundational search research

- **DOJ UPX0004** — internal Google "3 Pillars of Ranking" presentation: Body, Anchors, User-interactions.
- **DOJ PXR0356** — 2025 Hyung-Jin Kim interview: ABC signals, T* topicality, Q* quality, PageRank, index structure, query-time signals.
- **DOJ PXR0357** — 2025 Pandu Nayak interview: 100+ raw signals, query expansion/decomposition, Q*, Navboost, PageRank, Final IR, RankEmbed, Twiddlers.
- **Content Warehouse `AnchorsAnchor`** — anchor text, context, source quality, locality, PageRank weight, history metadata.
- **Content Warehouse `CompressedQualitySignals`** — Q*-related per-document/site signals including `siteAuthority`, authority/quality fields, and topic embeddings.
- **r/SEO: WebLinkr** — practitioner model of relevance, PageRank, topical authority, and deliberate link architecture.
- **r/SEO: 0_2_Hero** — practical page-targeting/internal-link questions and observations used as practitioner context.

Interpretation rule: court evidence supports system-level claims; Content Warehouse establishes fields and relationships but not current weights; Reddit remains practitioner evidence.


## 2026-08-22 root ontology lock review

Planning-only inputs used to challenge and name the root graph:

- **Google Ads Keyword Planner via Search Console MCP** — light US demand checks for root/category terminology including AI SEO/GEO, analytics/measurement, international SEO, link building/off-page SEO, and specialization terms. Volume was used as a naming/prioritization signal, not as an ontology rule.
- **Ahrefs SEO Guide** — current public learning taxonomy used as an external structural prior, including How Search Engines Work, SEO Basics, Keyword Research, SEO Content, On-Page SEO, Link Building, Technical SEO, Local SEO, and AI-search chapters.
- **Semrush current SEO/marketing taxonomy** — supporting structural prior across keyword research, on-page, link building, local, technical, ecommerce, analytics, and AI.
- **Search Engine Land SEO library** — supporting current structural prior for International SEO, Ecommerce SEO, AI SEO, GEO/AEO, and adjacent measurement topics.
- **General-model taxonomy prior** — unreasoned model output supplied by the user, used only as a candidate-generator for potentially missing domains such as International SEO and SEO Analytics & Measurement.

Decision: lock 13 initial authority roots; remove `seo-tools/` as a root; add `seo-analytics/` and `international-seo/`. External taxonomy sources above are planning aids and do not change the editorial evidence hierarchy for substantive ranking-mechanism claims.
