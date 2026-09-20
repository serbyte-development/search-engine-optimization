---
summary: "How to produce a public landing page and complete its research, editorial, and myth-review cycle."
---

# Content Authoring

## Public page contract

Each public README is a standalone landing page for its directory topic. Explain the topic directly; link children where deeper coverage helps. Existing public READMEs provide examples.

Write concise, authoritative, direct sentences. Explain mechanisms before tactics. Preserve meaningful uncertainty and distinguish direct evidence, inference, practitioner findings, and project synthesis. Avoid filler, em dashes, contrastive framing, and repeated explanations.

Use GitHub Markdown when it improves comprehension: short paragraphs, headings, tables, examples, alerts, details, code blocks, or Mermaid. Use relative contextual links; GitHub supplies breadcrumbs and directory listings.

Use images when they explain something useful. Store shared assets in `z-assets/images/`, use descriptive kebab-case filenames and alt text, and keep surrounding prose understandable independently.

Public pages contain reader-facing SEO guidance. Agent instructions, conversation IDs, research progress, wiki workflow, and commit sequencing belong in this wiki.

## Page completion cycle

1. Research using [Editorial Source Methodology](./editorial-source-methodology.md).
2. Draft the substantive page. Validate claims, citations, relative links, rendering, and topic ownership.
3. Commit the substantive draft.
4. Run the [Editorial Agent](./editorial-agent.md). Review its complete diff for factual meaning, claim strength, caveats, citations, links, and ownership. Validate and commit accepted changes before syncing. An unchanged editorial result completes the review without an empty commit.
5. Run the [Myth Scout](./myth-scout.md), including a community search for every completed substantive page.
6. Adjudicate candidates. Record only useful unresolved work or publication decisions in [Myth Backlog](./seo-myths.md). Add worthwhile verified myths to the owning root's `## Myths` section and commit that public change separately.
7. Update [Current Plan](./current-plan.md) with the resume point.

The substantive commit preserves an inspectable factual baseline for editorial review. The primary agent owns evidence, ontology, validation, acceptance, and public myth publication.

## Wiki updates

Store claim-level evidence and SEO explanations in the public page. Preserve private knowledge only when it changes how future work should proceed. Record important unresolved choices or durable reasoning once, and link to their owner.
