---
summary: "Mandatory startup context: the SEO knowledge-base experiment, public GitHub content model, and project-wide ontology constraints."
read_more:
  - pages/github-seo-hypothesis.md
  - pages/current-plan.md
---

# Project Overview

This repository is both an open-source SEO knowledge base and a live experiment in whether GitHub repository architecture can behave like a topical website in organic search.

## Mental Model

The public repository is the site. The root `README.md` is the homepage, first-level topic directories are authority hubs, every public directory `README.md` is that directory's landing page, and nested directories/files provide deeper coverage. Contextual links connect related resources into a graph.

`wiki/` is private maintainer context. Public topical content stays outside it.

## Global Invariants

- The 13 first-level authority hubs are the locked initial root ontology. Change a root only when substantial evidence shows the model is wrong.
- Child structure is evidence-driven. Do not create placeholder topic directories before substantive landing-page content is ready.
- Give each concept one primary ontology home; represent cross-cutting relationships with contextual links instead of duplicate branches.
- For root ontology, foundational, and Google-mechanism research, every preferred source family in the Editorial Source Methodology must be deliberately searched before the research can be treated as complete. Apparent irrelevance is not a reason to skip a source family.
- Public SEO claims follow the [Editorial Source Methodology](./editorial-source-methodology.md); content structure and style follow [Content Authoring](./content-authoring.md).
