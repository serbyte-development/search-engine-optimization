# SEO Information Architecture

Information architecture is the organization of searchable resources and their relationships: **what resources exist, what each resource represents, where it belongs, and how it connects to other resources**.

For SEO, this creates a coherent resource graph connecting URLs to the resources and relationships they represent. Hierarchy is one part of that graph. Resource identity, overlap, consolidation, contextual relationships, and internal links are equally important.

## Start With Resource Identity

A URL is an address. A resource is the thing the address represents.

That distinction matters because one resource can be exposed through multiple URLs, while two different resources can appear superficially similar. Google explicitly clusters duplicate or very similar pages and selects a canonical representative. Its public canonicalization guidance also describes consolidating signals such as links from duplicate URLs into the canonical URL.

Information architecture therefore begins with a semantic decision: **what deserves an independent resource identity?**

| Question | Architectural meaning |
| --- | --- |
| What does this resource represent? | Its distinct subject, entity, task, collection, product, location, or other purpose. |
| Why should it exist separately? | The information or function that makes it independently useful. |
| What is its parent context? | The broader resource or category that contains or organizes it. |
| What are its meaningful peers? | Sibling or alternative resources at a comparable level. |
| What does it relate to outside its hierarchy? | Contextual, topical, entity, or functional relationships. |
| Is another URL representing the same thing? | A possible duplicate, variant, or consolidation problem. |

Canonical tags, redirects, sitemaps, and other mechanisms for implementing a preferred URL belong to **[Technical SEO](../../technical-seo/)**. Information architecture owns the conceptual decision about whether the underlying resources are distinct.

## Architecture Is a Resource Graph

Hierarchies express containment: a product belongs to a category, an article belongs to a topic, or a location belongs to a region. Real information systems also contain relationships that cross those branches.

```mermaid
flowchart TD
    H[Parent resource] --> A[Child resource A]
    H --> B[Child resource B]
    A --> A1[Deeper resource]
    A -. contextual relationship .-> B
    A1 -. related entity or topic .-> B
```

Google's public documentation supports this graph model. Google says it analyzes relationships between pages from their linkages to understand site structure. Its ecommerce guidance also says URL structure itself is generally not how Google infers site structure; link relationships provide that information. Breadcrumb documentation separately supports explicit hierarchy and even multiple valid breadcrumb trails to the same page.

The practical model is therefore **hierarchy plus relationships**. Folder paths can encode a useful hierarchy for users and systems. The internal relationship graph carries information that paths alone cannot express.

## Distinct Resources, Overlap, and Consolidation

Overlap is an architectural problem when multiple resources do not have sufficiently distinct jobs.

Overlap analysis asks whether each resource represents a meaningfully distinct subject, entity, need, or function. Two resources can share substantial vocabulary and still deserve separate identities. Two URLs can use different wording while effectively representing the same resource.

This produces three common states:

| State | Architectural interpretation |
| --- | --- |
| **Distinct resources** | Each has an independently useful purpose and should remain separately identifiable. |
| **Related resources** | Purposes differ; the resources should be connected through hierarchy or contextual relationships. |
| **Competing representations of one resource** | The architecture should identify one intended resource representation and consolidate redundant variants where appropriate. |

Google's duplicate clustering establishes one concrete reason this distinction matters: sufficiently similar URLs may be treated as representations of one canonical document. Google's ranking systems also perform result deduplication. Result deduplication is a search-results mechanism with separate ownership from publisher information architecture.

There is no evidence-supported universal rule that one keyword requires one page, or that any query overlap between pages is harmful. **[SEO Relevance](../relevance/)** is query-dependent; architecture should preserve separate resources when their purposes are genuinely distinct.

## Internal Links Express Relationships

Internal links are edges in the resource graph.

Google publicly states that links help it discover pages and determine page relevance. Its link guidance says anchor text tells Google about the linked page, surrounding words provide context, and internal links help Google make sense of a site. Google also recommends that important pages be linked from another page on the site.

Internal Google structures reinforce that model without establishing exact present-day weights. `AnchorsAnchor` stores anchor text, nearby context, source information, target information, a roughly same-domain locality field, and PageRank-related weight data. `CompositeDoc` collects anchors alongside duplicate and localized-variation information around a document.

Internal linking therefore carries several conceptually different relationships at once:

- **Discovery:** an edge exposes another resource to crawling.
- **Semantic context:** anchor text and surrounding content describe the target relationship.
- **Architecture:** repeated link relationships express hierarchy, peer groups, and cross-topic connections.
- **Relative prominence:** Google explicitly documents, for ecommerce sites, using page link relationships and link counts as information about relative importance.

Link-analysis systems such as PageRank add another use of the graph inside Google ranking. That mechanism belongs under **[Google Ranking](../../how-google-search-works/ranking/)**. Information architecture owns which relationships should exist and what those relationships mean.

## Hierarchy Should Represent Meaningful Containment

A useful hierarchy gives broader resources responsibility for organizing narrower ones.

Parent-child structure is strongest when the parent represents a real collection or concept and the child is naturally understood within it. URL nesting is an implementation choice. Google's ecommerce guidance identifies page linkages as the information it generally analyzes to work out site structure. The same guidance says the number of links Google must follow to reach a page can contribute to its inference of relative importance.

Hierarchy also does not require every resource to have only one semantic context. Google's breadcrumb documentation allows multiple breadcrumb trails for one page. A resource can have one primary architectural home while still participating in other meaningful relationships through contextual links.

This keeps hierarchy stable without forcing the entire information model into one rigid tree.

## Semantic Architecture Connects Topics, Entities, and Resources

Semantic architecture is the meaning expressed by the resource graph: which resources represent the same thing, which represent broader or narrower concepts, and which are otherwise related.

For SEO analysis, useful relationship types include:

| Relationship | Example |
| --- | --- |
| **Parent → child** | Category → product |
| **Whole → part** | Guide → component topic |
| **Entity → attribute/resource** | Business → location |
| **Peer ↔ peer** | Related products or sibling topics |
| **Resource → supporting resource** | Concept → evidence, example, or prerequisite |
| **Variant → representative resource** | Duplicate URL → canonical resource |

These relationship types are project-level analytical categories. Google has disclosed no matching ranking buckets. Google itself uses entity-and-relationship representations in systems such as the **[Knowledge Graph](../../how-google-search-works/knowledge-graph/)**. Publisher information architecture has no established one-to-one mapping to Google's internal graph and provides no guarantee of Knowledge Graph inclusion.

## Information Architecture Across SEO Disciplines

Information architecture supplies the conceptual model. Specialized disciplines implement it differently.

| Area | Owns |
| --- | --- |
| **Information Architecture** | Resource identity, hierarchy, relationships, overlap, conceptual consolidation, and semantic structure. |
| **[Technical SEO](../../technical-seo/)** | Crawlability, canonical tags, redirects, sitemaps, rendering, faceted controls, structured-data implementation, and other technical mechanisms. |
| **[On-Page SEO](../../on-page-seo/)** | Page-level expression and implementation, including link placement and anchor presentation. |
| **[SEO Content](../../seo-content/)** | Content planning, creation, maintenance, pruning, and execution of content consolidation decisions. |
| **[Ecommerce SEO](../../ecommerce-seo/)** | Product, category, collection, faceted-navigation, and commerce-specific architecture. |
| **[International SEO](../../international-seo/)** | Language, region, locale, and international site architecture. |
| **[Keyword Research](../../keyword-research/)** | Search demand, intent research, opportunity discovery, and target selection. |

The architectural question comes first: **what should exist, and how should it relate?** Discipline-specific implementation follows from that model.

## Evidence

The strongest direct evidence for this page comes from Google's public documentation about links, site structure, canonicalization, breadcrumbs, and ranking systems, corroborated by internal Content Warehouse structures showing document, duplicate, and anchor relationships. The graph-and-identity framework is project synthesis built from those documented behaviors; Google has disclosed no corresponding scoring model.

<details>
<summary><strong>Primary evidence</strong></summary>

- [Google Search Central: Link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)
- [Google Search Central: Help Google understand your ecommerce website structure](https://developers.google.com/search/docs/specialty/ecommerce/help-google-understand-your-ecommerce-site-structure)
- [Google Search Central: Canonical URL methods](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google Search Central: Breadcrumb structured data](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb)
- [Google Search Central: SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central: Ranking systems guide](https://developers.google.com/search/docs/appearance/ranking-systems-guide)
- [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html)
- [Google Content Warehouse: CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html)
- [Brin & Page: The Anatomy of a Large-Scale Hypertextual Web Search Engine](https://research.google/pubs/the-anatomy-of-a-large-scale-hypertextual-web-search-engine/)

</details>
