# Link Earning & Linkable Assets

**Link earning starts with a recurring reason for another publisher to cite you.** It involves identifying external reference needs, creating resources that satisfy them, helping relevant publishers discover them, and preserving what they cite. A **linkable asset** is a resource with a defensible reason for another publisher to reference it.

Plan around the **reference relationship**: a publisher needs to support a claim, attribute a contribution, explain background, enable an action, or direct readers to a primary resource. The asset serves that need, and the publisher independently decides whether to cite it.

[SEO Content](../../seo-content/) owns the research, production, sourcing, licensing, and substantive maintenance of the resource. Link Earning owns the external reference strategy: the linking audience, reference need, citation requirements, distribution plan, and interpretation of the backlink response.

## The Link Earning Workflow

```mermaid
flowchart LR
    A[Audience and reference need] --> B[Brief and resource]
    B --> C[Citation readiness]
    C --> D[Discovery and citations]
    D --> E[Preservation and measurement]
    E --> A
```

Use a **reference-need brief** to record who may cite the resource, why, which material they need, how they discover it, and what must remain accurate after publication.

## Start With the Reference Job

An exploratory study of journalism textbooks and educator interviews found links described as ways to expose sources, provide background, deepen explanations, and show other perspectives.[^journalistic-hyperlink]

A separate large study of links in source-code comments found purposes including attribution, explanation, background information, licenses, and development issues.[^source-code-links]

These findings are population-specific evidence. They support a useful planning question:

> What job does the external reference perform for the publisher and its readers?

| Reference job | What the publisher needs |
| --- | --- |
| **Support a claim** | Original evidence, a measurement, primary document, or reproducible result |
| **Attribute a contribution** | The source of data, an idea, code, quotation, image, or other work |
| **Explain background** | A definition, specification, demonstration, or deeper explanation |
| **Enable an action** | A calculator, template, dataset, tool, code example, or official destination |
| **Curate resources** | A dependable resource that serves a specific audience |
| **Discuss or scrutinize something** | The original material being analyzed, compared, challenged, or reviewed |

The same format can serve several jobs. An original study may support a claim, provide a reusable chart, and supply a dataset. A calculator may be cited as a tool, an implementation example, or a methodology reference.

**Choose the contribution and format around the reference need.** An infographic, survey, or guide still needs a clear reason to be cited.

## Define the Linking Audience by What It Publishes

A **linking audience** consists of people who create or maintain resources that could reasonably need the asset.

Examples include:

- **Researchers** looking for evidence or data
- **Journalists** looking for primary material, statistics, or expert evidence
- **Developers** maintaining documentation or implementation guides
- **Educators** assembling explanations and teaching resources
- **Analysts** publishing comparisons, benchmarks, or market commentary
- **Curators** maintaining directories, reference pages, or recommended-resource lists
- **Subject-matter publishers** explaining the same problem from another angle

Your linking audience can differ from the commercial buyer or ordinary search audience.

A software buyer may compare features. A developer writing an integration guide may need a stable specification. An industry analyst may need a reproducible benchmark. These audiences create different reference requirements around the same product or subject.

### Inspect the cited unit

Inspect the source passage and the specific material it references:

**source passage → reference purpose → cited part of destination → publisher decision**

When reviewing existing citations in the market, ask:

1. What exact statistic, explanation, function, image, document, or example prompted the reference?
2. What population, date, jurisdiction, product version, or technical context did the source require?
3. What competing resources could satisfy the same need?
4. What made the selected source easy or difficult to evaluate?
5. Where did the publisher likely encounter the resource?
6. Does the publisher have linking, attribution, licensing, or editorial restrictions?

Study uncited alternatives and unlinked reuse where possible. Looking only at successful backlinks creates survivor bias.

## Write a Reference-Need Brief

Record these decisions before commissioning the resource.

| Field | Question to answer |
| --- | --- |
| **Publishing audience** | Who maintains the potential reference, and for whom? |
| **Reference need** | What claim, explanation, action, attribution, or source requirement needs support? |
| **Observed examples** | Which real source passages demonstrate the need? |
| **Resource contribution** | What evidence, functionality, organization, or explanation improves the available choices? |
| **Citation unit** | Which table, finding, definition, image, tool, section, dataset, or version is likely to be referenced? |
| **Discovery route** | Where do these publishers encounter resources during their work? |
| **Evaluation requirements** | What methodology, provenance, accessibility, permissions, or institutional rules matter? |
| **Maintenance obligation** | What must remain available and accurate after citation? |
| **Business connection** | Why is serving this publishing audience useful to the organization? |
| **Measurement plan** | What baseline, observation window, acquisition evidence, and outcomes will be recorded? |

