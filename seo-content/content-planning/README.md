# Content Planning

Content Planning turns a selected search opportunity and defined resource into an editorial specification that a creator can execute and a reviewer can verify.

[Keyword Research](../../keyword-research/) supplies the selected opportunity, query relationships, demand evidence, and intent profile. [Information Architecture](../../seo-fundamentals/information-architecture/) supplies the resource identity and its relationship to neighboring resources. Content Planning defines what the resource must accomplish, what belongs inside it, what evidence and assets it requires, and what makes the finished work acceptable.

Court-released Google engineer evidence places document **Body** terms inside query-dependent Topicality and describes learned systems such as RankEmbed that represent semantic query-document relationships.[^pxr0356][^pxr0357] Planning shapes the substance that later becomes relevance evidence. [On-Page SEO](../../on-page-seo/) owns its page-level expression.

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

Planning begins with three decisions from neighboring disciplines:

| Input | Primary owner | What Planning receives |
| --- | --- | --- |
| **Search opportunity** | [Keyword Research](../../keyword-research/) | Selected query opportunity, demand and business evidence, query relationships |
| **Intent profile** | [Search Intent](../../keyword-research/search-intent/) | Likely task, mixed or secondary intents, context, SERP observations, uncertainty |
| **Resource identity** | [Information Architecture](../../seo-fundamentals/information-architecture/) | What the resource represents, why it exists separately, its parent and neighboring resources |

[SEO Strategy](../../seo-strategy/) determines portfolio priority, sequencing, budget, and resourcing. Content Planning works at the individual resource level.

Planning can expose an upstream assumption that needs revision. If research shows that the intended resource should be two resources, belongs inside an existing resource, or needs a fundamentally different identity such as a tool or category page, return that decision to Information Architecture before writing the brief.

## Define the Reader Task

Start by stating the task the resource should help the reader complete.

A useful task statement identifies:

- the problem, question, comparison, decision, or action the resource addresses
- the intended outcome for the reader
- relevant knowledge level, constraints, location, or decision stage when those conditions change the task
- the business role of the resource where one exists
- the point where the resource's responsibility ends

The task can be narrow or complex. Google research on whole-session relevance describes exploratory, comparative, and breadth-oriented search tasks that require several aspects around one theme.[^whole-session] Separate Google research shows users reformulating queries as they clarify complex information needs.[^query-refinement]

This supports resource-specific planning. A simple factual resource can be complete with little material. A complex comparative or exploratory resource can require several connected dimensions, examples, or forms of evidence.

## Bound Scope and Coverage

For Content Planning, **topical coverage** is the information, evidence, examples, functionality, and supporting assets required for the resource to perform its assigned reader task within its established scope.

Coverage planning combines several evidence types:

| Evidence | What it can reveal | Main limitation |
| --- | --- | --- |
| **Intent profile and query cluster** | Tasks, language, modifiers, related aspects, mixed needs | Related queries do not automatically belong in one resource |
| **Current SERP** | Result types, formats, recurring approaches, mixed-intent patterns | A snapshot of Google's current resolution of the query |
| **Competing resources** | Common concepts, useful features, source patterns, weak explanations | Existing pages can share the same omissions or assumptions |
| **Primary and expert sources** | Mechanisms, facts, exceptions, terminology, unresolved questions | Source material may exceed the resource's useful scope |
| **Customer and first-party evidence** | Real questions, objections, examples, decision criteria | Represents the observed audience; broader populations may differ |
| **Neighboring site resources** | Existing ownership, prerequisites, useful links, scope boundaries | Architecture can change as the site evolves |

Google's disclosed ranking architecture supports lexical and semantic query-document relevance.[^pxr0356][^pxr0357] Google research also shows that query refinements can correspond to different aspects of one information need.[^query-refinement] These mechanisms support researching the language and aspects associated with a task. They provide no publisher-facing topical-completeness formula.

