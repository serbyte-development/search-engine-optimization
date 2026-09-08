---
summary: "Private backlog of SEO myth candidates, validation state, community evidence, ownership, and publication decisions."
---

# SEO Myths

This page tracks myth candidates discovered from practitioner communities and validated against completed repository research. It is private maintainer context. Public root pages contain only myths that survive review and materially help readers.

## Status Model

- **Seed**: known candidate queued for a future myth-discovery pass.
- **Candidate**: community evidence shows the belief is genuinely held or repeated.
- **Verified**: completed repository research supports treating the belief as materially false or misleading.
- **Published**: added to the owning public root's `## Myths` section.
- **Rejected**: too trivial, weakly evidenced, semantically narrow, isolated, or not materially harmful.
- **Pending research**: plausible myth whose technical correction depends on a substantive page that is not complete yet.

## Technical SEO

| Myth | Status | Owner | Current rationale |
| --- | --- | --- | --- |
| **Submitting a sitemap gets pages indexed.** | Published | Technical SEO / Crawlability | The completed Crawlability research establishes sitemaps as discovery hints without a crawling or indexing guarantee. The first myth-scout pass found repeated Reddit confusion around submitted/discovered sitemap URLs remaining unindexed. Published on the Technical SEO root. |
| **Structured data improves organic rankings.** | Published | Technical SEO / Structured Data | The completed Structured Data research establishes that structured data by itself is not a generic ranking factor. The post-editor scout found repeated Reddit debate and causal attribution around schema-driven ranking gains. Published on the Technical SEO root. |
| **Improving Core Web Vitals is a reliable ranking-growth strategy.** | Published | Technical SEO / Web Performance | The completed Web Performance research confirms CWV ranking use while finding no disclosed or dependable ranking-lift expectation. The post-editor scout found repeated Reddit overstatement of CWV as a ranking-growth tactic. Published on the Technical SEO root. |

Do not add generic facts merely because they can be phrased as a misconception. A myth should reflect a real practitioner belief that changes decisions in a materially wrong direction.

## Recording a Scout Result

For each candidate worth retaining, record:

- owning root and relevant completed page
- status
- common wording of the belief
- Reddit/community threads showing the belief is held or repeated
- practitioner comments that materially improve the correction
- researched correction and supporting wiki page
- practical consequence of believing the myth
- publish/reject decision and rationale

Keep raw community quotations concise. Prefer links and summarized evidence unless the exact wording is important.

## 2026-09-07 Technical SEO Scout Pass

The first pass initialized persistent scout `seo-myth-scout-v1` against the completed Technical SEO root and its substantive children through JavaScript SEO.

### Verified

**Submitting a sitemap gets pages indexed.**

