# Content Authoring

## Style

- Write compact, information-dense technical documentation.
- Prefer short sections, lists, tables, and examples over narrative prose.
- Separate direct evidence, supported interpretation, practitioner findings, and hypotheses.

## GitHub Markdown

Use GitHub-flavored Markdown when it improves clarity:

- headings for structure
- tables for comparisons and evidence matrices
- fenced code blocks for implementation examples
- `diff` fenced blocks as a visual highlighting device: prefix a line with `+` for green or `-` for red when that emphasis improves scanning; the content does not need to be a literal code diff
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
![Google ranking flow from query understanding through reranking](/z-assets/images/how-search-engines-work/google-ranking-flow.png)
```

## Internal Links

GitHub already provides breadcrumbs and directory listings. README links should primarily add useful contextual relationships rather than duplicate structural navigation.

## Pre-publish Check

- Claims trace to approved evidence sources.
- Formatting improves scanability.
- Contextual links are natural.
- Images have descriptive filenames and alt text.
- No section exists only to increase length.
