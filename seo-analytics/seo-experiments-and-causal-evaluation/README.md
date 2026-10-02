# SEO Experiments & Causal Evaluation

**Test a plausible SEO change when the result could alter a meaningful rollout decision.** Template edits, internal-link modules, category layouts, and localization choices can be useful candidates when enough comparable pages exist.

A rise after deployment does not isolate the intervention. Demand, seasonality, competitors, algorithm changes, tracking, and concurrent releases can move the same series. The design must estimate what would have happened without the change.

## Choose the Comparison Before the Change

| Situation | Useful design | Main threat |
| --- | --- | --- |
| Many comparable pages can receive a bounded change | Randomized page experiment | Spillovers, inconsistent treatment, insufficient traffic |
| Markets or locations can be separated | Randomized or carefully designed staggered rollout | Unequal shocks, spillovers, treatment timing |
| Randomization is unavailable but untreated comparisons exist | Controlled time series or difference design | Broken relationships, differing trends, contaminated controls |
| No credible comparison exists | Descriptive before/after monitoring | Concurrent causes remain unresolved |

A sophisticated model cannot repair a control group changed by the same intervention. Choose the strongest comparison the site and question genuinely support.

## Randomize Pages for a Page-Level Search Test

Assign eligible comparable pages to control and variant groups, then keep each page's assigned state consistent. SearchPilot describes this publisher-side SEO testing approach.[^split-testing]

![Comparable pages are randomly allocated to unchanged control or changed variant groups, then compared over the same observation window](../../z-assets/images/page-level-seo-experiment.svg)

Before deployment:

1. Define the eligible population and allocation method.
2. Check pre-period behavior and whether available traffic can support a useful decision.
3. Choose the primary outcome, smallest worthwhile effect, and guardrails.
4. Specify the intervention, analysis, observation window, and stopping rule.

After deployment, verify that the intended page state reaches crawlers and users. Record processing observations and concurrent changes.

Randomizing human visitors between page versions answers a different question. A page-level SEO test studies search performance of consistently treated resources.

## Check Whether the Control Is Really Untreated

Internal links can affect destinations outside the variant group. Pages can compete for the same queries. A shared navigation or template release can change both groups.

Map likely spillovers before allocation. Group connected pages when appropriate, isolate the intervention, or narrow the claim when separation is impossible.

Crawl and processing delays also separate deployment from effective exposure. A correctly shipped test may still have had little opportunity to affect Search. Choose the observation plan with that lag in mind instead of declaring failure after an arbitrary number of days.

## Use Counterfactual Models With Their Assumptions Intact

When randomization is unavailable, controlled time-series methods can estimate an untreated path from pre-intervention behavior and comparison series. Brodersen and colleagues' Bayesian structural time-series method is one example.[^bsts]

Two assumptions matter directly to SEO:

- The controls remain unaffected by the intervention.
- Their predictive relationship with the treated series remains credible afterward.

Good pre-period fit supports the model before treatment; it does not prove those assumptions survived a migration or market shock.

Select controls using business context and statistical behavior together. Check holdout or placebo periods where suitable, inspect concurrent changes, and compare reasonable alternative controls and windows. A sitewide migration may leave no valid internal comparison.

## Predeclare the Decision Rules

Choose one primary outcome and a small set of meaningful guardrails. Keep exploratory metrics labeled as exploratory.

Ordinary fixed-horizon significance tests can become misleading when repeatedly inspected and stopped at a favorable moment. Use the planned horizon or a method designed for sequential decisions.[^sequential]

Operational harm can still justify stopping. A broken checkout should be repaired immediately; document the stop and what it changes about the experiment's interpretation.

Prepare the decisions before results arrive:

| Result | Decision |
| --- | --- |
| Useful supported gain, healthy guardrails | Consider rollout with implementation verification |
| Material harm | Revert or repair according to the risk threshold |
| Inconclusive estimate | Compare the remaining uncertainty with cost, reversibility, and the value of more evidence |
| Broken treatment or measurement | Repair the design before interpreting business impact |

## Read Magnitude and Uncertainty Together

A hypothetical 3% estimated lift with an interval spanning a 4% loss to a 10% gain still permits materially different business outcomes. “Not significant” does not mean zero effect.

Report the estimate, interval, tested population, period, and assumptions. Use the correct interpretation for a confidence interval or Bayesian credible interval. Statistical significance alone does not establish commercial value.

Generalize through the tested mechanism and population. A retail-category result does not automatically transfer to editorial articles or another market.

## Keep Attribution Separate From the Experiment

Attribution allocates credit to observed touchpoints. The experiment asks what changes without the intervention. Advertising field experiments show that observational estimates can diverge from randomized results even with extensive data.[^gordon] Their effect sizes do not quantify organic SEO.

Preserve the allocation, treatment, implementation checks, data, analysis, and concurrent changes needed to reconstruct the decision. A negative or inconclusive result is useful when it prevents an expensive rollout or identifies a better next test.

[^split-testing]: Craig Bradford, SearchPilot, [What is SEO A/B testing?](https://www.searchpilot.com/resources/blog/what-is-seo-split-testing), updated January 16, 2026. Practitioner methodology for randomized control and variant page groups on suitable site populations.
[^bsts]: Kay H. Brodersen et al., [Inferring causal impact using Bayesian structural time-series models](https://research.google/pubs/inferring-causal-impact-using-bayesian-structural-time-series-models/), Annals of Applied Statistics 9, 2015, pp. 247–274. Counterfactual estimation with explicit control and stability assumptions.
[^sequential]: Ramesh Johari, Leo Pekelis, and David J. Walsh, [Always Valid Inference](https://arxiv.org/abs/1512.04922), 2015. Optional stopping and sequential inference.
[^gordon]: Brett R. Gordon et al., [A Comparison of Approaches to Advertising Measurement](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2018.1135), Marketing Science 38(2), 2019. Advertising experiment comparison; no organic SEO effect size is inferred.