- Community recurrence: [r/SEO: Indexation Problem & Sitemap](https://www.reddit.com/r/SEO/comments/1qvmglh/indexation_problem_sitemap/) treats roughly 400 URLs reported as discovered from a submitted sitemap as an indexing-stage question; a knowledgeable reply correctly explains that the count only establishes discovery from the sitemap. [r/SEO: Google Won't Use Your Sitemap File If Its Not Convinced Of New/Important Content](https://www.reddit.com/r/SEO/comments/1vcsdgd/google_wont_use_your_sitemap_file_if_its_not/) explicitly calls out the recurring advice to check XML sitemaps for `Crawled - currently not indexed` URLs even after discovery has already happened. [r/SEO: GSC sitemap index not showing all URLs](https://www.reddit.com/r/SEO/comments/1n1t7u1/gsc_sitemap_index_not_showing_all_urls/) contains the same confusion between sitemap state and indexing state.
- Researched correction: [Crawlability](./crawlability.md) establishes that a sitemap supplies URL discovery information. Submission does not guarantee crawling or indexing, and a `Crawled - currently not indexed` state has already progressed beyond sitemap discovery.
- Practical consequence: teams can keep rebuilding or resubmitting sitemaps while the actual issue sits in crawl demand, eligibility, canonicalization, content/resource decisions, or Google's later indexing selection.
- Recommendation: published on the Technical SEO root.

### Private candidates

These were discovered from completed research and community discussion. They are retained for later review and are not approved for public publication by this pass.

| Candidate | Community evidence | Research owner | Scout recommendation |
| --- | --- | --- | --- |
| **Blocking a URL in `robots.txt` keeps it out of Google.** | [r/SEO discussion of noindex vs robots.txt](https://www.reddit.com/r/SEO/comments/tkspdq/) and [internal-search disallow/noindex discussion](https://www.reddit.com/r/SEO/comments/xon51k/) show recurring confusion and contradictory advice. | Crawlability + Indexability | Publish candidate |
| **404s hurt SEO, so redirect every missing URL to the homepage.** | [r/SEO thread asking whether hundreds of 404s should redirect home](https://www.reddit.com/r/SEO/comments/1q0c5ng/large_number_of_404s_in_gsc_redirect_to_homepage/) and [soft-404 discussion](https://www.reddit.com/r/SEO/comments/1uwxk8s/can_someone_help_me_understand_404_and_soft_404/) show the operational confusion. | Redirects and Status Codes | Publish candidate |
| **A canonical tag tells Google which URL it must index.** | [r/SEO: Google-selected canonical differs from user-declared canonical](https://www.reddit.com/r/SEO/comments/1iw3zzs/) includes the direct practitioner correction that `rel=canonical` is a signal. | Canonicalization | Publish candidate |
| **Request Indexing forces Google to index the page.** | [r/SEO: Crawled - currently not indexed](https://www.reddit.com/r/SEO/comments/1fiadd0/) includes repeated resubmission advice; [Google discourages force-indexing discussion](https://www.reddit.com/r/SEO/comments/1r9w27j/google_discourages_force_indexing_your_pages_to/) documents the opposing practitioner/Google guidance. | Indexability | Publish candidate |
| **React/JavaScript pages require SSR because Google cannot index client-rendered content.** | [r/SEO: React site had almost zero Google impressions](https://www.reddit.com/r/SEO/comments/1txdhtz/my_react_site_had_almost_zero_google_impressions/) frames an empty initial shell as proof that Google cannot index the client-rendered site. | JavaScript SEO | Publish candidate |

## 2026-09-08 Structured Data Scout Pass

The required post-editor pass ran `seo-myth-scout-v1` against the completed Structured Data page and its focused research record.

### Published

**Structured data improves organic rankings.**

- Community recurrence: [r/SEO: Repeat SEO myth, Google again says structured data](https://www.reddit.com/r/SEO/comments/1jzuycv/repeat_seo_myth_google_again_says_structured_data/) includes comments describing structured data as a ranking factor or tie-breaker and challenges to causal attribution from observed ranking changes. [r/TechSEO: Does schema markup help SEO rankings or only rich results?](https://www.reddit.com/r/TechSEO/comments/1pi4o6v/does_schema_markup_help_seo_rankings_or_only_rich/) directly debates ranking effects versus understanding and rich-result eligibility. [r/SEO: Does schema markup impact SERP rank?](https://www.reddit.com/r/SEO/comments/1v8fi7n/does_schema_markup_impact_serp_rank_moz_case/) shows the same disagreement continuing in 2026.
- Researched correction: [Structured Data](./structured-data.md) establishes Google's explicit statement that structured data by itself is not a generic ranking factor. Its documented uses include machine-readable understanding and eligibility for supported Search experiences. Search presentation can affect click behavior while remaining a separate layer from generic web ranking.
- Practical consequence: teams can spend disproportionate effort on schema specifically to move rankings and then attribute unrelated ranking movement or feature-driven traffic changes to a generic schema effect.
- Recommendation: published on the Technical SEO root.

### Private candidate

**Valid structured data guarantees a rich result.**

- Community recurrence: [r/TechSEO: Schema is a requirement for most SERP features](https://www.reddit.com/r/TechSEO/comments/1t4zfli/schema_is_a_requirement_for_most_serp_features/) contains the useful distinction between eligibility and Google's presentation decision. [r/TechSEO: schema discussion](https://www.reddit.com/r/TechSEO/comments/faa9a5) and [r/TechSEO: Schema is not showing in SERP](https://www.reddit.com/r/TechSEO/comments/pfoo4v/schemas_is_not_showing_in_serp/) reflect the recurring expectation that valid markup should automatically produce the enhanced appearance.
- Researched correction: valid markup can create eligibility for a supported Search experience. Google retains the presentation decision, and feature support can change or be retired.
- Practical consequence: teams can repeatedly rewrite valid markup while the actual constraint is feature eligibility, availability, Search presentation, or retirement.
- Scout recommendation: publish candidate. Retained privately pending separate publication approval.

## 2026-09-08 Web Performance Scout Pass

The required post-editor pass ran `seo-myth-scout-v1` against the completed Web Performance page and focused research record.

### Published

**Improving Core Web Vitals is a reliable ranking-growth strategy.**

- Community recurrence: [r/SEO: Page Speed Effect On SEO](https://www.reddit.com/r/SEO/comments/146fxkd/) asks whether moving PageSpeed scores from 29/64 to 91/99 will greatly improve rankings and contains sharply conflicting practitioner outcomes. [r/SEO: How important is Core Web Vitals for SEO?](https://www.reddit.com/r/SEO/comments/ys68ci/) shows advice ranging from modest importance to claims that CWV drives most search performance. [r/TechSEO: Are Core Web Vitals still important for SEO in 2026?](https://www.reddit.com/r/TechSEO/comments/1qr9bs6/) provides the useful practitioner distinction that Google confirms ranking participation while practical weight remains small and undisclosed.
- Researched correction: [Web Performance](./web-performance.md) establishes that Google explicitly uses Core Web Vitals in ranking systems and Content Warehouse Volt independently corroborates ranking use. Neither source supplies a practical ranking effect size. Current Google guidance says perfect scores pursued solely for SEO can be poor use of time, while practitioner and independent evidence finds ranking lift small, confounded, or difficult to isolate.
- Practical consequence: teams can spend substantial engineering time chasing incremental CWV improvements while forecasting ranking gains the evidence cannot support.
- Recommendation: published on the Technical SEO root with ranking participation preserved explicitly.

### Private candidate

**You need a high or perfect PageSpeed Insights score for SEO.**

- Community recurrence: [r/SEO: Why so few SEO sites score 100](https://www.reddit.com/r/SEO/comments/1qby5ki/) treats sub-100 PageSpeed scores as evidence of weak technical SEO. [r/TechSEO: Did this page pass Core Web Vitals?](https://www.reddit.com/r/TechSEO/comments/1hnmaro/) shows confusion when field CWV passes while Lighthouse lab metrics look poor. [r/SEO: Real users or simulations?](https://www.reddit.com/r/SEO/comments/126m7pj/) asks whether ranking uses real-user CWV or Lighthouse simulations.
- Researched correction: Lighthouse's performance score is a controlled lab diagnostic. Core Web Vitals status is defined by real-user field measurements at the 75th percentile. Search Console, CrUX, PageSpeed Insights field data, and first-party RUM answer different measurement questions from a Lighthouse score.
- Practical consequence: teams can optimize a fluctuating synthetic score while the real-user LCP, INP, CLS, and business friction remain unresolved.
- Scout recommendation: publish candidate. Retained privately pending separate publication approval.
