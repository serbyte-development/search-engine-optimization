# Google Whole-Page Ranking

Whole-page ranking is Google's page-level ranking and organization layer across web results and other Search features. Court evidence identifies **Tangram**, formerly **Tetris**, as a system that ranks and organizes items across the SERP.

## From Web Ranking to the SERP

```mermaid
flowchart LR
    W[Ranked web results] --> T[Tangram / Tetris]
    F[Search-feature scores / items] --> T
    G[Glue & other signals] --> T
    T --> S[Composed SERP]
```

| Layer | Role |
| --- | --- |
| **Web ranking** | Scores and orders retrieved web documents. |
| **Feature ranking** | Different Search features have their own ranking. |
| **Whole-page ranking** | Ranks and organizes items across the SERP. |
| **SERP** | The composed results page presented to the searcher. |

Google engineer Hyung-Jin Kim described blue links and other Search verticals as having their own ranking. His interview notes identify Tangram/Tetris as an algorithm spanning those features.

## Tangram and Tetris

Google engineer Pandu Nayak testified that Tangram, previously called **Tetris**, handles adding Search features and takes multiple inputs and signals. Plaintiffs' remedies proposed findings characterize whole-page ranking as a key search component and summarize Nayak's testimony as Tangram determining the ranking of all items on the SERP.

The disclosed evidence supports a stage boundary without revealing a complete execution sequence. **[Retrieval](../retrieval/)** and **[Ranking](../ranking/)** produce scored web results; other Search features have their own ranking; Tangram ranks and organizes items at the whole-page layer.

## Glue

**[Glue](./glue/)** is a query-log interaction system related to Navboost that records user activity across non-web SERP elements. Nayak testified that Glue is one signal used by Tangram alongside other inputs; DOJ evidence also describes Glue data as affecting Tangram's output.

```mermaid
flowchart LR
    U[User interactions with Search features] --> G[Glue]
    G --> T[Tangram]
    O[Other inputs & signals] --> T
    T --> S[Whole-page output]
```

## Feature Systems and Whole-Page Ranking

Court-released Google material distinguishes traditional web results from other Search features and states that those features have their own ranking. The disclosed evidence does not provide one universal candidate-generation or scoring architecture for every feature; Tangram operates at the page-level ranking and organization layer.

Entity-driven experiences can use information from the **[Knowledge Graph](../knowledge-graph/)**, but Knowledge Graph entity representation remains separate from whole-page composition. The evidence does not establish one universal rule for when a specific feature appears.

Image, video, shopping, local, and other feature systems have their own retrieval and ranking mechanics. Remedies evidence specifically ties Tangram and Glue-derived signals to whether an AI Overview is shown, while broader AI-mediated retrieval, generation, ranking, and optimization are covered under **[AI SEO](../../ai-seo/)**.

## Feature Selection Can Use Query and Interaction Data

Kim's 2025 interview notes say click/query logs could reveal when Search features are shown. Remedies evidence gives a concrete example: Tangram uses Glue-derived signals to help determine whether to show an AI Overview, while other relevance signals also participate. This supports query- and interaction-derived inputs for at least some feature-selection decisions; exact routing, thresholds, placement rules, and signal weights remain undisclosed.

## What Whole-Page Ranking Means for SEO

A web-result rank does not fully describe final SERP prominence because Google can show separately scored Search features alongside web results. Practical measurement should distinguish:

- web-result ranking from actual SERP prominence;
- traditional listings from feature visibility;
- query classes with materially different result-page compositions;
- changes in document rank from changes in the SERP around the document.

Measure SERP composition and feature visibility under **[SEO Analytics & Measurement](../../seo-analytics/)**. The evidence does not establish a universal optimization method for Tangram or Glue.

## Evidence

> [!NOTE]
> Trial testimony and DOJ filings support distinct web-result and feature scoring, Tangram/Tetris as a page-level ranking/organization system, and Glue as one interaction-derived input. They do not disclose a complete execution sequence, Tangram's full production formula, universal feature thresholds or placement rules, or current signal weights.

<details>
<summary><strong>Sources</strong></summary>

- [DOJ PXR0356 — Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [DOJ Plaintiffs' Remedies Proposed Findings of Fact — whole-page ranking, Tangram, and Glue](https://www.justice.gov/atr/media/1402141/dl)
- [Pandu Nayak trial testimony — Tangram/Tetris and Glue](https://thecapitolforum.com/wp-content/uploads/2023/10/101823-USA-v-Google-PM.pdf)

</details>
