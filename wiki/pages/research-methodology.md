---
summary: "Research tools, required source-family coverage, evidence limits, corroboration, and claim-strength judgment for public SEO writing."
---

# Research Methodology

Research before drafting substantive public content. Search each approved source family; decide that a family contributes nothing only after checking it. Mechanism and ontology research should include indirect evidence that exposes useful relationships or constraints.

Build SEO explanations from the source families below. General Google SEO documentation is excluded as a source.

## Research tools

Use all three routes during substantive research:

| Route | Role |
| --- | --- |
| Native `web.run` | Broad discovery, targeted source-family searches, independent query variations, and opening or inspecting sources with its native web/PDF tools. |
| Live Google through Austins Macbook MCP `fetch_url` with `headless: false` | Inspect current Google results for the topic, source families, and specific claims. Pass a Google search URL with the query URL-encoded in `q`. Follow promising results to their original sources. |
| Austins Macbook MCP `fetch_url` on source URLs | Read the underlying webpages, PDFs, and other supported source formats. Use relevant passages and full context to verify claims discovered through either search route. |

Live Google access uses the existing `fetch_url` tool's headed-browser mode. The exposed contract, checked October 2, 2026, defines `headless: false` as fetching through real Chrome with a browser profile. This runs a local graphical browser on Austin's Mac and may show a visible Chrome window. Verify the current tool contract when resuming research.

Example Google discovery request to `fetch_url`:

```json
{
  "url": "https://www.google.com/search?q=site%3Ajustice.gov%20Google%20ranking%20testimony",
  "headless": false,
  "format": "markdown",
  "compact": true,
  "max_output_tokens": 8000
}
```

For source reading, use `fetch_url` with the source's own URL and supported format. Use `headless: false` when the source needs the real Chrome/profile route. Follow `next_cursor` when omitted content is needed for the claim.

These routes broaden discovery; they do not replace any source family or create independent corroboration from repeated copies of one source. Read the original evidence before citing it. Treat result order and snippets as discovery or dated observations, not proof of a ranking mechanism. When a live result matters, record the query, observation date, and known location/language/profile context; do not assume a neutral or universal ranking.

If Google or a source cannot be accessed, report that gap and continue through the other routes. Do not turn an access failure into a claim that no evidence exists.

## Source families

| Family | Use and evidence limit |
| --- | --- |
| DOJ and court-released Google material | Internal exhibits, testimony, depositions, and engineer interviews establish disclosed systems and relationships within their dates and scope. |
| Internal technical artifacts | Content Warehouse schemas, presentations, and debugging material establish represented concepts. Current deployment, weight, and causality need corroboration. |
| Google patents | Documented mechanisms and designs. Establish production use separately. |
| Search engineers | Talks, interviews, and technical explanations from people who worked on the relevant systems. Check role, date, and scope. |
| Google-authored Search and IR research | Studied mechanisms and experimental results. Establish deployment separately unless explicit. |
| Search Quality Rater Guidelines | Evaluation concepts and terminology. Establish algorithmic ranking use separately. |
| Public Google implementations | Crawler/parser/rendering source, protocols, and observable behavior provide direct implementation evidence. Check current behavior. |
| Strong independent studies | Controlled, reproducible, or methodologically sound tests. Preserve population limits, confounding, and causal boundaries. |
| Public Google commentary | Public statements from Google Search engineers and representatives can clarify how Search behaves. Check speaker, date, role, and context. |
| Named practitioners | Field observations from Austin Serb, WebLinkr, 0_2_hero, Joey Hopkins for local search, and other relevant experts. Label field evidence appropriately. |

## Claim judgment

Seek independent evidence types for important claims. Assess directness, independence, production relevance, age, and credible contradictory evidence. Several sources repeating one underlying account count as one evidence stream.

State conclusions as strongly as the evidence supports. The established editorial threshold is roughly 85% confidence, used as a judgment aid. Record precise probabilities only when an actual calculation supports them.

Separate direct evidence, supported inference, practitioner findings, and project synthesis. Drop unsupported claims. Link evidence where the public page makes the claim; preserve source limits there.

## Community evidence

Reddit and other practitioner discussion establish that a misconception is held or repeated. Knowledgeable comments can add field evidence and useful wording. Validate the correction against the researched public page and its underlying sources. [Myth Scout](./myth-scout.md) owns community discovery.

Historical source provenance is available through [Raw Sources](../raw/index.md) when needed. Verify source currency before reuse.
