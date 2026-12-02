---
summary: "Public writing standards and a suggested loop for the main agent, deep researcher, editor, and myth scout."
---

# Content Authoring

## Public page contract

Each public README is a standalone landing page for its directory topic. Explain the topic directly; link children where deeper coverage helps. Existing public READMEs provide examples.

Write concise, authoritative, direct sentences. Explain mechanisms before tactics. Synthesize research into confident claims, explanations, and practical conclusions supported by inline citations. Avoid organizing the explanation around what individual sources said. Attribute specific studies or testimony when their scope matters. Include qualifications only when they materially affect the conclusion. Distinguish direct evidence, inference, practitioner findings, and project synthesis. Avoid filler, em dashes, contrastive framing, and repeated explanations. Write in plain, simple direct language.

Use GitHub Markdown when it improves comprehension: short paragraphs, headings, tables, examples, alerts, details, code blocks, or Mermaid. Use relative contextual links; GitHub supplies breadcrumbs and directory listings.

Use images when they explain something useful. Store shared assets in `z-assets/images/`, use descriptive kebab-case filenames and alt text, and keep surrounding prose understandable independently.

Public pages contain reader-facing SEO guidance. Workflow instructions and durable project context belong in this wiki.

## Suggested loop

The main agent is the root orchestrator. This is a useful starting pattern; adapt assignments and iterations to the topic.

1. The main agent chooses a topic, assigns the [Deep Research Agent](./research-agent.md), and waits for its investigation and SERP writing references.
2. The main agent uses the research and ranking articles as inspiration to write the first substantive page, reviews its scope, and commits the draft.
3. The [Editorial Agent](./editorial-agent.md) and [Myth Scout](./myth-scout.md) work in parallel from that draft and research.
4. The editor commits its improvements. The main agent reviews the commit, approves it, or sends another turn with revision instructions.
5. The main agent reviews the myth findings, decides which belong in the public content, and makes any additions. [Myth Backlog](./seo-myths.md) holds useful pending candidates and dispositions.

The main agent owns final scope, factual judgment, and acceptance. Keep [Current Plan](./current-plan.md) useful as the handoff for continuing work.

## Memory

Root `MEMORY.md` holds temporary memory for the topic cluster being created. Agents choose how to organize and use it. Clear it when moving to the next cluster, keeping lessons useful across future pages in [Project Memory](./project-memory.md).