The brief can justify a resource with modest direct search demand when the reference need is clear. [Information Architecture](../../seo-fundamentals/information-architecture/) still decides whether that resource deserves a separate identity and where it belongs.

## Choose an Asset That Satisfies the Need

| Asset family | Potential reference value | Primary qualification |
| --- | --- | --- |
| **Original studies, surveys, experiments, benchmarks** | Supplies evidence unavailable elsewhere | Methodology and population support the stated conclusion |
| **Reference databases, statistics collections, glossaries** | Makes recurring facts easier to locate and interpret | Provenance, selection criteria, definitions, and freshness remain visible |
| **Calculators, tools, templates, code** | Performs work that another resource can direct readers to complete | Assumptions, versions, functionality, and continued availability are clear |
| **Documentation, specifications, worked explanations** | Provides an authoritative destination or reusable explanation | Scope, accuracy, stable sections, and version compatibility remain clear |
| **Maps, diagrams, photographs, visualizations** | Supplies visual evidence or explains a difficult relationship | Units, underlying data, attribution, accessibility, and reuse conditions are clear |
| **Primary documents and case evidence** | Exposes the material underlying another account or analysis | Authenticity, context, completeness, and preservation are defensible |

### Original research needs a defensible method

**Originality can create a reference opportunity. The method determines what the result can support.**

For surveys, benchmarks, and experiments, preserve:

- **Scope:** population, sampling frame, collection period, units, and definitions
- **Limitations:** exclusions, missing data, uncertainty, and known limitations
- **Relationships:** sponsors and commercial relationships
- **Method:** enough detail to reproduce or evaluate the result

A newer statistic can measure a different population or definition. Check the underlying denominator and method before presenting it as a replacement for an older finding.

### Curated resources need their own contribution

A statistics page, database, or reference collection can add value through verification, organization, normalization, comparison, interpretation, and maintenance.

Keep primary sources visible. Show which material is original, which is derived, and what the collection contributes.

### Tools need visible assumptions

Calculators, benchmarks, code, and interactive tools can become reference destinations when other publishers can understand what they do and how results are produced.

Expose important inputs, units, assumptions, methods, limitations, and version information. A stable explanatory section or reproducible output may provide a better citation target than a transient application state.

## Make the Resource Ready to Cite

Useful content becomes easier to reference when another publisher can inspect the evidence, identify the cited material, and preserve the relationship.

Data-citation frameworks provide useful guidance. FORCE11's Joint Declaration of Data Citation Principles emphasizes credit, evidence, persistent identification, access, and verification of the cited version or portion.[^force11]

W3C's Data on the Web Best Practices covers provenance, quality information, licensing, identifiers, version indicators, and version history.[^w3c-data] The FAIR principles emphasize findability, accessibility, interoperability, and reuse.[^fair]

Applied to linkable assets, citation readiness includes:

1. **Inspectable evidence.** A reviewer can find the claim or output, understand its scope, identify its source, and see important limitations.
2. **Addressable material.** The resource identifies the relevant section, edition, table, finding, result, or version where useful.
3. **Usable supporting material.** Methods, data, code, images, templates, or documentation are available in forms appropriate to the intended use and access constraints.
4. **Clear reuse conditions.** Licensing, attribution, embed, download, or quotation requirements are understandable.
5. **Accountable maintenance.** Material revisions, corrections, ownership, and superseded evidence can be reconstructed.

These properties make evaluation and reuse easier. The publisher still decides whether to cite the resource.

## Distribute Where Publishers Discover Sources

Help publishers discover the resource through routes they already use:

- search visibility for reference-oriented queries
- subject newsletters and professional communities
- repositories, catalogs, standards collections, and resource directories
- product, developer, teaching, or documentation ecosystems
- owned audiences and existing industry relationships
- direct awareness outreach to relevant publishers
- journalist-facing campaigns when the resource supports a newsworthy story

Google's Dataset Search research is a concrete example of a discovery system designed around people looking for data. Its research discusses scientists and journalists seeking datasets and the metadata required to describe dataset identity and scope.[^dataset-search-paper] The system demonstrates a discoverability mechanism for data assets. It provides no evidence that dataset metadata directly causes backlinks.

### Promotion and earned citation can coexist

Promotion can introduce the resource while the publisher independently decides whether to cite it.

Ahrefs documented a 2020 statistics-page campaign that combined a curated resource with outreach to publishers already citing related statistics. The case reported 515 emails, 473 delivered messages, links from 27 contacted websites, and five additional websites that linked without recorded outreach.[^ahrefs-stats]

The campaign combined several interventions and had no untreated control. Its conversion rate is specific to that campaign. It illustrates a workflow: research a reference need, create a resource for it, and promote it to publishers with that need.

