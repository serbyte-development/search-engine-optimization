# SEO Experiments & Causal Evaluation

Causal evaluation asks what changed because of an SEO intervention. It compares the observed outcome with a credible estimate of what would have happened without that intervention.

**A rise after a change establishes timing, not causation.** Demand, seasonality, competitors, search-system changes, tracking, and other releases can move the same series. The design must explain how those alternatives are addressed.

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

The strongest feasible design depends on the intervention and data. A sophisticated model cannot repair a comparison group that the intervention also changed.

## Randomize Pages for a Page-Level SEO Test

SearchPilot's practitioner methodology assigns comparable pages to control and variant groups, changes the variant pages, and observes their outcomes. It requires a suitable page population and enough stable traffic; its vendor-specific thresholds are not universal requirements.[^split-testing]

Plan the test in order:

1. Define eligibility before allocation so favorable pages cannot be selected after results appear.
2. Randomly assign the experimental units, using appropriate grouping or stratification where needed.
3. Check pre-period behavior and the assignment implementation.
4. Publish the intended treatment consistently on variant pages while preserving the control condition.
5. Verify that crawlers and users can receive the intended page state.
6. Monitor implementation and predeclared guardrails.
7. Estimate the effect with uncertainty using the planned analysis.

Keep one consistent assigned state per tested page during the experiment. Randomizing human visitors between page versions answers a different question from a page-level search test.

## Account for Interference and Processing

Pages are connected. Changing internal links can affect destinations outside the variant group. Pages may compete for the same query. A sitewide template or navigation change can contaminate both groups.

Identify these paths before assignment. Choose a larger experimental unit, isolate the treatment, or narrow the claim when interference cannot be avoided. Do not describe nominally untouched pages as an unaffected control without checking the mechanism.

Crawling and processing also create a lag between deployment and observable exposure to the treatment. Record rollout and verification dates. Distinguish a correctly deployed treatment from one that the relevant systems have had little opportunity to process.

## Build a Credible Counterfactual When Randomization Is Unavailable

Controlled time-series methods can estimate an untreated trajectory from pre-intervention behavior and comparison series. Brodersen and colleagues' Bayesian structural time-series work provides one such approach.[^bsts]

Its usefulness depends on assumptions: controls must remain unaffected by the intervention, and their predictive relationship with the treated series must remain credible after it. A good pre-period fit does not prove those assumptions will hold.

For an SEO application:

- Select candidate comparisons based on business and search context, not only statistical fit.
- Check the pre-period relationship and relevant seasonal behavior.
- Inspect concurrent releases, demand shocks, and search changes.
- Use holdout or placebo periods where appropriate to test the method's behavior.
- Examine how the estimate changes under reasonable alternative controls and windows.
- Report where the design remains vulnerable.

A migration that changes the whole site may leave no valid internal control. In that case, limit the conclusion or use a defensible external comparison; do not force a causal label onto an unidentifiable effect.

## Predeclare Outcomes and Stopping Rules

Choose one primary outcome and a small set of meaningful guardrails before the experiment. Keep exploratory metrics labeled as exploratory.

Ordinary fixed-horizon significance tests can become misleading when repeatedly inspected and stopped at a favorable moment. Use the planned observation window or a sequentially valid method.[^sequential]

Harm monitoring still matters. A broken checkout or inaccessible page can justify intervention for operational reasons. Record the stop and its effect on what the experiment can establish.

## Interpret Effect Size and Uncertainty Together

Report the estimated magnitude, population, period, uncertainty interval, and assumptions. Statistical significance alone does not tell the business whether the effect is valuable.

For a hypothetical test with an estimated 3% lift and an interval spanning a 4% loss to a 10% gain, the data still permit materially different decisions. It is not evidence that the change has exactly no effect. Whether to test longer, simplify, deploy, or revert depends on the design, cost, reversibility, and harm tolerance.

Use the correct language for the interval produced by the chosen method. A confidence interval and a Bayesian credible interval have different interpretations. Do not attach an arbitrary confidence percentage to a judgment.

Generalize only as far as the tested population and mechanism justify. A successful retail-category template test does not establish the same effect for editorial articles, another country, or every site.

## Keep Attribution Separate From the Causal Result

Analytics attribution assigns credit to observed touchpoints. Experiments ask what would change if the intervention were absent. Large advertising field experiments demonstrate why the distinction matters: observational estimates can fail to reproduce randomized effects.[^gordon]

Those advertising results do not quantify organic SEO incrementality. They support requiring an appropriate design before calling attributed outcomes incremental.

## Preserve the Result and Decision

Archive eligibility, allocation, treatment version, implementation evidence, dates, metric definitions, source data, analysis, uncertainty, and concurrent changes.

The final report should state what happened, what the design supports, what remains uncertain, and which decision follows. A negative or inconclusive result is useful when it prevents a costly rollout or narrows the next hypothesis.

[^split-testing]: Craig Bradford, SearchPilot, [What is SEO A/B testing?](https://www.searchpilot.com/resources/blog/what-is-seo-split-testing), updated January 16, 2026. Practitioner page-randomization workflow and site suitability; vendor thresholds and unrelated rendering claims are not adopted here.
[^bsts]: Kay H. Brodersen et al., [Inferring causal impact using Bayesian structural time-series models](https://research.google/pubs/inferring-causal-impact-using-bayesian-structural-time-series-models/), Annals of Applied Statistics 9, 2015, pp. 247–274. Counterfactual estimation with explicit control and stability assumptions.
[^sequential]: Ramesh Johari, Leo Pekelis, and David J. Walsh, [Always Valid Inference](https://arxiv.org/abs/1512.04922), 2015. Optional stopping and sequential inference.
[^gordon]: Brett R. Gordon et al., [A Comparison of Approaches to Advertising Measurement](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2018.1135), Marketing Science 38(2), 2019. Advertising experiment comparison; no organic SEO effect size is inferred.
