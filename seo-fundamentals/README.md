# SEO Fundamentals

SEO is the practice of improving a document's ability to be retrieved and ranked for valuable searches.

The useful unit of analysis is not "the website" or "a ranking factor." It is the relationship between a **query, a document, its authority context, and historical search behavior**.

## Core Model

A practical shorthand is:

`SEO ≈ relevance × authority`

This is not a Google formula. It is a practitioner model that maps well to the evidence: Google separates query-dependent **topicality (T\*)** from a largely query-independent **quality layer (Q\*)**, while interaction systems such as Navboost provide additional query-document signals.

## 1. Optimize Documents for Queries

Google ranks documents against interpreted queries.

A page needs a sufficiently distinct purpose and topic to compete for a query set. Creating several pages with substantially overlapping relevance can cause them to compete with each other instead of strengthening one clear candidate.

Start with the query/topic relationship, then decide whether the correct unit is an existing page, a new page, or no page at all.

See [Keyword Research](../keyword-research/) and [On-Page SEO](../on-page-seo/).

## 2. Relevance Is More Than Keywords

Google engineer Hyung-Jin Kim described **Anchors, Body, and Clicks (ABC)** as fundamental inputs to topicality.

Relevance can therefore come from multiple directions:

- terms and concepts in the document;
- anchor text and context of links pointing to it;
- historical query-document interactions;
- learned representations and query expansion.

Keyword use matters because words communicate topic. Keyword density is not the model.

## 3. Authority Is Not a Third-Party Metric

Moz DA, Ahrefs DR, Semrush Authority Score, and similar metrics are external estimates. They are not Google's authority score.

Court evidence describes **Q\*** as Google's quality layer and PageRank as one input to it. The Content Warehouse also contains a `siteAuthority` field documented as applied in Q\*.

This means both page/link authority and broader site-level quality signals exist in Google's systems. Their exact relationship and weights are not public.

See [Link Building](../link-building/) and [SEO Strategy](../seo-strategy/).

## 4. Links Have Two Jobs

A link can communicate both **meaning** and **authority**.

The Content Warehouse anchor structures store anchor text, surrounding-context hashes, source quality, locality, and PageRank-related weight. Internal and external links therefore should not be treated as interchangeable counts.

Use links to express real relationships between documents and to concentrate authority where it has strategic value.

Practitioner guidance from `WebLinkr` is useful here: link architecture should be deliberate rather than an automatic requirement to link every page to every related page. `0_2_Hero`'s r/SEO discussions provide practical examples of using internal-link distribution and GSC data to diagnose which pages are receiving authority.

See [Internal Linking](../on-page-seo/internal-linking/) and [Anchor Text](../link-building/anchor-text/).

## 5. Site Structure Changes Page Context

Pages do not rank in isolation. Their parent topics, internal links, incoming links, and neighboring documents change how authority and relevance are distributed.

This is the useful meaning of a **topical graph**: a set of documents with distinct jobs and meaningful relationships, not simply a large number of articles about similar keywords.

`WebLinkr` uses "topical authority" as a practitioner model where authority differs by topic rather than existing as one universal domain score. Treat that as a useful model, not a disclosed Google formula.

## 6. User Signals Are Feedback, Not a UX Checklist

Court evidence establishes query-document interaction systems such as Navboost and historical click-related signals. It does not justify simplistic rules such as "increase dwell time to rank."

The practical target is **search satisfaction**: earn the click for the right query and make the result useful enough that users do not need a better result immediately afterward.

## 7. Technical SEO Is Mostly an Enablement Layer

Technical SEO determines whether search systems can reliably discover, retrieve, interpret, canonicalize, and serve a document.

A technically perfect page can still have weak relevance or authority. Conversely, technical defects can prevent otherwise strong pages from participating correctly in ranking.

See [Technical SEO](../technical-seo/).

## Operating Sequence

1. **Choose the query/topic.** Understand the demand and competing documents.
2. **Choose the document.** Avoid unnecessary overlap with existing pages.
3. **Establish relevance.** Make the page unambiguous about the topic and useful for the query.
4. **Connect the graph.** Add internal links where the relationship is real and strategically useful.
5. **Build external authority.** Earn relevant links and third-party validation.
6. **Measure search response.** Use query/page data to identify where Google is already giving the document traction.
7. **Iterate from evidence.** Improve the weakest constraint instead of applying generic SEO checklists.

## Sources

- [DOJ PXR0356 — Interview with Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ PXR0357 — Interview with Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl)
- [Content Warehouse — AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Content Warehouse — CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html)
- [r/SEO — WebLinkr on topical authority and PageRank](https://www.reddit.com/r/SEO/comments/1vbjjxv/is_it_viable_to_build_seo_authority_solely/)
- [r/SEO — 0_2_Hero and WebLinkr on page targeting and internal authority](https://www.reddit.com/r/SEO/comments/1s2s2ce/homepage_vs_service_page_keyword_targeting_best/)
