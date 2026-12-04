# Google Glue

**Glue** is Google's broader query-SERP interaction-data system. Court records describe it as a large query-log dataset that includes web-result information plus interactions with other Search features. Glue extends the interaction-history concept used by **[Navboost](../../ranking/navboost/)** across the rest of the SERP, then supplies signals to Google's whole-page ranking system.

This gives Glue a different boundary from web-result ranking. Navboost centers on query-document interaction history for web results. Glue captures a broader query-SERP history that includes the other features shown on the page and interactions with them.

## What Glue Records

The September 2025 remedies opinion describes Glue as a "super query log" containing several classes of data associated with a search response:

| Data class | Disclosed examples |
| --- | --- |
| **Query context** | Query text, language, user location, device type. |
| **What Google showed** | The blue links plus triggered Search features such as images, maps, Knowledge Panels, and People also ask. |
| **SERP interactions** | Clicks, hovers, and time spent on the results page. |
| **Query interpretation** | Spelling corrections, salient query terms, and related query-processing information. |

Google engineer Eric Lehman distinguished Glue's coverage from Navboost: Navboost records clicks on web results for queries, while Glue records other interaction types on other elements of the search page. Court records separately describe Glue as a large query log with statistical signals derived from this broader SERP history.

The disclosed evidence therefore supports a historical, query-linked interaction system. Glue's complete schema, current production formulas, feature-specific transformations, and signal weights remain undisclosed.

## Glue and Navboost

Glue and Navboost share the same general interaction-history family. Pandu Nayak described Glue as Navboost extended to include the other features on the page. The 2025 remedies opinion also says Navboost data is an important component of Glue.

```mermaid
flowchart LR
    Q[Query] --> S[SERP shown]
    S --> W[Web-result interactions]
    S --> F[Search-feature interactions]
    W --> N[Navboost data]
    N --> G[Glue data / signals]
    F --> G
    G --> T[Tangram whole-page ranking]
```

This relationship still gives the systems separate SEO boundaries. **Navboost** belongs under web ranking because its disclosed query-document history helps rank web results. **Glue** belongs under **[Whole-Page Ranking](../)** because its broader SERP interaction data helps inform ranking and selection across Search features.

The historical evidence also identifies a **13-month Glue cache**. That establishes the disclosed configuration at that time. Current retention and any feature-specific windows remain undisclosed.

## Glue Feeds Tangram

Google uses **Tangram**, formerly **Tetris**, at the whole-page layer. Court evidence describes it as ranking and organizing organic features across the SERP using multiple inputs.

Glue is one of those inputs. Nayak testified that Glue is a signal within Tangram, and an internal Google document described Glue as a critical signal in Tetris. Hyung-Jin Kim's 2025 interview notes independently connect click/query log data with deciding when Search features should appear.

For Glue, the important architectural fact is this input relationship. Full Tangram mechanics belong on the **[Whole-Page Ranking](../)** page. Public evidence leaves Tangram's complete execution order, universal feature-triggering formulas, and any direct mapping from a particular user action to a future SERP layout undisclosed.

## AI Overview Triggering

The remedies record gives one concrete modern example of Glue participating in feature selection. Plaintiffs' May 2025 proposed findings state that **Tangram employs signals from Glue to determine whether to show an AI Overview for a user query**, citing remedies testimony from search expert Gregory Durrett. The same record describes Google using search queries and search signals to assess whether an AI Overview is useful or relevant for a query.

That evidence supports a narrow conclusion: Glue-derived signals can participate in deciding **whether an AI Overview appears** for a query.

Public disclosure leaves Glue's role in AI Overview retrieval, grounding, generation, source selection, citations, and language-model training unestablished. The September 2025 remedies opinion treats Glue data used to build search signals and user-side data used to train Search GenAI models as separate data categories. See [Google AI Overviews & AI Mode](../../../ai-seo/google-ai-overviews-and-ai-mode/) for generation, corroboration, and citation selection.

## What Glue Means for SEO

Glue establishes that Google's learning from user interaction extends beyond blue-link clicks. Search-feature visibility can be informed by accumulated behavior associated with queries and the SERP configurations users saw.

No practical "engagement threshold" for triggering a feature is disclosed. No disclosed mapping ties Search Console CTR, one site's isolated feature clicks, or one observed hover metric directly to a Glue value.

For analysis, separate three questions:

- **Web-result rank:** where a document ranks among traditional results.
- **Feature eligibility and ranking:** whether a specialized Search system can produce and score a feature for the query.
- **Whole-page selection:** whether Tangram shows and organizes those features using Glue and other inputs.

That separation prevents changes in SERP composition from being mistaken for changes in web-result ranking.

## Evidence

> [!NOTE]
> Court records strongly support Glue as a broad query-SERP interaction dataset and count-based signal system, its relationship to Navboost, and its role as an input to Tangram. The AI Overview evidence supports Glue participation in triggering for at least that disclosed use case. Glue's complete current schema, weights, feature-specific formulas, universal triggering thresholds, and Tangram's full execution sequence remain undisclosed.

<details>
<summary><strong>Primary sources</strong></summary>

- [U.S. District Court September 2025 Remedies Memorandum Opinion - Glue data, Navboost relationship, and user-interaction data](https://www.govinfo.gov/content/pkg/USCOURTS-dcd-1_20-cv-03010/pdf/USCOURTS-dcd-1_20-cv-03010-3.pdf)
- [DOJ Plaintiffs' Remedies Proposed Findings of Fact - Glue, Tangram, 13-month cache, and AI Overview triggering](https://www.justice.gov/atr/media/1402141/dl)
- [DOJ Plaintiffs' Proposed Findings of Fact - Glue interaction coverage and Tangram relationship](https://www.justice.gov/d9/2024-02/420260.pdf)
- [DOJ PXR0356 - Interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl)
- [Pandu Nayak liability-trial testimony - Glue, Navboost, Tangram/Tetris](https://thecapitolforum.com/wp-content/uploads/2023/10/101823-USA-v-Google-PM.pdf)

</details>
