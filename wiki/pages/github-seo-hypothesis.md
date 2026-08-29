---
summary: "Hypothesis and success criteria for testing whether GitHub repository architecture can behave like a topical website in organic search."
paths:
  - README.md
read_more:
  - pages/topical-graph.md
  - pages/current-plan.md
  - pages/research-findings.md
---

# GitHub SEO Hypothesis

## Question

Can a GitHub repository behave like a topical website in organic search?

## Hypothesis

- The root repository page acts like a homepage.
- First-level folders act like primary navigation and topic hubs.
- A folder containing `README.md` becomes a substantive directory landing page when viewed on GitHub.
- Folder names contribute semantic URL/path context and appear as navigational link text.
- Files and nested folders act like supporting pages beneath a hub.
- GitHub already provides the structural tree through breadcrumbs and directory listings; README links should primarily add meaningful contextual relationships rather than duplicate that navigation.
- Cross-links between related topic hubs can create a broader topical graph instead of a strict tree.

The strongest version of the theory is not "keywords in folder names rank." It is that GitHub provides enough crawlable information architecture to model a content publication: semantic paths, hub pages, breadcrumbs/navigation, supporting documents, and contextual links.

## What would count as success?

Evidence that directory and file URLs independently index and capture meaningful SEO queries, especially outside conventional developer-documentation searches.
