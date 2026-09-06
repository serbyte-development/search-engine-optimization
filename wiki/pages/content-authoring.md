---
summary: "Rules for writing public README landing pages, including style, GitHub Markdown, images, links, and pre-publish checks."
paths:
  - README.md
  - z-assets/
---

# Content Authoring

Before researching or drafting substantive public content, follow the [Editorial Source Methodology](./editorial-source-methodology.md). It defines the preferred research sources, corroboration rules, and evidence boundaries for SEO claims.

## README files are landing pages

Treat every public `README.md` as the **landing page and webpage content for its directory URL**. Its job is to satisfy that directory topic directly as a standalone webpage.

- Write the README as a standalone webpage that directly satisfies the topic represented by its URL.
- Cover the parent topic comprehensively enough that the landing page is useful even if the reader never opens a child page.
- Explain the parent topic directly on the landing page; use child pages for substantially deeper treatment.
- Link to child and related pages where deeper coverage helps the reader, while keeping the landing page coherent on its own.
- Apply the same principle to the root `README.md`: it is the site's home page.

## Style

- Write authoritative, concise, information-dense technical prose.
- Prefer direct declarative statements, short paragraphs, tables, diagrams, and examples.
- Explain mechanisms before tactics; use concrete terms and named systems where supported.
- Avoid hype, filler, SEO clichés, repetition, and formulaic contrast phrasing.
- State uncertainty only where the evidence requires it.
- Define unfamiliar terms on first use.
- Separate direct evidence, supported interpretation, practitioner findings, and hypotheses.

## GitHub Markdown

Use GitHub-flavored Markdown when it improves clarity:

- headings for structure
- tables for comparisons and evidence matrices
- fenced code blocks for implementation examples
- `diff` fenced blocks as a visual highlighting device: prefix a line with `+` for green or `-` for red when that emphasis improves scanning; ordinary prose and examples can use this treatment
- GitHub alerts for important caveats
- `<details>` for secondary depth
- Mermaid for useful process/system diagrams
- relative links for internal navigation

Avoid decorative formatting that adds no information.

## Images

Use images only when they materially improve understanding.

- Prefer Mermaid when a diagram can be expressed cleanly in Markdown.
- Store shared images under `z-assets/images/`.
- Use descriptive kebab-case filenames.
- Always write descriptive alt text.
- Keep the surrounding text understandable without the image.

Example:

```md
![Google Search ranking pipeline from query understanding through reranking](/z-assets/images/google-search-ranking-pipeline.svg)
```

## Internal Links

GitHub already provides breadcrumbs and directory listings. Use README links primarily for useful contextual relationships.

## Pre-publish Check

- Claims trace to approved evidence sources.
- Formatting improves scanability.
- Contextual links are natural.
- Images have descriptive filenames and alt text.
- No section exists only to increase length.

## Human-Facing Editorial Pass

After the primary agent finishes the research, technical draft, evidence review, and ontology checks for a public page, send that completed page through one persistent writing-only subagent before final validation.

On the subagent's first turn, have it read `wiki/AGENTS.md`, `wiki/pages/project-overview.md`, and this page so it understands the repository and writing standard. Reuse that same subagent conversation for later public pages.

The active editor conversation is `seo-web-editor-v3`, started on 2026-09-06 at the user's request for a fresh editor after the Shellby refresh. It replaces `seo-web-editor-v2`. Send subsequent public pages as new turns to `seo-web-editor-v3` with the same writing-only scope.

The editorial subagent owns only human readability:

- natural language
- webpage flow and section order
- transitions
- sentence and paragraph clarity
- scanability
- repetition and awkward phrasing

It does not fact-check, research, change ontology, reinterpret evidence, add claims, remove necessary caveats, change source conclusions, or alter ownership boundaries. It rewrites only the requested public page and preserves technical meaning, links, evidence, and GitHub Markdown.

The primary agent reviews the rewrite for preserved meaning, runs final repository validation, and owns the final commit.
