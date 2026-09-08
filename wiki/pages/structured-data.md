---
summary: "Structured Data evidence review covering Search feature eligibility, ranking boundaries, markup accuracy, feature lifecycle, diagnostics, and Level 3 decisions."
paths:
  - technical-seo/structured-data/
---

# Structured Data

Reviewed 2026-09-08. The [public page](../../technical-seo/structured-data/README.md) owns the reader-facing explanation and claim-linked sources. [Technical SEO](./technical-seo.md) owns the surrounding ontology.

## Scope and Boundaries

Structured Data owns publisher implementation of machine-readable page information used by Google Search for documented understanding and Search-feature eligibility.

Substantive coverage includes Schema.org vocabulary, Google's supported Search subset, JSON-LD/Microdata/RDFa, feature-specific required properties, policy eligibility, content-markup consistency, JavaScript generation, Rich Results Test and Search Console diagnostics, manual actions, and feature lifecycle changes.

Neighboring ownership remains explicit:

- JavaScript SEO owns rendering behavior that determines whether dynamically generated markup exists in Google's rendered page.
- Ecommerce SEO owns product/catalog strategy and deeper product-specific implementation.
- Local SEO owns location/business strategy and deeper local structured data use.
- On-Page SEO and SEO Content own the visible page content that the markup describes.
- Google's Search systems decide whether an eligible Search feature appears.

Structured Data remains a Level 2 concept even though Google explicitly states that structured data by itself is not a generic ranking factor. It has a large dedicated Search implementation surface, feature-specific technical contracts, validation tooling, policy enforcement, and machine-readable semantics that cross multiple verticals.

No Level 3 child is justified in this pass. Product, LocalBusiness, Article, JobPosting, Recipe, Review, and other types are content/vertical implementations of the same general structured-data system. Specialized applications can receive deeper treatment under their primary vertical roots where needed.

## Preferred-Source Coverage

All nine preferred evidence families were deliberately checked. Current publisher recommendations rely primarily on current Google structured-data documentation and Search Console behavior.

| Family | Evidence reviewed and interpretation boundary |
| --- | --- |
| Court evidence | Targeted searches of the Google Search antitrust record did not surface a useful publisher Schema.org or rich-result implementation contract. Search-record references to other forms of "structured data" were not treated as schema-markup evidence. No public structured-data claim depends on court evidence. |
| Internal artifacts | Content Warehouse [`CompositeDoc`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) contains a `richsnippet` field described as a rich snippet extracted from document content. [`EmbedsProvenance`](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.EmbedsProvenance.html) records parsed item types, including Schema.org and Open Graph provenance. These establish internal semantic/rich-snippet representations without proving ranking weight or current feature precedence. |
| Google patents | Google-assigned [`US8577897B2`](https://patents.google.com/patent/US8577897B2/en) documents historical generation of rich search-result presentations for book queries using information from multiple corpora. It supports the rich-result presentation concept and does not establish the current product, schema contract, or ranking effect. Targeted Schema.org patent searches produced mostly non-Google assignees and were rejected as Google mechanism evidence. |
| Search engineers | Current Search Advocate/Google Search material was reviewed, especially Google's explicit 2020 answer that structured data by itself is not a generic ranking factor and John Mueller-authored feature retirement updates. No stronger Search-engineer disclosure establishes a generic ranking benefit. Current product documentation supplies the implementation contract. |
| Google-authored research | Google Dataset Search research shows a real search system that extracts Schema.org dataset metadata and builds searchable structured representations. [`Dataset or Not?`](https://research.google/pubs/dataset-or-not-a-study-on-the-veracity-of-semantic-markup-for-dataset-pages/) found that markup from many hosts did not accurately describe dataset pages and required additional classification. This establishes both utility and the need to validate publisher-provided markup. |
| Search Quality Rater Guidelines | The current guidelines were deliberately checked for Schema.org, rich-result, and structured-data implementation guidance. They supply no publisher markup protocol or evidence that schema markup is a ranking factor, so they did not determine technical recommendations. |
| Public Google implementations | Current structured-data intro, Search Gallery, general guidelines, feature docs, JavaScript generation guidance, Rich Results Test, rich result reports, unparsable structured-data report, and Search documentation changelog establish the public behavior used on the landing page. This is the strongest direct source family. |
| Independent studies | The [2025 HTTP Archive SEO chapter](https://almanac.httparchive.org/en/2025/seo), published January 2026 and updated June 2026, found structured data on roughly half of tested home pages and explicitly describes it as non-ranking implementation that supports understanding and rich results. Adoption statistics were treated as implementation evidence rather than ranking causality. |
| Named practitioners | Ahrefs' May 2026 [Schema Markup guide](https://ahrefs.com/blog/schema-markup/) and Patrick Stox's Technical SEO guidance reinforce prioritizing markup that powers useful Search features and validating implementation. Practitioner material was used as field evidence. Targeted searches did not surface stronger attributable Structured Data evidence from Austin Serb, WebLinkr, 0_2_hero, or Joey Hopkins. |

## Findings That Constrain Future Writing

**Structured data has no generic ranking boost.** Google directly states that structured data by itself is not a generic ranking factor. Current general guidelines also state that a structured-data manual action removes rich-result eligibility without affecting ordinary web ranking.

**Eligibility and appearance are separate states.** Correct markup can make a page eligible for a supported Search experience. Google still chooses whether that experience appears for a query and user context.

**Schema.org is broader than Google Search support.** A valid Schema.org type can have no current Google Search feature. Search-specific implementation should begin with Google's current Search Gallery and feature documentation.

**Markup is publisher-provided evidence, not verified truth.** Google Dataset Search research demonstrates that Schema.org metadata can be useful enough to power a vertical search system while still containing substantial incorrect annotations. Visible content, business data, and markup need to agree.

**Feature support is temporary product surface.** Google retired multiple structured-data Search appearances in 2025, removed reporting support afterward, and deprecated FAQ rich results in May 2026. Google explicitly said the 2025 presentation retirements did not affect page ranking.

**Manual actions target the structured-data appearance layer.** Spammy or misleading markup can lose rich-result eligibility even when the page remains eligible to appear as an ordinary web result.

**JavaScript is a delivery mechanism for structured data.** Google can process JSON-LD that exists in the rendered DOM. Dynamic generation adds synchronization and rendering dependencies, especially for fast-changing product data.

**Validation is layered.** Rich Results Test checks supported rich-result eligibility on the tested page; URL Inspection checks Google's rendered access to a deployed URL; rich result reports provide sampled site-level item reporting; the unparsable report catches syntax failures that prevent type identification.

## Demand and Depth Decision

Directional US Keyword Planner checks found approximately 2,900 average monthly searches for `schema markup`, 2,400 for `json ld`, 1,900 for `structured data`, 1,000 each for `rich results` and `rich snippets`, 880 for `faq schema`, 390 for `microdata`, 320 each for `local business schema`, `schema markup seo`, and `structured data seo`, 260 for `product schema`, 210 each for `breadcrumb schema` and `review schema`, 170 for `rdfa`, and 140 for `article schema`.

Demand supports strong treatment of schema markup, JSON-LD, rich-result eligibility, and major vertical examples on the Level 2 page. It does not justify Level 3 children because most high-demand terms are formats, Search experiences, or vertical-specific schema types that share one implementation system.

Decision: publish `technical-seo/structured-data/` as one substantive Level 2 landing page with no Level 3 children.
