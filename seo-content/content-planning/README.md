# Content Planning

Content planning defines what a resource must accomplish, what information and evidence it needs, and how to judge the finished work.

Court-released Google engineer evidence identifies document **Body** terms as a fundamental input to query-dependent Topicality and describes RankEmbed's semantic query-document representations.[^pxr0356][^pxr0357] Planning shapes the substance that supplies this relevance evidence.

## The Planning Workflow

```mermaid
flowchart LR
    O[Selected search opportunity] --> H[Validate handoff]
    R[Defined resource] --> H
    H --> T[Define reader task]
    T --> S[Bound scope and coverage]
    S --> E[Inspect SERP, competitors, and subject evidence]
    E --> F[Choose format and assets]
    F --> P[Plan proof and original contribution]
    P --> B[Write content brief]
    B --> A[Set acceptance criteria]
    A --> C[Content creation and quality]
```

The output is a **content brief** that carries the editorial decisions into research, drafting, review, design, and implementation.

## Validate the Handoff

Confirm the inputs to the brief:

| Input | What to confirm |
| --- | --- |
| [Keyword Research](../../keyword-research/) | Selected search opportunity, demand and business evidence, related queries |
| [Search Intent](../../keyword-research/search-intent/) | Likely task, secondary or mixed intents, context, search result observations, uncertainty |
| [Information Architecture](../../seo-fundamentals/information-architecture/) | The resource's purpose, why it merits a separate page, and related resources |

[SEO Strategy](../../seo-strategy/) determines which topics and resources should take priority based on search competition and the website's current strengths.

Revisit the site architecture before writing the brief if research reveals the need for separate resources, integration into an existing page, or a different resource type such as a tool or category page.

## Define the Reader Task

State the problem, decision, or action the resource helps the reader complete and its intended outcome. Include the audience's knowledge level, location, constraints, or decision stage where relevant. Define the business role and the limits of the task.

The task can be narrow or complex. Google research on whole-session relevance describes exploratory, comparative, and breadth-oriented search tasks that require several aspects around one theme.[^whole-session] Separate Google research shows users reformulating queries as they clarify complex information needs.[^query-refinement]

A simple factual resource can be complete with little material. A complex comparison or exploratory guide may need several connected explanations, examples, and forms of evidence.

## Bound Scope and Coverage

**Topical coverage** is the information, evidence, examples, functionality, and assets a resource needs to satisfy the reader's task.

Coverage planning combines several evidence types:

| Evidence | What it can reveal | Main limitation |
| --- | --- | --- |
| **Intent profile and query cluster** | Tasks, language, modifiers, related aspects, mixed needs | Some related queries serve independent needs |
| **Current SERP** | Result types, formats, recurring approaches, mixed-intent patterns | A snapshot of Google's current resolution of the query |
| **Competing resources** | Common concepts, useful features, source patterns, weak explanations | Existing pages can share the same omissions or assumptions |
| **Primary and expert sources** | Mechanisms, facts, exceptions, terminology, unresolved questions | Source material may exceed the resource's useful scope |
| **Customer and first-party evidence** | Real questions, objections, examples, decision criteria | Represents the observed audience; broader populations may differ |
| **Neighboring site resources** | Existing coverage, prerequisites, useful links, scope boundaries | Architecture can change as the site evolves |

Google's disclosed ranking architecture supports lexical and semantic query-document relevance.[^pxr0356][^pxr0357] Query refinements can reveal different aspects of one information need.[^query-refinement] Use that evidence to investigate relevant terminology and coverage.

List the information needed to complete the task and mark the claims, comparisons, or decisions that require proof. Separate essential coverage from optional supporting material. Refer independent needs to relevant resources and record unresolved research questions in the brief.

Google discloses no universal requirement for word count, section count, entity count, keyword frequency, or a topical-coverage percentage. A 2025 Ahrefs comparison of five proprietary content-scoring tools across 20 keywords found weak relationships between their scores and rankings overall; the small correlational study also cannot establish ranking causality.[^content-scores]

Use scores and competitor counts as prompts for investigation when useful. Let the resource task and evidence determine completeness.

## Inspect SERP, Competitors, and Subject Evidence

Review search results (SERPs) for representative queries to understand the resources Google currently surfaces and where your content could improve on them.

Look for:

- dominant and mixed resource types, such as tutorials, comparisons, tools, forums, or local results
- recurring reader questions and useful supporting assets
- depth, source quality, and date sensitivity
- contradictions, weak explanations, missing evidence, and opportunities for improvement

