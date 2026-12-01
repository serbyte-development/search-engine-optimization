# Content Creation & Quality

Content creation turns a brief into a useful, verified resource through research, writing, asset production, and editorial review. Start with the reader task, scope, and evidence requirements established in [Content Planning](../content-planning/).

Google's disclosed ranking architecture contains a broad Quality/Q* layer alongside query-dependent Topicality.[^pxr0356][^pxr0357] Internal artifacts also represent content-derived concepts such as article effort, review quality, and limited originality scoring.[^quality-nsr][^compressed-quality][^perdoc] These mechanisms establish that content quality can be evaluated computationally. They provide no universal publisher-facing quality score or editorial formula.

## The Creation and Quality Workflow

```mermaid
flowchart LR
    B[Approved content brief] --> R[Build research record]
    R --> E[Research evidence]
    E --> O[Gather original and expert evidence]
    O --> D[Draft resource]
    D --> V[Verify claims and attribution]
    V --> A[Validate supporting assets]
    A --> Q[Editorial quality review]
    Q --> P[Production QA]
    P --> H[Accepted resource handoff]
```

## Define Quality Around the Resource Purpose

**Editorial content quality** describes how well the content serves its purpose through accurate information, evidence, original contribution, appropriate expertise or experience, effort, skill, and depth.

> [!NOTE]
> Google's **Quality/Q*** is a broader ranking system containing page-level and site-level evidence, including PageRank and other signals.[^pxr0356][^pxr0357]

Google's internal `contentEffort` field represents an LLM-based effort estimate for article pages.[^quality-nsr]

The Search Quality Rater Guidelines evaluate Main Content according to purpose and use concepts including effort, originality, talent or skill, and accuracy.[^raters] The appropriate standard changes with the task and consequences. These are evaluation concepts; Google's ranking weights remain undisclosed.

## Build the Research Record

Use the brief to record:

- material questions the resource must answer
- important factual and mechanism claims
- claims that can change over time
- source requirements from the brief
- claims requiring subject-matter expertise or firsthand experience
- planned original tests, data, examples, measurements, or demonstrations
- important disagreements or uncertainty
- required supporting assets
- publication and version dates for evidence likely to become stale

Keep this record for fact-checking and later updates.

## Research the Evidence

Choose sources according to the claim. Trace important claims to the source closest to the underlying fact, then add independent corroboration when the consequences, controversy, or uncertainty justify it.

| Claim type | Strong starting evidence |
| --- | --- |
| Product specification or first-party policy | Current primary documentation from the responsible organization |
| Scientific or technical finding | Original study, technical artifact, standards body, or qualified expert source |
| Legal or regulatory requirement | Current statute, regulation, court material, or responsible agency source |
| Historical event | Contemporary primary material plus strong historical scholarship where useful |
| Firsthand product or service experience | Documented use, testing, measurements, photographs, screenshots, or observations |
| Comparative or evaluative claim | Defined criteria, transparent methodology, evidence for each comparison, and relevant expertise |

“Primary source” describes a relationship to a claim. A company is primary for its own published specifications. Independent evidence can be stronger for claims about that company's reputation, comparative performance, or external effects.

### Preserve provenance

For consequential claims, keep enough information for a reviewer to reconstruct why the statement is supported:

- source URL or document identity
- author, organization, or responsible body where relevant
- publication or version date
- exact section, page, table, or result where useful
- scope and population of the evidence
- important limitations
- whether the final statement is direct evidence, supported inference, practitioner observation, or editorial synthesis

Check how closely each source supports its claim.

## Create Original and Expert Contribution

Originality can come from new information or from substantive work applied to existing information.

Useful forms include:

- original data collection or analysis
- firsthand testing and measurements
- subject-matter expert interviews or review
- practical experience with the process, product, or environment being described
- synthesis of primary evidence that resolves a difficult question
- stronger examples, demonstrations, code, or worked cases
- a useful tool, dataset, calculator, or template
- clearer visual explanation
- a decision framework grounded in evidence

Google's internal `ContentAttributions` structure records credit from one page to another and explicitly says that attribution information is used during ranking to promote the attributed page.[^attributions] Google also holds patents describing original-content and content-author mechanisms.[^originality-patent] These sources establish real source and originality concepts while leaving exact current implementation and weighting unresolved.