A practical coverage process is:

1. **List the information required to complete the task.** Start from subject knowledge and the intent profile.
2. **Add candidate aspects from search evidence.** Review query refinements, representative results, competitors, and first-party questions.
3. **Identify necessary proof.** Mark claims, comparisons, examples, or decisions that require sources, data, demonstrations, or expert input.
4. **Remove neighboring responsibilities.** Map tangents and independent needs to the resources that own them.
5. **Classify the remaining material.** Separate required coverage from supporting or optional material.
6. **Record unresolved questions.** Give the creator explicit research problems and leave unsupported gaps open.

Google discloses no universal requirement for word count, section count, entity count, keyword frequency, or a topical-coverage percentage. A 2025 Ahrefs comparison of five proprietary content-scoring tools across 20 keywords found weak relationships between their scores and rankings overall; the small correlational study also cannot establish ranking causality.[^content-scores]

Use scores and competitor counts as prompts for investigation when useful. Let the resource task and evidence determine completeness.

## Inspect SERP, Competitors, and Subject Evidence

The live SERP shows how Google is currently resolving the selected opportunity. [Search Intent](../../keyword-research/search-intent/) owns the upstream interpretation of that evidence. Content Planning uses it to inform the editorial specification.

Inspect representative queries for:

- dominant and mixed resource types
- recurring formats such as tutorials, comparisons, lists, reference pages, products, tools, videos, forums, or local results
- common questions and subproblems
- the depth and source quality used for important claims
- useful tables, calculators, demonstrations, examples, images, or video
- freshness or date sensitivity
- contradictions, weak explanations, missing proof, and opportunities for a stronger resource

Treat recurring competitor patterns as candidate requirements. A common section can represent an important reader need, a convention copied between publishers, or both. Use subject evidence and the reader task to decide its value.

The Search Quality Rater Guidelines explicitly evaluate pages according to purpose and recognize that some page types may have few strong examples available.[^raters] Existing results therefore provide a current comparison set and leave room for stronger approaches.

### Page-level content gaps are planning evidence

Industry tools commonly use competitor keyword gaps to discover missing opportunities.[^content-gap] That workflow has two scopes in this knowledge base:

- **Site or portfolio gaps** belong to Keyword Research and SEO Strategy because they identify opportunities the site may want to pursue.
- **Resource-level gaps** can inform Content Planning when they expose a missing aspect inside an already-defined resource.

A competitor covering a topic creates a research lead. The brief should include it only when it advances the assigned reader task.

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

Current SERP patterns can strengthen the case for a format. They remain observational evidence. If the task clearly requires a different resource identity, reopen the Information Architecture decision.

### Plan supporting assets

Identify assets whose absence would weaken the resource:

- original screenshots or photographs
- diagrams and explanatory graphics
- tables or datasets
- code or demonstrations
- calculators, templates, or interactive tools
- video or audio
- downloadable reference material

SEO Content owns the planning, creation, sourcing, licensing, and maintenance of these assets. [On-Page SEO](../../on-page-seo/) owns their page-level presentation, and [Technical SEO](../../technical-seo/) owns delivery and rendering constraints.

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

The Search Quality Rater Guidelines use concepts such as purpose, effort, originality, skill, and accuracy when evaluating Main Content.[^raters] These provide a useful editorial vocabulary. They are evaluation concepts with no disclosed one-to-one ranking weights.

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

Novelty has value when it improves the resource. Standard facts and established procedures should remain accurate when the correct answer resembles other reliable sources.

Google patent US11720613B2 documents a design for estimating contextual information gain of linked documents relative to information a user has already encountered.[^information-gain] Patent evidence establishes a documented mechanism. It provides no publisher-reproducible "information gain score" or proof of a universal current Search ranking factor that content teams can optimize directly.

## Write the Content Brief

The brief should preserve the important planning decisions and leave room for research and creation to improve the resource.

