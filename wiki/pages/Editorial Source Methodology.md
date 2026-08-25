# Editorial Source Methodology

Verified 2026-08-25.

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

## Corroboration

For important claims, actively seek corroboration across independent evidence types.

A patent, Content Warehouse field, and DOJ engineer statement describing the same mechanism are much stronger together than any one source alone. Two or three converging evidence classes can justify a strong claim when they genuinely support the same conclusion and do not materially conflict.

Source count alone does not determine confidence. Evaluate:

- **Directness** — whether the source actually establishes the claim or only supports an inference.
- **Independence** — whether sources are genuinely separate evidence streams rather than repetitions of one underlying source.
- **Production relevance** — whether the evidence describes deployed Google Search, an experiment, a patent, an internal concept, or a possible design.
- **Temporal relevance** — whether the evidence may describe an obsolete or historical system.
- **Contradictory evidence** — actively look for credible evidence that weakens or limits the proposed conclusion.

## Evidence Boundaries

Use evidence according to what it can actually establish:

- Court testimony or internal evidence can support claims about disclosed Search systems and relationships.
- Content Warehouse can establish that fields, concepts, structures, or relationships exist internally; it does not by itself establish current production use, weight, or causal importance.
- Patents establish documented technical mechanisms, not deployment.
- Google research establishes studied mechanisms and experimental results; production use must be explicit or independently corroborated.
- Search Quality Rater Guidelines establish evaluation concepts, not direct ranking signals.
- Practitioner experiments and expert observations can support field conclusions, tactics, and hypotheses, but should not be presented as internal Google facts.

## Weak and Discovery-Only Sources

Ordinary Google Search Central documentation, Search Liaison posts, SEO starter guides, generic Google help pages, and broad industry articles are not preferred evidence for ranking or Search-mechanism claims.

Use ordinary Google documentation when it is the appropriate primary source for explicitly documented observable behavior such as crawling, robots directives, canonicalization, rendering, structured data, protocols, or supported interfaces.

Industry publications, SEO blogs, and secondary summaries may be useful for discovering claims, terminology, experts, studies, patents, or primary evidence. They should not substitute for stronger underlying evidence when that evidence exists.

## Claim Rule

Every substantive SEO claim must have meaningful evidentiary support. If credible evidence for a claim is nonexistent or too weak to support a useful conclusion, drop the claim completely.

Do not fill evidence gaps with conventional SEO wisdom, generic Google guidance, speculation, or softened filler.

When evidence converges, state the conclusion directly. Precision about evidence boundaries should make claims more accurate, not artificially timid.

## Per-Page Research Workflow

Before writing substantive content for a topic:

1. Search the preferred source families most relevant to the topic.
2. Record what each source actually establishes.
3. Seek independent corroboration for important claims.
4. Check production relevance, date, and contradictory evidence.
5. Separate direct evidence, supported inference, practitioner evidence, and project synthesis.
6. Drop unsupported claims.
7. Write the README around the strongest supported explanation of the topic rather than around a fixed template.
8. Add contextual links only where another topic genuinely helps the reader.

## Citation Rule

Substantive claims should be traceable to their strongest underlying evidence. Prefer original court material, internal artifacts, patents, papers, transcripts, implementations, studies, and direct practitioner sources over secondary summaries.

## Related

- [Content Authoring](./Content%20Authoring.md)
- [GitHub SEO Hypothesis](./GitHub%20SEO%20Hypothesis.md)
- [Topical Graph](./Topical%20Graph.md)
- [Current Plan](./Current%20Plan.md)