`PerDocData.OriginalContentScore` has a narrow documented scope: the field is present only for pages with little content.[^perdoc] That limitation makes it unsuitable as a general publisher originality metric.

### Evaluate substantive contribution

Lexically different wording establishes that text has changed. Evaluate substantive contribution through the useful information, evidence, expertise, experience, analysis, examples, or functionality the resource adds.

Use plagiarism detection to identify copied language, then evaluate substantive contribution separately.

Controlled SearchPilot experiments show why unique wording requires context. One 2022 test gained almost 14% after replacing templated copy with unique content. A later series of 16 tests across six international domains produced 12 inconclusive results.[^unique-test][^unique-series] Unique prose can matter in a particular resource; production quality depends on the job that prose performs.

## Use Experience and Expertise for the Claims They Support

Firsthand experience and specialized expertise provide different forms of evidence.

**Experience** supports claims about what something is like to use, do, encounter, test, or live through. **Expertise** supports technical interpretation, specialized judgment, and factual advice where domain knowledge matters.

The rater guidelines treat both as trust-relevant depending on the page purpose and subject.[^raters] Higher-consequence topics call for stronger accuracy and expertise expectations.

An author bio, credential, or expert-review label can help readers understand provenance when it is accurate. The production value comes from the knowledge, experience, review, and accountability reflected in the content. [On-Page SEO](../../on-page-seo/) covers the separate myth that E-E-A-T is a direct ranking factor.

## Draft From the Evidence and Task

Write for the reader task established in the brief:

- explain mechanisms before prescribing tactics where the subject benefits from causal understanding
- use established terminology accurately
- keep claims within the strength and scope of their evidence, including unresolved uncertainty
- use examples to clarify the actual decision or mechanism
- distinguish facts, inference, field observations, and recommendations
- remove filler that does not advance the reader's task
- keep the scope consistent with the site's [Information Architecture](../../seo-fundamentals/information-architecture/)

Content length follows the work required by the resource. Controlled tests have produced gains from enriching thin pages and gains from removing SEO-oriented category copy on other templates.[^enrichment-test][^remove-test] Production should diagnose missing or unnecessary substance and size the resource to its task.

### SEO copywriting sits inside drafting

SEO copywriting is the writing work that communicates the resource clearly, preserves its search relevance, and supports a commercial action where appropriate.

The broader industry term often includes keyword selection, intent analysis, outlining, drafting, metadata, and internal links.[^seo-writing] Use [Keyword Research](../../keyword-research/) to establish search targets and intent, then use [On-Page SEO](../../on-page-seo/) to refine headings, terminology, titles, snippets, links, and image presentation.

## Verify Claims Before Editorial Polish

Fact-check the substance before treating prose polish as completion.

For material claims:

1. **Locate the supporting source.** Confirm the source exists and was inspected.
2. **Check claim-source alignment.** Verify that the source supports the wording, population, timeframe, and causal strength used in the draft.
3. **Check dates and versions.** Reconfirm facts that can change.
4. **Inspect quotations in context.** Preserve the speaker, scope, and surrounding meaning.
5. **Check calculations and transferred numbers.** Recompute when practical and preserve units or denominators.
6. **Resolve contradictions.** Investigate meaningful disagreement and document the basis for the conclusion.
7. **Label uncertainty.** State limits when evidence remains incomplete.
8. **Verify attribution.** Credit externally derived information according to the source and publishing context.

Google-authored Knowledge-Based Trust research studied factual correctness as a distinct source-trustworthiness dimension across billions of extracted facts.[^kbt] The paper provides research evidence for factual correctness as a trust concept. Current Search deployment remains unestablished.

## Validate Supporting Assets

Create and verify the supporting assets required by the brief, including tables, datasets, screenshots, photographs, diagrams, code, calculators, templates, downloadable resources, audio, video, and interactive features.

Apply the same provenance and accuracy standards to these assets. Label measured values, generated examples, simulated data, and illustrative diagrams appropriately.

