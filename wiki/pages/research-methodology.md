---
summary: "Required research breadth, evidence limits, corroboration, and claim-strength judgment for public SEO writing."
---

# Research Methodology

Research before drafting substantive public content. Search each approved source family; decide that a family contributes nothing only after checking it. Mechanism and ontology research should include indirect evidence that exposes useful relationships or constraints.

Build SEO explanations from the source families below. General Google SEO documentation is excluded as a source.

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

For the Search Quality Rater Guidelines (if needed), search the [local Markdown extract](../raw/searchqualityevaluatorguidelines.md) using `rg -n -i -C 3` with terms relevant to the topic. Read only the matching PDF-numbered sections. Consult the [original PDF](../raw/searchqualityevaluatorguidelines.pdf) for visual examples when needed.

## Claim judgment

Seek independent evidence types for important claims. Assess directness, independence, production relevance, age, and credible contradictory evidence. Several sources repeating one underlying account count as one evidence stream.

State conclusions as strongly as the evidence supports. The established editorial threshold is roughly 85% confidence, used as a judgment aid. Record precise probabilities only when an actual calculation supports them.

Separate direct evidence, supported inference, practitioner findings, and project synthesis. Drop unsupported claims. Link evidence where the public page makes the claim; preserve source limits there.

## Community evidence

Reddit and other practitioner discussion establish that a misconception is held or repeated. Knowledgeable comments can add field evidence and useful wording. Validate the correction against the researched public page and its underlying sources. [Myth Scout](./myth-scout.md) owns community discovery.

Historical source provenance is available through [Raw Sources](../raw/index.md) when needed. Verify source currency before reuse.
