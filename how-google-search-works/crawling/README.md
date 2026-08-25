# Google Crawling

Crawling is how Google Search discovers URLs, schedules known URLs for fetch, and retrieves documents and resources for downstream processing. Google's web crawler, **Googlebot**, repeatedly revisits the web because pages appear, change, move, and disappear continuously.

Crawling feeds downstream processing and indexing. A URL can be known to Google without being crawled, crawled without being indexed, and indexed without ranking for a particular query.

## Crawling Pipeline

```mermaid
flowchart LR
    D[URL discovery] --> S[Crawl scheduling]
    S --> G[Googlebot fetch]
    G --> P[Handoff to indexing]
    P -. URLs found downstream .-> D
```

| Stage | What happens |
| --- | --- |
| **Discovery** | Google learns URLs from links, previously known URLs, sitemaps, and other sources. |
| **Scheduling** | Google's crawl systems decide which known URLs to fetch, when to revisit them, and how much crawling a host can support. |
| **Fetching** | Googlebot requests the URL and required resources subject to access controls and server responses. |
| **Processing handoff** | Fetched responses and resources pass to **[Indexing](../indexing/)** for post-fetch processing, rendering when needed, extraction, and searchable representation. |
| **Discovery feedback** | URLs found during downstream processing can return to the crawl system as newly known URLs; extraction itself belongs to post-fetch processing. |
| **Recrawling** | Google revisits documents as its systems determine that another fetch is useful. |

## Google Decides What to Crawl

Discovery places a URL in Google's known set. Crawl scheduling determines whether and when Google fetches it across a web far larger than it can continuously recrawl.

Google publicly describes its crawler as deciding **which sites to crawl, how often, and how many pages to fetch**. In trial testimony, former Google Head of Search John Giannandrea agreed that user data can help a search engine determine which places to crawl more or less frequently.

> [!IMPORTANT]
> The testimony supports user data as a possible crawl-prioritization input for a search engine. It does not disclose whether or how Google's current crawl scheduler applies that input.

The Content Warehouse documentation exposes per-document crawl timestamps and robots state alongside other document metadata. These structures establish stored crawl state; how individual fields contribute to crawl priority remains unknown.

## Crawling and Rendering

After fetching, downstream processing can execute JavaScript with a Chromium-based renderer and use rendered output for indexing and additional link discovery.

Googlebot must be able to fetch the document and required resources, and important content and links must remain extractable during downstream processing.

Rendering and extraction occur downstream of fetching, but they still depend on accessible documents and resources. Implementation details for JavaScript accessibility, robots controls, HTTP behavior, and crawl efficiency are covered in **[Technical SEO](../../technical-seo/)**.

## From Crawling to Indexing

| State | Meaning |
| --- | --- |
| **Discovered** | Google knows the URL exists. |
| **Crawled** | Google fetched the URL or document. |
| **Processed** | Google analyzed the fetched response and associated resources. |
| **Indexed** | Google retained a searchable representation that can participate in retrieval. |
| **Retrieved** | The document became a candidate for a specific interpreted query. |
| **Ranked** | Ranking systems scored and ordered it against other candidates. |

A successful crawl therefore proves only that Google obtained the document at that time. The next document-side boundary is **[Google Indexing](../indexing/)**; the full pipeline is described in **[How Google Search Works](../)**.

## What Crawling Means for SEO

For a document to reach Google's downstream systems, its URL needs a discovery path and Googlebot needs reliable access to the intended document and required resources. Crawl frequency is an operational outcome; the objective is efficient discovery and fetching so downstream processing and indexing can evaluate the document.

## Evidence

<details>
<summary><strong>Sources</strong></summary>

- [DOJ Closing Deck — Scale and Quality, crawling/indexing/retrieval testimony](https://www.justice.gov/d9/2024-05/421633.pdf)
- [Google Search Central — In-depth guide to how Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Google Search Central — JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Content Warehouse — RepositoryWebrefDocumentMetadata](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.RepositoryWebrefDocumentMetadata.html)
- [Content Warehouse — WWWDocInfo](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.WWWDocInfo.html)

</details>