Treat recurring competitor patterns as leads. A common section can reflect an important reader need, a convention copied between publishers, or both. Use subject evidence and the reader task to decide its value.

The Search Quality Rater Guidelines explicitly evaluate pages according to purpose and recognize that some page types may have few strong examples available.[^raters] Existing results therefore provide a current comparison set and leave room for stronger approaches.

### Page-level content gaps are planning evidence

Industry tools commonly use competitor keyword gaps to discover missing opportunities.[^content-gap] A site-wide gap can identify an opportunity for a new resource. A page-level gap can reveal an aspect missing from a planned or existing resource. Include it in the brief when it helps complete the reader's task.

## Choose Format and Assets

Some tasks require specific forms of information or functionality, so format belongs in the plan.

| Reader task | Possible delivery needs |
| --- | --- |
| Learn a procedure | Ordered steps, demonstrations, examples, diagrams, or video |
| Compare alternatives | Shared criteria, tables, data, tradeoffs, recommendations with evidence |
| Calculate or transform something | Functional tool or calculator with supporting explanation |
| Understand a complex system | Explanations, diagrams, examples, definitions, evidence, and relationships |
| Evaluate a product or service | First-party testing, comparison criteria, images, measurements, limitations |
| Find a narrow fact | Concise reference information with an appropriate source |

The Search Quality Rater Guidelines treat text, video, images, calculators, maps, product functionality, forums, and other forms as legitimate Main Content.[^raters] Quality depends on whether the Main Content achieves the page's purpose within its context.

Use current SERP patterns as observational evidence when choosing a format.

### Plan supporting assets

Specify the original photographs, screenshots, diagrams, code, datasets, templates, downloads, or media that the resource needs. Account for creation, sourcing, licensing, future maintenance, and any [Technical SEO](../../technical-seo/) constraints on delivery or rendering.

## Plan Proof and Original Contribution

Identify the proof the creator needs before drafting important claims.

Useful evidence requirements include:

- primary or authoritative sources for factual and mechanism claims
- current sources for facts that change over time
- subject-matter expert interviews or review where specialized judgment matters
- firsthand testing or experience where the resource makes experiential claims
- original data where the decision depends on measurements unavailable elsewhere
- comparison criteria and methodology for evaluative content
- explicit uncertainty where evidence remains incomplete or contradictory

The Search Quality Rater Guidelines evaluate Main Content using purpose, effort, originality, skill, and accuracy.[^raters] These criteria help frame editorial review; individual ranking weights remain undisclosed.

### Plan useful differentiation

Original contribution can come from:

- new data or testing
- firsthand experience
- subject-matter expertise
- stronger synthesis of primary evidence
- better examples or demonstrations
- a useful tool, calculator, dataset, or template
- clearer visual explanation
- a decision framework that makes complex evidence actionable

Preserve standard facts and established procedures. Plan original work where it improves the reader's understanding or decision.

Google patent US11720613B2 describes estimating contextual information gain of linked documents relative to information a user has already encountered.[^information-gain] The patent documents a design; current universal ranking use and a reproducible publisher-side score remain unestablished.

## Write the Content Brief

The brief should preserve the important planning decisions and leave room for research and creation to improve the resource.

| Brief field | What to record |
| --- | --- |
| **Resource identity** | The resource and its role within the site |
| **Search handoff** | Selected opportunity, important queries, intent evidence, and uncertainty |
| **Reader task** | The problem or outcome the resource should support |
| **Business role** | Product relevance, conversion role, or other objective where applicable |
| **Required coverage** | Concepts, questions, criteria, steps, entities, or decisions that must be addressed |
| **Out of scope** | Adjacent needs and the resources that address them |
| **SERP and competitor observations** | Useful patterns, weaknesses, contradictions, and hypotheses |
| **Format and assets** | Required delivery form, visuals, examples, tools, data, or media |
| **Evidence plan** | Source requirements, expert input, original work, freshness constraints |
| **Original contribution** | The planned source of added reader value |
| **Acceptance criteria** | Conditions the finished resource must satisfy |
| **Open questions** | Issues the creator should resolve through research |

Ryan Law's practitioner methodology for Ahrefs similarly emphasizes the article goal, audience, important subtopics, uniqueness, and practical instructions. It warns that an over-prescribed brief can remove useful flexibility from the creator.[^content-briefs]

### A brief and an outline serve different purposes

A **brief** defines the editorial job. An **outline** proposes a sequence for presenting the planned substance.

