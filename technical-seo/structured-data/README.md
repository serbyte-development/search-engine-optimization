# Structured Data

Structured data is machine-readable markup that describes entities, properties, and relationships on a page using a standardized vocabulary. Google can use it to understand page information and to make eligible content available for supported Search experiences such as rich results.[^intro][^gallery]

Google documents structured data as a machine-readable understanding and Search-feature mechanism. Its direct Search value comes from clearer page information and eligibility for supported experiences such as rich results.[^ranking]

## Understand the Structured Data Pipeline

Structured data adds a machine-readable representation alongside the visible page content:

```mermaid
flowchart LR
    C[Visible page content] --> M[Structured data describes the same content]
    M --> P[Google parses and validates the markup]
    P --> E[Page becomes eligible for a supported Search experience]
    E --> S[Google decides whether to show that experience]
```

Each step has its own requirements. Valid syntax establishes the markup structure. Full feature eligibility also depends on page access, required properties, policy compliance, content consistency, and feature-specific rules. Google makes the final presentation decision.[^policies]

Google can also use structured data outside a visible rich result. For example, current Organization guidance says some properties can help Google disambiguate an organization while other properties can influence visible Search elements such as logos.[^organization]

## Start with a Google-Supported Search Feature

Schema.org defines a broad vocabulary. Google Search supports a smaller, product-specific set of structured data features and documents the properties, policies, and availability for each supported experience.[^gallery]

Choose markup from the current Search Gallery when the page genuinely matches that content type. Examples include:

| Structured data area | Typical Search use |
| --- | --- |
| **Article** | Article-specific title, image, and date information in supported Search experiences. |
| **Breadcrumb** | Page hierarchy and breadcrumb presentation. |
| **Organization** | Organization details, disambiguation, logos, and merchant information. |
| **Product** | Product snippets, merchant listings, variants, shipping, returns, and loyalty information. |
| **JobPosting** | Job Search experiences and job-specific filters. |
| **LocalBusiness** | Location and business details for local Search experiences. |
| **Recipe, Event, Video, Review, ProfilePage, and others** | Feature-specific enhanced Search experiences where Google currently supports them. |

Schema.org includes many types beyond Google's current Search-feature support. Use Google's current feature documentation to decide whether a Search-specific implementation is worthwhile.[^gallery][^intro]

General implementation belongs here. Product-specific decisions connect to [Ecommerce SEO](../../ecommerce-seo/), and location-specific implementation connects to [Local SEO](../../local-seo/).

## Use a Supported Markup Format

Google Search supports JSON-LD, Microdata, and RDFa for structured data unless a feature documents a narrower requirement. Google recommends JSON-LD in most cases because it is generally easier to implement and maintain.[^intro][^policies]