| Brief field | What to record |
| --- | --- |
| **Resource identity** | The resource being specified and its architectural role |
| **Search handoff** | Selected opportunity, important queries, intent evidence, and uncertainty |
| **Reader task** | The problem or outcome the resource should support |
| **Business role** | Product relevance, conversion role, or other objective where applicable |
| **Required coverage** | Concepts, questions, criteria, steps, entities, or decisions that must be addressed |
| **Out of scope** | Adjacent needs and the resources that own them |
| **SERP and competitor observations** | Useful patterns, weaknesses, contradictions, and hypotheses |
| **Format and assets** | Required delivery form, visuals, examples, tools, data, or media |
| **Evidence plan** | Source requirements, SME needs, original work, freshness constraints |
| **Original contribution** | The planned source of added reader value |
| **Acceptance criteria** | Conditions the finished resource must satisfy |
| **Open questions** | Issues the creator should resolve through research |

Ryan Law's practitioner methodology for Ahrefs similarly emphasizes the article goal, audience, important subtopics, uniqueness, and practical instructions. It warns that an over-prescribed brief can remove useful flexibility from the creator.[^content-briefs]

### A brief and an outline serve different purposes

A **brief** defines the editorial job. An **outline** proposes a sequence for presenting the planned substance.

An outline can help when the topic has strong dependencies, a procedure must follow a sequence, or several contributors need a shared structure. Planning can suggest sections and relationships. [Page Content & Structure](../../on-page-seo/page-content-and-structure/) owns the final visible document structure, heading wording, terminology, and prominence decisions.

Working titles can also help communicate the intended resource. Final title-link inputs and snippet presentation belong to On-Page SEO.

## Set Acceptance Criteria

Define **ready to draft** and **ready to publish** separately.

A plan is ready for creation when:

- the resource identity and reader task are clear
- required and out-of-scope coverage are defined
- important evidence can be obtained
- format and critical assets are feasible
- the intended original contribution is understood where one is needed
- unresolved questions are explicit
- upstream resource or intent contradictions have been returned to their owning discipline

The brief can also specify publication criteria for the finished work:

- required questions or decisions are actually addressed
- important claims have appropriate evidence
- planned data, examples, expert input, or assets exist
- known uncertainty is represented accurately
- neighboring-resource boundaries remain clear
- On-Page and Technical implementation dependencies have owners

Content Creation & Quality performs the research, drafting, production, and review that satisfy these criteria.

## Keep Adjacent Work in Its Primary Domain

| Activity | Primary home |
| --- | --- |
| Search demand, intent, keyword discovery, clustering, and opportunity selection | [Keyword Research](../../keyword-research/) |
| Keyword-to-resource mapping, topic/resource clusters, pillar relationships, split and merge decisions | [Information Architecture](../../seo-fundamentals/information-architecture/) |
| Portfolio priorities, content calendars, sequencing, investment, and resourcing | [SEO Strategy](../../seo-strategy/) |
| Research, sourcing, drafting, editing, originality, and production QA | Content Creation & Quality |
| Final headings, keyword placement, visible document structure, titles, snippets, links, and image presentation | [On-Page SEO](../../on-page-seo/) |
| Rendering, structured data, canonicals, redirects, and performance implementation | [Technical SEO](../../technical-seo/) |
| Updating, rewriting, consolidating, repurposing, pruning, and retiring existing content | Content Maintenance & Lifecycle |

**Content optimization** can describe work across several of these domains. Diagnose the actual change before assigning ownership.

## A Practical Content Planning Checklist

For each defined resource:

