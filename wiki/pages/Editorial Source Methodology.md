# Editorial Source Methodology

Verified 2026-08-22.

## Purpose

Public SEO content should be evidence-led rather than a rewrite of conventional SEO documentation. Research each page from the strongest available evidence, then separate sourced facts from practitioner interpretation and project synthesis.

## Source hierarchy

1. **Google DOJ trial evidence** — internal exhibits, testimony, depositions, engineer interviews, and other court-released material. Treat directly supported claims as the highest-confidence evidence available to this project.
2. **Google Content Warehouse leak** — use internal systems, modules, fields, attributes, and relationships as evidence that concepts exist. Do not infer that every field is active, weighted, or ranking-critical without corroboration.
3. **Reddit practitioner evidence** — use posts/comments in SEO communities authored by `0_2_hero` or `Weblinkr` for experiments, interpretation, tactics, and counterarguments. Treat these as practitioner evidence, not Google ground truth.
4. **Project synthesis** — connect evidence into practical guidance, but label inference when the underlying sources do not directly establish causality or weighting.

Google Search Central and other public Google SEO documentation are not an editorial source for claims about how to rank. Earlier use of those docs was limited to evaluating the GitHub architecture experiment.

## Confidence model

- **High confidence** — directly supported by strong primary evidence, ideally DOJ material or corroborated internal evidence.
- **Supported** — evidence strongly suggests the mechanism or relationship, but implementation details or weighting remain unknown.
- **Practitioner finding** — based on observed tests, experience, or interpretation from the selected Reddit authors.
- **Hypothesis** — useful project synthesis that remains unverified.

Avoid statements such as “Google ranks X because Y” when the evidence only proves that a system, field, or behavior exists.

## Per-page research workflow

Before writing substantive content for a topic:

1. Collect relevant DOJ evidence.
2. Collect relevant Content Warehouse modules/fields.
3. Find relevant `0_2_hero` and `Weblinkr` Reddit posts/comments.
4. Record what each source actually supports.
5. Separate high-confidence findings, supported interpretations, practitioner findings, and hypotheses.
6. Write the README around the topic naturally rather than forcing a universal template.
7. Add contextual links only where another topic genuinely helps the reader. GitHub already supplies the structural tree through breadcrumbs and directory listings.

## Citation rule

Substantive claims should be traceable to their underlying evidence. Prefer original DOJ exhibits/material, the underlying Content Warehouse evidence, and direct Reddit URLs over secondary summaries whenever available.

## Related

- [GitHub SEO Hypothesis](./GitHub%20SEO%20Hypothesis.md)
- [Topical Graph](./Topical%20Graph.md)
- [Current Plan](./Current%20Plan.md)