Apply [Image SEO](../../on-page-seo/image-seo/) to explain the visual assets in context and [Technical SEO](../../technical-seo/) to address delivery, rendering, structured data, and performance.

## Run Editorial Quality Review

Review the finished substantive resource against both the brief and the evidence record.

| Dimension | Review question |
| --- | --- |
| **Purpose** | Does the content complete the reader task defined in the brief? |
| **Accuracy** | Are material factual claims correct, current enough, and supported at the stated strength? |
| **Evidence** | Are sources appropriate, inspected, and represented within their limits? |
| **Contribution** | Does the resource provide the planned evidence, analysis, experience, examples, data, or functionality? |
| **Experience / expertise** | Do experiential and specialist claims have the right underlying knowledge? |
| **Effort / skill** | Does the production work match the complexity and consequences of the task? |
| **Depth** | Is the required substance present without unnecessary filler? |
| **Clarity** | Can the intended reader understand the explanation and decisions? |
| **Provenance** | Can another reviewer reconstruct where important claims and assets came from? |
| **Scope** | Does the content stay focused on its intended purpose and link readers to relevant related resources? |

Internal Google artifacts make clear that quality representation varies by content type. `CompressedQualitySignals` includes specialized UGC and product-review quality fields alongside broader page and site signals.[^compressed-quality] Editorial review should likewise reflect the resource's actual purpose and medium.

## Run Production QA

### AI-assisted production

AI-assisted creation remains subject to the same editorial acceptance criteria. Generated material requires stronger verification where it introduces additional failure modes.

The September 2025 rater guidelines evaluate generative-AI use through the resulting page purpose and quality.[^raters] Google's March 2024 scaled-content abuse framing focuses on low-value content produced at scale to manipulate rankings across automated, human, and mixed production.[^scaled-content]

FActScore shows that long-form model output can mix supported and unsupported atomic claims, motivating claim-level factual verification.[^factscore] Nature research on semantic entropy documents confident false or unsubstantiated generations and methods that detect only a subset of those failures.[^semantic-entropy]

For AI-assisted production:

- verify generated factual claims against inspected sources
- resolve every generated citation to a real source before publication
- check numbers, names, dates, quotations, and technical details independently
- compare generated summaries with the underlying source and verify every material claim
- review for duplicated structure, unsupported generalization, and lost caveats
- preserve human or accountable editorial review for consequential claims
- record where original data, expert input, or firsthand experience actually came from

A controlled SearchPilot test of AI-generated content produced a 12.6% predicted organic uplift in its US market and an inconclusive result in Australia.[^ai-test] The result is context-specific and provides no universal ranking benefit or safety guarantee. For visibility in AI-generated search answers, see [AI SEO](../../ai-seo/).

### Scaled and programmatic production

Programmatic SEO produces many resources from structured data, repeatable templates, and automated or semi-automated publishing systems.[^programmatic] Review the production system as well as its individual pages:

- source and dataset validation
- template-level claim review
- representative sample review before full publication
- edge-case and anomaly testing
- duplicate or low-value output detection
- source freshness and update rules
- escalation rules for pages requiring human or expert judgment

## Apply Acceptance Criteria and Hand Off

Once the resource satisfies the brief and passes editorial and production review, deliver the content, validated assets, evidence record, and any unresolved constraints. Identify implementation dependencies and who will resolve them. Use the wider [SEO Strategy](../../seo-strategy/) to plan production budgets, staffing, and publishing cadence.

## Myths

### Passing a plagiarism checker proves the content is original

Plagiarism detection can identify copied or closely matching language. Substantive originality comes from the useful information, evidence, experience, expertise, analysis, examples, data, or functionality the resource contributes.

Google's internal `ContentAttributions` structure represents credit from one page to another, and Google patents document mechanisms for identifying original and copied content.[^attributions][^originality-patent] A plagiarism score provides no equivalent measure of reader value or substantive contribution.

### More citations and authority links directly improve rankings

Citations are useful when they let readers and reviewers verify claims, inspect evidence, and understand provenance. Their value depends on claim-source alignment.

Google's `ContentAttributions` documentation describes attribution that gives credit to the attributed page and is used during ranking to promote that page.[^attributions] It provides no publisher-facing citation quota or formula for the citing page.