1. **Validate the handoff.** Confirm the opportunity, intent evidence, resource identity, and strategic assignment.
2. **State the reader task.** Define the outcome the resource should support.
3. **Bound the scope.** List required coverage, exclusions, and neighboring resources.
4. **Study the evidence.** Inspect representative SERPs, competitors, primary sources, and first-party audience evidence.
5. **Choose the format and assets.** Define the delivery form and necessary assets.
6. **Plan the proof.** Identify source, SME, data, testing, and freshness requirements.
7. **Plan the contribution.** State what will make the resource especially useful where differentiation matters.
8. **Write the brief.** Preserve the decisions and open research questions.
9. **Set acceptance criteria.** Define what creation and review must deliver.
10. **Hand off to production.** Let Content Creation & Quality resolve the remaining research and build the resource.

## Myths

### The best SEO brief copies the top results and prescribes every heading, keyword, and word-count target

Top-ranking pages, related queries, and People Also Ask questions are planning evidence. They can reveal recurring needs, useful terminology, and candidate subtopics. They can also represent tangents, separate intents, copied conventions, or material outside the defined resource scope.[^query-refinement]

Use those observations to generate research questions. Define the brief around the reader task, required coverage, evidence, assets, original contribution, and acceptance criteria. Google discloses no publisher-facing formula for topical completeness, and proprietary content scores have shown weak relationships with rankings in limited independent analysis.[^content-scores][^content-briefs]

### The dominant SERP format is mandatory

The SERP shows how Google is currently resolving an opportunity. It provides useful observational evidence about current result types and formats. [Search Intent](../../keyword-research/search-intent/) also documents mixed intent, contextual variation, and the limits of treating one result set as a permanent statement of user need.

The Search Quality Rater Guidelines recognize many legitimate forms of Main Content, including text, video, images, calculators, maps, product functionality, and community content.[^raters] Choose the format that performs the defined reader task. Return the decision to Information Architecture when research reveals that the resource needs a different identity.

### Google's information-gain patent exposes a ranking factor publishers can score

Google patent US11720613B2 documents a design for estimating contextual information gain of linked documents relative to information a user has already encountered.[^information-gain]

Patent publication establishes the documented mechanism. Universal current deployment, ranking weight, and a reproducible publisher-side score remain unestablished. Plan original contribution when it improves the resource for readers and the task being served.

## Evidence and Interpretation

Court-released Google engineer interviews provide direct evidence for document terms, query-dependent topicality, query decomposition, and semantic query-document representations. Google information-retrieval research supports the existence of multi-aspect and reformulated information needs. These mechanisms support task-specific coverage planning. They provide no publisher completeness formula.

The Search Quality Rater Guidelines provide evaluation concepts around page purpose, Main Content formats, effort, originality, skill, and accuracy. Rater criteria are not disclosed ranking weights. Google patents document possible mechanisms with separate production-use limits. Practitioner sources from Ahrefs are used for content-brief and competitor-analysis workflows, with those workflows labeled as practitioner methods.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl).
[^pxr0357]: [DOJ PXR0357: interview with Google engineer Pandu Nayak](https://www.justice.gov/atr/media/1398866/dl).
[^whole-session]: [Google Research: Toward Whole-session Relevance: Exploring Intrinsic Diversity in Web Search](https://research.google/pubs/toward-whole-session-relevance-exploring-intrinsic-diversity-in-web-search/).
[^query-refinement]: [Google Research: Clustering Query Refinements by User Intent](https://research.google/pubs/clustering-query-refinements-by-user-intent/).
[^raters]: [Search Quality Rater Guidelines](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), September 11, 2025.
[^content-scores]: [Ahrefs: Do Higher Content Scores Mean Higher Google Rankings?](https://ahrefs.com/blog/seo-content-score-study/).
[^content-gap]: [Ahrefs: How to Do a Content Gap Analysis](https://ahrefs.com/blog/content-gap-analysis/), updated February 17, 2025.
[^information-gain]: [Google patent US11720613B2: Contextual estimation of link information gain](https://patents.google.com/patent/US11720613B2/en).
[^content-briefs]: [Ahrefs: How to Create Content Briefs](https://ahrefs.com/blog/content-briefs/), November 1, 2023.