Use [Link Prospecting & Outreach](../link-prospecting-and-outreach/) when the work becomes a one-to-one placement request. Use Digital PR when the primary workflow becomes journalist research, story development, timing, pitching, and media coverage.

## Preserve What Other Publishers Cited

**A live link does not prove the cited evidence is still valid.** The destination can remain reachable while its content stops supporting the source passage.

Pew Research Center checked nearly one million sampled Common Crawl pages from 2013 through 2023 and found substantial disappearance among older web content.[^pew-decay] Separate scholarly research on web references describes **content drift**, where a reachable destination changes after it has been cited.[^content-drift]

Check the destination's availability, function, and evidence separately:

| Dimension | Failure example | Response |
| --- | --- | --- |
| **Availability** | A cited report or file disappears | Restore it or provide an appropriate replacement |
| **Functionality** | A calculator or tool dependency fails | Repair and validate its behavior |
| **Evidence validity** | A benchmark becomes obsolete | Update the current resource and explain the changed scope |
| **Citation integrity** | A historical article cites a figure removed from the current page | Preserve or expose the historical evidence it referenced |

Recurring datasets and benchmarks may need a current overview plus stable editions or snapshots. Preserve meaningful section anchors, version information, and correction history when the reference relationship depends on them.

[SEO Content](../../seo-content/content-maintenance-and-lifecycle/) owns substantive resource maintenance. Link Earning identifies which external reference needs and cited units must survive that maintenance. Technical implementation belongs to [Technical SEO](../../technical-seo/).

## Measure the Resource and the Citations

Use an **asset-and-citation record** to track discovery, references, and maintenance. For each meaningful placement, record:

- source URL, publisher, and actual destination URL
- cited unit, finding, or version, with the surrounding source context
- relationship attributes and type of use: linked, unlinked, embedded, quoted, or syndicated
- first observation and most recent verification
- known acquisition or discovery evidence

Separate four measurement layers:

| Layer | Useful measurements |
| --- | --- |
| **Discovery** | Qualified visits, reference-oriented search exposure, distribution activity, publisher feedback |
| **Acquisition** | Verified referring pages and domains, independent placements, reference purposes |
| **Persistence and accuracy** | Retained citations, lost placements, functioning destinations, continued claim alignment |
| **Downstream outcomes** | Referral use, search performance, subscriptions, leads, commercial contribution |

### Sharing and linking are different outcomes

Large observational content studies have found weak relationships between social shares and backlinks.[^buzzsumo-moz][^backlinko-content]

Social distribution may still help a publisher discover a resource and later cite it. Measure shares and links separately.

### Count editorial decisions as well as URLs

One syndicated story can create many referring URLs from one underlying editorial decision. One publisher can also cite the same resource independently in several distinct contexts.

Report raw pages and domains. Group related placements by publisher or story when those clusters materially change the interpretation.

### Keep acquisition evidence separate from downstream effects

A new backlink can coincide with content revisions, internal-link changes, additional promotion, demand shifts, algorithm changes, and unrelated external links.

Record the baseline and concurrent changes. Cost per verified placement can describe campaign output. Search or revenue causality requires stronger evidence.

## Worked Example: An Annual Industry Benchmark

Suppose an organization publishes an annual benchmark.

**Reference need.** Analysts, journalists, and operators regularly need a current comparison point. Existing articles cite a specific median, segment table, and year-over-year change. The brief records those uses.

**Resource.** SEO Content produces the benchmark and documents sampling, definitions, exclusions, and methodology. The published resource includes:

- a current overview and stable annual edition
- addressable tables and findings, with supporting data downloads where appropriate
- reusable charts with attribution guidance, plus a correction and revision history

**Distribution.** Link Earning distributes the benchmark through those publishers' usual channels. Individual placement requests move to Prospecting & Outreach. A newsworthy launch campaign moves to Digital PR.

**Measurement.** Distinguish direct outreach placements, media coverage, independent citations with an unknown discovery route, syndication, unlinked reuse, retained historical citations, referral use, and downstream search performance.

The benchmark succeeds as a linkable asset when publishers repeatedly find it useful enough to reference and the cited evidence remains dependable.

## Keep Responsibilities Clear

| Work | Primary home |
| --- | --- |
| Linking-audience analysis, reference-need brief, citation requirements, distribution strategy, external reference response | **Link Earning & Linkable Assets** |
| Resource brief, research, production, sourcing, licensing, editorial quality, substantive updates | [SEO Content](../../seo-content/) |
| Individual prospect discovery, qualification, placement requests, follow-up | [Link Prospecting & Outreach](../link-prospecting-and-outreach/) |
| Journalist research, newsworthy story development, pitching, media relationships | **Digital PR** |
| Backlink inventory, placement verification, loss detection, reclamation, profile analysis | **Backlink Analysis & Monitoring** |
| Resource identity, hierarchy, consolidation, editions | [Information Architecture](../../seo-fundamentals/information-architecture/) |
| Redirects, rendering, URL behavior, status codes, indexing implementation | [Technical SEO](../../technical-seo/) |