An outline helps when ideas have dependencies, a procedure follows a sequence, or several contributors need a shared structure. A working title and provisional sections can communicate that plan. During [On-Page SEO](../../on-page-seo/), refine the [page content and structure](../../on-page-seo/page-content-and-structure/), including headings, terminology, and prominence, then finalize titles, snippets, links, and image presentation.

### Worked example: Comparing image formats

Suppose a web design agency plans a guide targeting the query "WebP vs AVIF." The guide should help shop owners choose an image format for product photos and demonstrate the agency's technical expertise.

**Coverage and exclusions:** Compare browser support, file size, visual quality, and encoding considerations. Leave the full image optimization tutorial to a separate guide.

**Evidence and format:** If competing guides lack side-by-side tests, plan a comparison using the same source photographs. Record encoder versions, settings, and measured file sizes; include visual samples and a table. Check current compatibility against authoritative sources.

**Acceptance:** Document the test method, limitations, and source dates. The finished guide should help readers choose a format for their own constraints. Keep compatibility and quality comparisons open until research and testing resolve them.

## Set Acceptance Criteria

Define **ready to draft** and **ready to publish** separately.

**Ready to draft:** The task, required coverage, exclusions, and planned contribution are clear. Evidence and critical assets are feasible to obtain, open questions are explicit, and conflicting intent or resource assumptions have been resolved.

**Ready to publish:** The content completes the reader task, stays within scope, supports its claims with appropriate evidence, and represents uncertainty accurately. Required original work, expert input, and assets are complete. Assign any remaining page-level and technical implementation requirements.

[Content Creation & Quality](../content-creation-and-quality/) explains how to research, draft, and verify the resource against these criteria. For an existing page, use [Content Maintenance & Lifecycle](../content-maintenance-and-lifecycle/) to diagnose whether a revised brief or narrower change is needed.

## Myths

### The best SEO brief copies the top results and prescribes every heading, keyword, and word-count target

Top-ranking pages, related queries, and People Also Ask questions are planning evidence. They can reveal recurring needs, useful terminology, and candidate subtopics. They can also represent tangents, separate intents, copied conventions, or material outside the defined resource scope.[^query-refinement]

Use those observations to generate research questions. Google discloses no publisher-facing topical completeness formula, and proprietary content scores have shown weak relationships with rankings in limited practitioner analysis.[^content-scores] Leave the creator room to resolve the task through research.[^content-briefs]

### The dominant SERP format is mandatory

Search results show Google's current resolution of an opportunity. [Search Intent](../../keyword-research/search-intent/) explains how mixed intent and context can lead to variation in results.

The Search Quality Rater Guidelines recognize many legitimate forms of Main Content, including text, video, images, calculators, maps, product functionality, and community content.[^raters] Choose the format that satisfies the task. Revisit the site's architecture when the resource needs a different identity.

### Google's information-gain patent exposes a ranking factor publishers can score

Google patent US11720613B2 describes a contextual information-gain mechanism.[^information-gain] Universal current deployment, ranking weight, and a reproducible publisher-side score remain unestablished. Plan original contributions that improve the resource for readers.

## Evidence and Interpretation

Court-released engineer interviews provide direct evidence for document terms, query-dependent topicality, query decomposition, and semantic query-document representations. Google research supports multi-aspect and reformulated information needs. Rater guidelines describe human evaluation criteria; patents document designs with separate limits on current production use. Ahrefs supplies practitioner methods for brief development and competitor analysis.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^whole-session]: [Google Research: Toward Whole-session Relevance: Exploring Intrinsic Diversity in Web Search](https://research.google/pubs/toward-whole-session-relevance-exploring-intrinsic-diversity-in-web-search/).
[^query-refinement]: [Google Research: Clustering Query Refinements by User Intent](https://research.google/pubs/clustering-query-refinements-by-user-intent/).
[^raters]: [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), September 11, 2025.
[^content-scores]: [Ahrefs: Do Higher Content Scores Mean Higher Google Rankings?](https://ahrefs.com/blog/seo-content-score-study/).
[^content-gap]: [Ahrefs: How to Do a Content Gap Analysis](https://ahrefs.com/blog/content-gap-analysis/), updated February 17, 2025.
[^information-gain]: [Google patent US11720613B2: Contextual estimation of link information gain](https://patents.google.com/patent/US11720613B2/en).
[^content-briefs]: [Ahrefs: How to Create Content Briefs](https://ahrefs.com/blog/content-briefs/), November 1, 2023.