### Human-written content is inherently higher quality than AI-assisted content

Production method provides one part of the quality diagnosis. The finished resource still needs appropriate accuracy, evidence, contribution, expertise or experience, effort, skill, and verification.

Google's scaled-content framing covers low-value ranking-oriented production across automated, human, and mixed methods.[^scaled-content] A controlled SearchPilot AI-content test produced a positive US result and an inconclusive Australian result.[^ai-test]

AI-detector scores and human rewriting also leave the core QA questions unresolved. Verify claims, citations, provenance, originality, and reader value directly.

### Programmatic SEO is automatically spam

Programmatic production uses repeatable templates, structured data, and automated or semi-automated publishing to create resources at scale.[^programmatic]

Google's scaled-content abuse framing focuses on low-value content produced at scale to manipulate rankings across automated, human, and mixed production methods.[^scaled-content] Scale increases the impact of both useful systems and production defects.

Evaluate the dataset, purpose of each page, factual accuracy, usefulness, template quality, and edge cases.

## Evidence and Interpretation

Court-released Google engineer interviews directly establish Quality/Q* as ranking machinery and describe ranking-signal development using webpage content and human-rater label data. Content Warehouse artifacts establish represented content-derived concepts including article effort, specialized review/UGC quality, limited originality scoring, and source attribution. Their exact current weights and universal deployment remain undisclosed.

The Search Quality Rater Guidelines provide human evaluation criteria. The editorial recommendations synthesize these criteria, Google-authored research, patents, controlled SEO experiments, and independent AI factuality research within their stated limits.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl), January 31, 2025.
[^quality-nsr]: [Google Content Warehouse: QualityNsrPQData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.QualityNsrPQData.html).
[^compressed-quality]: [Google Content Warehouse: CompressedQualitySignals](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.CompressedQualitySignals.html).
[^perdoc]: [Google Content Warehouse: PerDocData](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.PerDocData.html).
[^attributions]: [Google Content Warehouse: ContentAttributions](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.ContentAttributions.html).
[^raters]: [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), September 11, 2025.
[^originality-patent]: [Google patent US10185778B1: Ranking content using content and content authors](https://patents.google.com/patent/US10185778B1/en).
[^unique-test]: [SearchPilot: Unique or templated content?](https://www.searchpilot.com/resources/case-studies/unique-or-templated-content), May 19, 2022.
[^unique-series]: [SearchPilot: How valuable is unique content for SEO?](https://www.searchpilot.com/resources/case-studies/how-valuable-is-unique-content-seo), September 8, 2023.
[^enrichment-test]: [SearchPilot: The SEO Impact of Enriching Page Content](https://www.searchpilot.com/resources/case-studies/the-seo-impact-of-enriching-page-content), April 11, 2025.
[^remove-test]: [SearchPilot: How does removing SEO text impact SEO performance?](https://www.searchpilot.com/resources/case-studies/removing-seo-text-2024), October 31, 2024.
[^seo-writing]: [Ahrefs: SEO Writing](https://ahrefs.com/blog/seo-writing/), December 5, 2023.
[^kbt]: [Google Research: Knowledge-Based Trust: Estimating the Trustworthiness of Web Sources](https://www.vldb.org/pvldb/vol8/p938-dong.pdf), 2015.
[^scaled-content]: [Google: New ways we're tackling spammy, low-quality content on Search](https://blog.google/products-and-platforms/products/search/google-search-update-march-2024/), March 5, 2024.
[^factscore]: [FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation](https://aclanthology.org/2023.emnlp-main.741/), EMNLP 2023.
[^semantic-entropy]: [Nature: Detecting hallucinations in large language models using semantic entropy](https://www.nature.com/articles/s41586-024-07421-0), June 19, 2024.
[^ai-test]: [SearchPilot: Can AI-generated content improve organic traffic?](https://www.searchpilot.com/resources/case-studies/ai-generated-content-improve-organic-traffic), May 31, 2023.
[^programmatic]: [Ahrefs: Programmatic SEO](https://ahrefs.com/blog/programmatic-seo/), updated September 2, 2026.
