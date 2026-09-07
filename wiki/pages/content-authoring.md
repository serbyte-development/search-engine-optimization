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
- Write direct, positive, declarative sentences that state what something is, does, means, or controls.
- Avoid contrastive negation and antithetical framing. Do not use constructions such as “X, not Y,” “X rather than Y,” “X is a preference, not a command,” or “X doesn’t do Y; it does Z.” State each point directly and declaratively.
- Prefer short paragraphs, tables, diagrams, and examples when they improve clarity.
- Explain mechanisms before tactics; use concrete terms and named systems where supported.
- Avoid hype, filler, SEO clichés, and repetition.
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

After the primary agent finishes the research, technical draft, evidence review, ontology checks, and validation for a public page, **commit the substantive draft before editorial review**. Then send that committed page through the persistent writing-only editor defined in [Editorial Agent](./editorial-agent.md).

The editor applies worthwhile writing and GitHub Markdown improvements directly to the target README. It may leave the page unchanged when no meaningful improvement is available. The primary agent then reviews the Git diff, validates the accepted result, and creates the final editorial commit before syncing.

The full two-commit workflow, editor permissions, presentation responsibilities, and guardrails live in [Editorial Agent](./editorial-agent.md). Do not duplicate or reinterpret that contract here.

The active editor conversation is `seo-web-editor-v4`, started on 2026-09-06 at the user's request for a fresh writing-only editor. It replaces `seo-web-editor-v3`. Send subsequent public pages as new turns to `seo-web-editor-v4` with the same writing-only scope.
