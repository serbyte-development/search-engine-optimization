---
summary: "Evidence hierarchy, corroboration standard, confidence threshold, and research workflow for substantive public SEO claims."
---

# Editorial Source Methodology

Verified 2026-09-02.

## Purpose

Public SEO content should make strong, defensible claims from the best available evidence. Research should seek direct evidence, corroborate important claims across independent source types, and omit claims that cannot be supported meaningfully.

The goal is not maximal caution. The goal is accurate conclusions stated as strongly as the evidence allows.

## Preferred Research Sources

Prefer these source families when researching substantive SEO claims:

1. **DOJ and court-released Google evidence** — internal exhibits, testimony, depositions, engineer interviews, trial transcripts, and related court-released material.
2. **Google internal technical artifacts** — Content Warehouse, leaked or disclosed internal schemas, presentations, debugging material, and other internal system documentation.
3. **Google patents** — useful for detailed mechanisms Google considered important enough to protect. A patent alone does not establish production use, current use, or ranking weight.
4. **Google Search engineer material** — interviews, talks, testimony, presentations, and technical explanations from engineers who worked on Search, ranking, retrieval, indexing, or closely related systems.
5. **Google-authored Search and information-retrieval research** — papers and studies directly relevant to retrieval, ranking, query understanding, click models, embeddings, entity systems, Search evaluation, or production Search experiments.
6. **Search Quality Rater Guidelines** — evidence for Google's evaluation concepts, terminology, and quality framework. Do not treat rater criteria as direct ranking signals without separate evidence.
7. **Public Google technical implementations** — source code, protocols, crawler behavior, rendering behavior, parsers, or other observable implementations when directly relevant.
8. **High-quality independent studies and experiments** — controlled, reproducible, or methodologically strong research that materially tests an SEO or information-retrieval claim.
9. **Named practitioner sources** — Austin Serb, `WebLinkr`, `0_2_hero`, Joey Hopkins for local search, and other experts when their evidence or field observations are materially useful. Treat practitioner evidence as field evidence, not Google ground truth.

Agents may use additional sources when they materially improve the research. Prefer primary sources, technically rigorous work, and sources close to the underlying mechanism.

## Research Breadth

The preferred-source list is also a discovery requirement. For foundational pages, root ontologies, and mechanism research, run a deliberate pass across every preferred source family before deciding that a family has nothing useful to contribute.

Do not skip patents, internal artifacts, rater guidance, research papers, or practitioner evidence because their relevance is not obvious at the start. Indirect evidence can expose hidden dimensions, relationships, terminology, or constraints that become important only after corroboration with other sources.

A source family may produce no usable evidence. That conclusion should come after searching it, not before. Sources that only support inference must still be labeled according to their evidence boundary.

## Corroboration

For important claims, actively seek corroboration across independent evidence types.

A patent, Content Warehouse field, and DOJ engineer statement describing the same mechanism are much stronger together than any one source alone. Two or three converging evidence classes can justify a strong claim when they genuinely support the same conclusion and do not materially conflict.

Source count alone does not determine confidence. Evaluate:

- **Directness** — whether the source actually establishes the claim or only supports an inference.
- **Independence** — whether sources are genuinely separate evidence streams rather than repetitions of one underlying source.
- **Production relevance** — whether the evidence describes deployed Google Search, an experiment, a patent, an internal concept, or a possible design.
- **Temporal relevance** — whether the evidence may describe an obsolete or historical system.
- **Contradictory evidence** — actively look for credible evidence that weakens or limits the proposed conclusion.

Use an **editorial confidence threshold** rather than requiring certainty. When the combined evidence makes a claim **highly likely to be true, approximately 85% confidence or greater**, state the claim directly and confidently. Treat 85% as an editorial judgment threshold, not a mathematically precise probability. The public document should make strong conclusions from the research rather than defaulting to soft or evasive language.

## Evidence Boundaries

Use evidence according to what it can actually establish:

- Court testimony or internal evidence can support claims about disclosed Search systems and relationships.
- Content Warehouse can establish that fields, concepts, structures, or relationships exist internally; it does not by itself establish current production use, weight, or causal importance.
- Patents establish documented technical mechanisms, not deployment.
- Google research establishes studied mechanisms and experimental results; production use must be explicit or independently corroborated.
- Search Quality Rater Guidelines establish evaluation concepts, not direct ranking signals.
- Practitioner experiments and expert observations can support field conclusions, tactics, and hypotheses, but should not be presented as internal Google facts.

## Community Evidence and Myth Discovery

Community discussion has a separate role from technical truth validation. Reddit and similar practitioner communities can establish that a belief is genuinely held, repeated, misunderstood, or operationalized in the field. They are especially useful for discovering myths worth addressing after a researched page is complete.

Comments from knowledgeable recurring practitioners can provide useful field corroboration, practical nuance, counterexamples, and reader language. Evaluate those comments as practitioner evidence under the same evidence boundaries above.

Do not use Reddit consensus to decide whether a technical claim is true. The completed repository research and the preferred evidence hierarchy determine the correction. Community evidence establishes the existence and practical relevance of the misconception.

The persistent [SEO Myth Scout](./myth-scout.md) runs after the researched page and writing pass are complete, so it can compare community beliefs against an already-established technical baseline.

## Per-Page Research Workflow

Before writing substantive content for a topic:

1. Search every preferred source family for direct or indirect evidence.
2. Record what each useful source actually establishes and what it can only support by inference.
3. Seek independent corroboration for important claims.
4. Check production relevance, date, and contradictory evidence.
5. Separate direct evidence, supported inference, practitioner evidence, and project synthesis.
6. Drop unsupported claims.
7. Write the README around the strongest supported explanation of the topic rather than around a fixed template.
8. Add contextual links only where another topic genuinely helps the reader.
