# SEO Experiments & Causal Evaluation

Causal evaluation asks what changed because of an SEO intervention. It compares the observed outcome with a credible estimate of what would have happened without that intervention.

**A rise after a change establishes temporal association.** Demand, seasonality, competitors, search-system changes, tracking, and other releases can move the same series. A causal claim requires a design that addresses credible alternatives.

## Define the Effect You Want to Estimate

State the intervention, affected population, outcome, comparison, and time horizon before examining the result.

A useful question might be: “What effect did adding this internal-link module have on organic visits to eligible category pages during the test period?” It is narrower than asking whether internal links are a ranking factor in every setting.

Agree with [SEO Planning & Prioritization](../../seo-strategy/seo-planning-and-prioritization/) on the minimum useful effect, acceptable harm, implementation cost, and decision rules. Analytics owns whether the design can estimate that effect credibly.

## Choose a Design That Fits the Site

| Design | Useful when | Main threat to interpretation |
| --- | --- | --- |
| Randomized page experiment | Many comparable pages can receive a bounded intervention | Interference between pages, implementation failures, and insufficient power |
| Randomized or staggered market rollout | Markets or locations can be separated operationally | Spillovers, unequal market shocks, and treatment timing |
| Controlled time-series or difference design | Credible untreated comparisons exist | Unstable relationships, different trends, and contaminated controls |
| Interrupted time series | A longer history can describe trend and seasonality | Concurrent events that also change the series |
| Simple before/after comparison | Monitoring or initial investigation is the practical limit | Time-related confounding and regression to the mean |

**Use the strongest credible design the intervention and data can support.** A comparison group changed by the intervention remains contaminated regardless of model sophistication.

## Randomize Pages for a Page-Level SEO Test

SearchPilot's practitioner methodology assigns comparable pages to control and variant groups, changes the variant pages, and observes their outcomes. It requires a suitable page population and enough stable traffic; site-specific eligibility and power still need evaluation.[^split-testing]

Plan the test in order:

1. Define eligibility before allocation so favorable pages cannot be selected after results appear.
2. Randomly assign the experimental units, using appropriate grouping or stratification where needed.
3. Check pre-period behavior and the assignment implementation.
4. Publish the intended treatment consistently on variant pages while preserving the control condition.
5. Verify that crawlers and users can receive the intended page state.
6. Monitor implementation and predeclared guardrails.
7. Estimate the effect with uncertainty using the planned analysis.

Keep one consistent assigned state per tested page during the experiment. Randomizing human visitors between page versions answers a different question from a page-level search test.

![Comparable pages are randomly assigned to an unchanged control or a changed variant, then compared over the same observation window](../../z-assets/images/page-level-seo-experiment.svg)

The allocation unit is the page or chosen page group. Keep the control condition intact and check whether the change also affects control pages before interpreting the difference.

## Account for Interference and Processing

Pages are connected. Changing internal links can affect destinations outside the variant group. Pages may compete for the same query. A sitewide template or navigation change can contaminate both groups.

**Check interference before calling a group untreated.** Identify likely spillover paths before assignment. Choose a larger experimental unit, isolate the treatment, or narrow the claim when interference cannot be avoided.

Crawling and processing also create a lag between deployment and observable exposure to the treatment. Record rollout and verification dates. Distinguish a correctly deployed treatment from one that the relevant systems have had little opportunity to process.

## Build a Credible Counterfactual When Randomization Is Unavailable

Controlled time-series methods can estimate an untreated trajectory from pre-intervention behavior and comparison series. Brodersen and colleagues' Bayesian structural time-series work provides one such approach.[^bsts]

Its usefulness depends on assumptions: controls must remain unaffected by the intervention, and their predictive relationship with the treated series must remain credible after it. **A good pre-period fit supports model adequacy before treatment; post-treatment validity still depends on those assumptions holding.**

For an SEO application:

- Select candidate comparisons using business context, search context, and statistical fit together.
- Check the pre-period relationship and relevant seasonal behavior.
- Inspect concurrent releases, demand shocks, and search changes.
- Use holdout or placebo periods where appropriate to test the method's behavior.
- Examine how the estimate changes under reasonable alternative controls and windows.
- Report where the design remains vulnerable.

A migration that changes the whole site may leave no valid internal control. In that case, limit the conclusion or use a defensible external comparison. **Keep the causal claim within what the available counterfactual can identify.**

## Predeclare Outcomes and Stopping Rules

Choose one primary outcome and a small set of meaningful guardrails before the experiment. Keep exploratory metrics labeled as exploratory.

Ordinary fixed-horizon significance tests can become misleading when repeatedly inspected and stopped at a favorable moment. Use the planned observation window or a sequentially valid method.[^sequential]

Harm monitoring still matters. A broken checkout or inaccessible page can justify intervention for operational reasons. Record the stop and its effect on what the experiment can establish.

## Interpret Effect Size and Uncertainty Together

**Report effect size and uncertainty together.** Include the estimated magnitude, population, period, interval, and assumptions. Statistical significance alone does not tell the business whether the effect is valuable.

For a hypothetical test with an estimated 3% lift and an interval spanning a 4% loss to a 10% gain, the data still permit materially different decisions and nonzero effects in either direction. Whether to test longer, simplify, deploy, or revert depends on the design, cost, reversibility, and harm tolerance.

Use the correct language for the interval produced by the chosen method. A confidence interval and a Bayesian credible interval have different interpretations. Do not attach an arbitrary confidence percentage to a judgment.

Generalize only as far as the tested population and mechanism justify. A successful retail-category template test does not establish the same effect for editorial articles, another country, or every site.

## Keep Attribution Separate From the Causal Result

Analytics attribution assigns credit to observed touchpoints. Experiments ask what would change if the intervention were absent. Large advertising field experiments demonstrate why the distinction matters: observational estimates can fail to reproduce randomized effects.[^gordon]

Those advertising results establish a methodological caution. Organic SEO incrementality remains unquantified by that evidence, so incremental claims require an appropriate design.

## Preserve the Result and Decision

Archive eligibility, allocation, treatment version, implementation evidence, dates, metric definitions, source data, analysis, uncertainty, and concurrent changes.

The final report should state what happened, what the design supports, what remains uncertain, and which decision follows. A negative or inconclusive result is useful when it prevents a costly rollout or narrows the next hypothesis.

[^split-testing]: Craig Bradford, SearchPilot, [What is SEO A/B testing?](https://www.searchpilot.com/resources/blog/what-is-seo-split-testing), updated January 16, 2026. Practitioner methodology for randomized control and variant page groups on suitable site populations.
[^bsts]: Kay H. Brodersen et al., [Inferring causal impact using Bayesian structural time-series models](https://research.google/pubs/inferring-causal-impact-using-bayesian-structural-time-series-models/), Annals of Applied Statistics 9, 2015, pp. 247–274. Counterfactual estimation with explicit control and stability assumptions.
[^sequential]: Ramesh Johari, Leo Pekelis, and David J. Walsh, [Always Valid Inference](https://arxiv.org/abs/1512.04922), 2015. Optional stopping and sequential inference.
[^gordon]: Brett R. Gordon et al., [A Comparison of Approaches to Advertising Measurement](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2018.1135), Marketing Science 38(2), 2019. Advertising experiment comparison; no organic SEO effect size is inferred.