A single asset can support several workflows. Keep the resource explanation in its primary content home and link the acquisition workflows contextually.

## Avoid Link-Earning Formulas

The available evidence establishes none of these as universal rules:

- a word count that causes more backlinks
- an asset format that reliably earns links
- a minimum number of original data points
- a social-share threshold that predicts citations
- a universal outreach or distribution conversion rate
- a guaranteed backlink yield from original research
- a rule that a newer statistic automatically replaces an older one
- a fixed refresh schedule for every linkable asset
- a rule that a live backlink proves the original citation remains valid

Observational content studies can identify associations. Practitioner campaigns can document what happened in one workflow. Use those findings to form hypotheses and operating ideas, then evaluate the actual reference relationship.

## Myths

### Great content earns links without promotion

**A useful resource still needs a route to the people who might cite it.** Quality and discovery solve different problems. Some publishers will find an asset without direct outreach; that possibility does not make distribution unnecessary.

The Ahrefs statistics-page campaign combined a reference resource with targeted promotion and recorded both contacted and uncontacted linking sites.[^ahrefs-stats] It demonstrates a workable acquisition process, not a guaranteed yield. Plan how the linking audience will encounter the resource, then leave the citation decision with each publisher.

### Social shares reliably predict earned backlinks

**Measure sharing and independent citations separately.** A share can expose an asset to a future linker, but a share count does not establish how many publishers cited it or why.

BuzzSumo and Moz's 2015 study found almost no overall relationship between total shares and referring-domain links in its large mixed sample, while some content groups showed stronger relationships.[^buzzsumo-moz] That historical, observational result does not rule out useful social distribution. It rules out treating broad share counts as evidence that a particular link-earning campaign succeeded.

## Evidence and Interpretation

The evidence for this workflow comes from several different populations. Journalism and software-reference studies help explain why publishers expose source relationships. Data-citation standards establish mature practices for making evidence identifiable and durable. Link-decay and content-drift research establish preservation risks. Practitioner campaigns and large content datasets provide field observations about distribution and acquisition.

These sources do not establish a universal causal model for how a particular asset earns backlinks. **Their strongest combined implication is operational: design around a real reference need, make the cited contribution inspectable, distribute it through the audience's actual publishing workflow, and preserve what the citation depends on.**

Google's disclosed link systems explain why external links can matter to Search, but they provide no publisher-facing asset score or guaranteed link-earning formula. [Link Building](../) owns that broader ranking-system context.

[^journalistic-hyperlink]: Juliette De Maeyer, [*The Journalistic Hyperlink: Prescriptive Discourses About Linking in Online News*](https://scispace.com/pdf/the-journalistic-hyperlink-prescriptive-discourses-about-2cfukqrz6c.pdf), 2012.
[^source-code-links]: Hata et al., [*9.6 Million Links in Source Code Comments: Purpose, Evolution, and Decay*](https://arxiv.org/pdf/1901.07440), 2019.
[^force11]: FORCE11, [Joint Declaration of Data Citation Principles](https://force11.org/info/joint-declaration-of-data-citation-principles-final/), 2014.
[^w3c-data]: W3C, [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/).
[^fair]: Wilkinson et al., [*The FAIR Guiding Principles for scientific data management and stewardship*](https://www.nature.com/articles/sdata201618), March 15, 2016.
[^dataset-search-paper]: Noy et al., [*Google Dataset Search: Building a search engine for datasets in an open Web ecosystem*](https://storage.googleapis.com/gweb-research2023-media/pubtools/4889.pdf), The Web Conference 2019.
[^ahrefs-stats]: Joshua Hardwick, [*Link Building Case Study: How We Built Backlinks With a “Stats” Page*](https://ahrefs.com/blog/link-building-case-study/), August 18, 2020.
[^pew-decay]: Pew Research Center, [*When Online Content Disappears*](https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/), May 17, 2024.
[^content-drift]: Jones et al., [*Scholarly Context Adrift: Three out of Four URI References Lead to Changed Content*](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0167475), December 2, 2016.
[^buzzsumo-moz]: BuzzSumo and Moz, [*Content, Shares, and Links: Insights from Analyzing One Million Articles*](https://d380wq8lfryn3c.cloudfront.net/wp-content/uploads/2015/09/04144737/BuzzSumo-LinksSharesReport-v6.pdf), 2015.
[^backlinko-content]: Backlinko and BuzzSumo, [*We Analyzed 912 Million Blog Posts. Here’s What We Learned About Content Marketing*](https://backlinko.com/content-study), 2019.
