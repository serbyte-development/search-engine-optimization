# SEO Wiki Maintainer

This vault follows the LLM wiki pattern from Andrej Karpathy's "LLM Wiki" gist (`https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f`): raw sources are read-only evidence, the wiki is maintained markdown, and this file is the schema for future agents.

The vault lives at `/Users/austinserb/Desktop/agent-workspace/projects/seo/wiki`.

## Purpose

- Document the SEO repository experiment: building a complete SEO topical graph using GitHub folders, directory READMEs, files, and contextual links as a website-like information architecture.
- Start with [Project Overview](./pages/project-overview.md) for a brief orientation to what the project is, who it serves, why it exists, and project-wide principles.
- Preserve the SEO architecture hypothesis, research findings, current topical model, and experiment plan across sessions.
- Keep maintained synthesis in the wiki so future agents do not have to rediscover the project from scratch.

## Layers

- `raw/`: supporting source documents and `source-manifest.md`. Treat source material as read-only evidence.
- `pages/`: maintained synthesis. Update existing pages when project facts change.
- `templates/`: page templates for future additions.
- `index.md`: the content map and primary entry point. Update it when pages are added or renamed.
- `log.md`: the append-only maintenance log using `## [YYYY-MM-DD] operation | description` entries.

## Wiki Rules

- Keep pages extremely concise. Each page should answer one distinct question or describe one cohesive subject.
- Minimize overlap between pages. Give facts one natural home and link to that page rather than repeating them.
- Read [Project Overview](./pages/project-overview.md) first for orientation, then use `index.md` to find only the pages relevant to the current question or task.
- Use current repository content for implementation truth and recorded research sources for external findings.
- Cite repository-relative paths for implementation facts.
- If evidence conflicts, preserve the current fact in the wiki and record the conflict with the supporting source.
- Update an existing page before adding one. Add `Verified YYYY-MM-DD` where current or drift-prone claims benefit from it.
- Connect related pages with standard relative Markdown links.
- Keep `Possible Features` clearly labeled as uncommitted ideas, not current behavior or an approved roadmap.
- Do not update the wiki during unrelated work. Update it when the user requests maintenance or the current task changes documented facts.
- Keep internal experiment notes in `wiki/`; keep public-facing topical content outside the wiki.

## Ingest Workflow

1. Record the supporting source in `raw/source-manifest.md`.
2. Read enough of the source to preserve its actual claims and context.
3. Verify drift-prone claims against current repository evidence.
4. Update existing pages before creating a new one.
5. Add backlinks and update `index.md` when pages change.
6. Append a `log.md` entry with the source, pages touched, corrections, and unresolved questions.

## Query Workflow

1. Read [Project Overview](./pages/project-overview.md) for brief project orientation.
2. Read [GitHub SEO Hypothesis](./pages/github-seo-hypothesis.md) for the experiment being tested.
3. Read [Current Plan](./pages/current-plan.md) for current implementation state and next work.
4. Read `index.md` to locate the relevant knowledge modules.
5. Open only the one to three pages needed for the current question or task.
6. Answer from the wiki when it is current enough.
7. Verify drift-prone claims against the repository or relevant service before presenting them as current.

## Lint Workflow

Periodically check for:

- Dead `index.md` entries.
- Orphan pages missing from `index.md` or without inbound links.
- Contradictions between wiki pages.
- Missing repository-path citations or backlinks.
- Stale claims and resolved open questions not folded back into maintained pages.
- Possible features accidentally described as implemented or committed work.
