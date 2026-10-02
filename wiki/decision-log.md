# Decision Log

Preserve major historical reasoning that helps a future agent understand why the project took its current direction.

Add an entry when a significant decision, reversal, discovery, rejected approach, validation, or lesson from real usage would be useful to understand later and its reasoning is not obvious from the current code, wiki, or Git history.

Do not use this as a changelog. Routine implementation changes, wiki maintenance, generated output, and tests run do not belong here.

Format:

```markdown
## YYYY-MM-DD — Short description

[What changed in the project's direction or understanding, why, and any rejected alternative or discovered constraint worth preserving.]
```

## 2026-09-04 — Added persistent human-facing editorial pass

Public SEO pages now receive a second writing-only pass after research and technical drafting are complete. One persistent editorial subagent is reused across pages so human readability, natural webpage flow, transitions, and scanability stay consistent. The subagent does not research or fact-check and cannot change ontology, evidence conclusions, or technical boundaries; the primary agent retains those responsibilities and performs final validation.

## 2026-09-04 - Split Technical SEO into seven implementation systems

Blank-slate Technical SEO research separated publisher implementation from Google's internal crawling/indexing mechanisms and from Information Architecture's resource-identity decisions. The durable Level 2 model is Crawlability, Indexability, Canonicalization, Redirects and Status Codes, JavaScript SEO, Structured Data, and Web Performance. XML sitemaps, robots.txt, crawl budget, audits, migrations, facets, mobile-first implementation, and hreflang remain subordinate or cross-cutting because they either implement one of those systems or belong primarily to another root.

## 2026-09-07 — Added post-editor myth discovery

Public SEO myths are now discovered after substantive research and the writing pass are complete. The persistent myth scout uses the finished page and supporting wiki research as technical ground truth, searches Reddit and other practitioner discussion to find beliefs people actually hold, and may return no publishable myth. Community evidence establishes recurrence and practical relevance; the normal editorial evidence hierarchy establishes the correction. Public README files remain reader-facing and must not expose agent, wiki, commit, or repository-building workflow details.

## 2026-09-08 — Rejected content agnosticism after focused quality review

An initial On-Page myth treated a universal prose-quality score as unsupported and avoided claiming that Google directly evaluates content quality. A focused follow-up review separated Q* from prose quality and then found stronger independent evidence: PXR0356 says ranking-signal development uses webpage content and structure, current Google documentation confirms production systems for original/helpful/reliable/review quality, and Content Warehouse documents LLM-based article-effort estimation plus specialized content-quality classifiers. The durable conclusion is that Google is not content agnostic, while no evidence establishes one universal editor-like writing score applied to every page.

## 2026-09-08 — Split On-Page SEO into four publisher systems

Blank-slate On-Page research separated page-level publisher implementation from content creation, information architecture, technical delivery, and Google's internal ranking mechanisms. The durable Level 2 model is Page Content & Structure, Titles & Snippets, Internal Linking, and Image SEO. The model groups individual elements such as headings, title tags, meta descriptions, anchors, and alt text beneath coherent publisher workflows instead of mirroring Google's internal processing components one-for-one. Video SEO remains deferred because its durable scope currently crosses several roots and platform-specific systems.

## 2026-09-20 - Refocused wiki on project continuation

The wiki accumulated public SEO explanations and a second topic tree, increasing reading cost and creating competing maintenance surfaces. Keep project purpose, working contracts, resume state, unresolved choices, and durable decision rationale in the wiki. Public READMEs own SEO explanations and evidence. This boundary governs future wiki additions.

## 2026-09-20 - Split SEO Content into three editorial lifecycle workflows

Blank-slate root research defined SEO Content as the editorial lifecycle of an already-selected search opportunity and already-defined resource. The initial Level 2 model is Content Planning, Content Creation & Quality, and Content Maintenance & Lifecycle. Content audits stay inside lifecycle because their output is a keep/update/rewrite/consolidate/retire decision; content quality stays with creation because production and quality review share evidence and workflow. Programmatic SEO remains deferred until focused research resolves its ownership across content production, strategy, information architecture, and technical implementation.

## 2026-09-21 - Split Link Building into four external-relationship workflows

Blank-slate root research defined Link Building as acquisition and stewardship of external hyperlinks, separate from Authority's conceptual model of link-derived strength and Internal Linking's same-site implementation. The initial Level 2 model is Link Prospecting & Outreach, Link Earning & Linkable Assets, Digital PR, and Backlink Analysis & Monitoring. Individual tactics such as competitor backlink analysis, broken-link building, resource-page outreach, guest contributions, unlinked mentions, and reclamation stay subordinate because they share the workflows and evidence of those four systems.

## 2026-10-02 — Use exact product contracts for implementation claims

Applied the existing Public Google implementations source family to exact API, reporting, participation, and annotation contracts, including hreflang and ProductGroup syntax. Historical papers, internal schemas, and engineer disclosures cannot by themselves define today's supported controls or report fields; implementation guidance needs the current contract.

Use those contracts only for their operational semantics. Ranking weights, causal effects, and deployment claims still require appropriate independent evidence. General Google SEO advice remains excluded under the research methodology. Record the check date and revisit the implementation claim when its contract changes.

## 2026-10-02 — Reopened acceptance around reader utility

Austin rejected the first completion pass despite its research and mechanical review: administrative workflows, policy-led framing, source-by-source summaries, and repeated caveats displaced useful SEO conclusions. The 28 affected public READMEs were substantively rewritten by the main author around mechanisms, practical ranking decisions, and diagnostic evidence. Researcher and editor reviews challenged the synthesis, with final factual and prose judgment retained by the main author. Preserve this acceptance standard for future pages; polished process documentation is insufficient for the public audience.