A simple Organization example can look like this:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Company",
  "url": "https://example.com/",
  "logo": "https://example.com/logo.png"
}
</script>
```

Choose the format your templates can keep accurate. Google treats all three supported formats as valid when they are implemented correctly.[^intro]

## Meet the Full Eligibility Requirements

A valid JSON-LD block is only one part of rich-result eligibility. Google requires the page and markup to satisfy several layers of requirements.[^policies]

| Requirement | What to verify |
| --- | --- |
| **Page access** | Googlebot can access the page and the page is eligible for indexing. |
| **Supported feature** | Google Search currently supports the structured data feature you are implementing. |
| **Required properties** | All required properties for that feature are present and valid. |
| **Visible-content consistency** | The structured data accurately describes content available to users on the page. |
| **Quality and spam policies** | The markup follows Search Essentials, structured data policies, and feature-specific rules. |
| **Feature availability** | The experience is available for the applicable country, language, device, or program where Google documents a limitation. |

Google can decline to show a rich result even when the markup passes validation. Search history, location, device, result composition, feature usefulness, and other Search conditions can affect the final presentation.[^policies]

## Keep the Markup Consistent with the Visible Page

Structured data should describe the page users actually receive. Google requires the markup to be representative of the main content and rejects misleading or hidden structured data from rich-result eligibility.[^policies]

Generate dynamic properties such as prices, availability, dates, ratings, and job status from the same source of truth used by the visible page. Separate data pipelines increase the risk that the markup and visible content drift apart.

Google's JavaScript guidance makes the same point for dynamically generated markup. When structured data is generated through JavaScript or Google Tag Manager, source values from the page or application data instead of maintaining a second copy of the information.[^javascript]

[JavaScript SEO](../javascript-seo/) covers the rendering dependencies that determine whether Google receives dynamically generated JSON-LD.

## Treat Publisher Markup as an Assertion That Must Stay Accurate

Structured data supplies explicit claims about the page, such as an organization's identity, a product's price, an event's start time, or a dataset's description.

Google research on Dataset Search demonstrates why the markup still requires validation. Dataset Search uses Schema.org metadata to identify and describe datasets, yet Google researchers found substantial amounts of inaccurate Dataset markup and built additional classification systems to distinguish real dataset pages from incorrect annotations.[^dataset-veracity][^dataset-search]

The practical rule is simple: markup should reflect the underlying resource faithfully. Extra types and properties add value when they remain accurate, relevant, and useful to a consuming system.

## Validate Syntax, Eligibility, and Google's Rendered View

Use different tools for different failure layers.

| Tool or report | What it establishes |
| --- | --- |
| **Rich Results Test** | Whether Google detects supported structured data and whether the tested page is eligible for those rich result types. |
| **URL Inspection** | How Google can currently access and render a specific deployed URL. |
| **Rich result reports** | Site-level valid and invalid items for supported rich result types Google detected. |
| **Unparsable structured data report** | Serious syntax failures where Google could not determine the intended structured data type.[^unparsable] |
| **Manual Actions report** | Whether Google applied a structured data policy action that removes rich-result eligibility. |

The Rich Results Test reports eligibility for supported Search experiences. Live Search presentation remains a separate Google decision.[^rich-test][^policies]

Search Console rich result reports are samples of detected items rather than a complete inventory of every structured data object on the site. Use URL Inspection for URLs that are absent from those reports.[^rich-report]

## Understand Structured Data Manual Actions

Structured data can violate Google's quality or spam policies even when the syntax is valid. Examples include marking up content users cannot see, fake reviews, or information that does not represent the focus of the page.[^policies]

A structured data manual action removes eligibility for rich-result appearance. Google states that ordinary web-search ranking remains unchanged by that structured-data action.[^policies]

Fix the underlying content or markup issue, deploy the correction across affected templates, and use Search Console's manual-action and validation workflows to confirm recovery.

## Expect Search Feature Support to Change

Structured data implementation sits on top of Search product features, and those features can change or disappear.

Google retired several structured-data-powered Search appearances during 2025 and removed related Search Console support afterward. In May 2026, Google also deprecated the FAQ rich result. Google explicitly stated that page rankings remained unchanged by the 2025 presentation retirements.[^simplifying][^updates]

The Search Gallery and Search documentation changelog are the current sources of truth for supported features. Keep schema generators and audit rules aligned with current support instead of treating an old feature list as permanent.[^gallery][^updates]

Unsupported or retired markup can remain valid Schema.org. Its Google Search-specific presentation value can disappear when the consuming Search feature is retired.[^simplifying]

## Diagnose Missing or Lost Rich Results

Start with the exact layer where the result changed.

| Observation | First checks |
| --- | --- |
| Structured data is not detected | Raw HTML, rendered DOM, script execution, syntax, and page access. |
| Markup is detected but invalid | Required properties, value formats, nesting, and feature-specific rules. |
| Markup is valid but no rich result appears | Page indexing, policy compliance, feature availability, result eligibility, and Google's presentation choice. |
| Many pages fail at once | Shared template, CMS plugin, deployment, JavaScript generation, or upstream data source. |
| A formerly supported appearance disappears broadly | Search documentation changelog and feature retirement announcements. |
| Search Console reports a manual action | Misleading, hidden, spammy, or otherwise noncompliant markup/content. |
| Visible content and markup disagree | Data synchronization, caching, client rendering, or duplicated data pipelines. |

Search Console's structured data debugging guidance starts by checking indexing status, validating the markup, and confirming Google can access the affected pages.[^debug]

## Roll Out Structured Data at Template Scale Carefully

Structured data is often generated by templates, CMS plugins, ecommerce systems, or shared application components. A small logic error can therefore affect thousands of pages.

For a new implementation:

1. Choose a currently supported Search feature that matches the page type.
2. Map each property to an authoritative content or business-data source.
3. Generate the markup from that source.
4. Validate representative examples with the Rich Results Test.
5. Deploy to a limited set of page templates or page types first.
6. Inspect live URLs and rendered output.
7. Monitor Search Console reports for template-wide errors.
8. Recheck feature documentation when Google changes Search appearance support.

For fast-changing product data, Google's JavaScript structured-data guidance specifically warns that dynamically generated markup can make Shopping crawls less frequent and less reliable. Product data pipelines therefore need especially careful synchronization.[^javascript]

## Evidence and Interpretation

Google's current structured data documentation establishes the publisher contract on this page: supported formats, feature eligibility, policy requirements, validation tools, and the absence of a generic ranking boost. Current Search feature retirements reinforce the separation between structured-data presentation and ordinary ranking. Independent implementation data and current practitioner guidance support the same practical boundary.[^ranking][^policies][^simplifying][^http-archive][^practitioner]

<details>
<summary>What the deeper evidence establishes</summary>

Content Warehouse's `CompositeDoc` includes a `richsnippet` field described as a rich snippet extracted from document content. `EmbedsProvenance` records parsed item types, including Schema.org item types. These structures establish explicit internal representations for rich-snippet and semantic markup information. Ranking weight and generic ranking effects remain undisclosed.[^internal]

Google's Dataset Search research shows a concrete search system that relies on Schema.org metadata for discovery and structured representations. The same research documents noisy and inaccurate publisher markup, which required additional validation and classification. This supports treating structured data as useful machine-readable evidence whose accuracy still needs to be checked.[^dataset-search][^dataset-veracity]

Google-assigned rich-result patents document historical systems that assembled enhanced search-result presentations from structured information. Patent publication establishes historical mechanism research; current product behavior comes from current Search documentation.[^patent]

Targeted review of the Search antitrust record and the Search Quality Rater Guidelines produced no stronger publisher schema-markup contract. Current Google Search documentation is the direct source for implementation behavior.

</details>

[^intro]: [Google: Intro to how structured data markup works](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).
[^gallery]: [Google: Structured data markup that Google Search supports](https://developers.google.com/search/docs/appearance/structured-data/search-gallery).
[^ranking]: [Google: Rich Results and Search Console FAQ, structured data and rankings](https://developers.google.com/search/blog/2020/08/rich-results-search-console).
[^policies]: [Google: General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies).
[^organization]: [Google: Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/organization).
[^javascript]: [Google: Generate structured data with JavaScript](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript).
[^rich-test]: [Google Search Console: Rich Results Test](https://support.google.com/webmasters/answer/7445569).
[^rich-report]: [Google Search Console: Rich result report overview](https://support.google.com/webmasters/answer/7552505).
[^unparsable]: [Google Search Console: Unparsable structured data report](https://support.google.com/webmasters/answer/9166415).
[^debug]: [Google Search Console: Debug missing structured data or drops in structured data items](https://support.google.com/webmasters/answer/13299423).
[^simplifying]: [Google: Simplifying the search results page](https://developers.google.com/search/blog/2025/06/simplifying-search-results).
[^updates]: [Google Search documentation updates](https://developers.google.com/search/updates).
[^internal]: [Content Warehouse: CompositeDoc](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompositeDoc.html) and [EmbedsProvenance](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.EmbedsProvenance.html).
[^dataset-search]: [Google Research: Google Dataset Search, building a search engine for datasets](https://research.google/pubs/google-dataset-search-building-a-search-engine-for-datasets-in-an-open-web-ecosystem/).
[^dataset-veracity]: [Google Research: Dataset or Not? A study on the veracity of semantic markup for dataset pages](https://research.google/pubs/dataset-or-not-a-study-on-the-veracity-of-semantic-markup-for-dataset-pages/).
[^patent]: [Google patent US8577897B2: Rich results relevant to user search queries for books](https://patents.google.com/patent/US8577897B2/en).
[^http-archive]: [HTTP Archive: 2025 Web Almanac SEO chapter](https://almanac.httparchive.org/en/2025/seo).
[^practitioner]: [Ahrefs: Schema Markup, What It Is and How to Implement It](https://ahrefs.com/blog/schema-markup/).
