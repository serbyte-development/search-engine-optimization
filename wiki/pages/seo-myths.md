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

## On-Page SEO

| Myth | Status | Owner | Current rationale |
| --- | --- | --- | --- |
| **Keyword density should be kept around 1% to 2%.** | Published | On-Page SEO / Page Content & Structure | The completed root research found no documented Google density target and preserves keyword stuffing as the relevant spam boundary. The post-editor scout found current Reddit discussions still optimizing toward fixed percentages. Published on the On-Page SEO root. |
| **E-E-A-T is a ranking factor.** | Published | On-Page SEO / Page Content & Structure | Google's SEO Starter Guide directly rejects E-E-A-T as a ranking factor, while its helpful-content guidance treats E-E-A-T as an evaluation framework aligned with multiple underlying signals. A focused follow-up scout found recurring 2026 community debate about direct E-E-A-T ranking gains. Published on the On-Page SEO root. |
| **Google is content agnostic.** | Published | On-Page SEO / Page Content & Structure | Focused adjudication found production content-quality systems plus internal content-derived quality features, including LLM-based article-effort estimation, UGC effort scoring, and specialized review-quality classifiers. The correction preserves that Google has no disclosed universal prose-quality grade. Published on the On-Page SEO root. |
| **The exact target keyword must appear in the title, H1, URL, first paragraph, H2s, and throughout the body.** | Published | On-Page SEO / Page Content & Structure | The completed child research supports accurate searcher language and prominent terminology while finding no universal exact-match field formula or first-100-words threshold. The post-editor scout found the full placement checklist recurring directly in practitioner discussions. Published on the On-Page SEO root. |
| **A high Surfer, Clearscope, TF-IDF, or NLP content score means the page should rank better.** | Candidate | On-Page SEO / Page Content & Structure | Practitioners still optimize toward score thresholds and compare tool scores with ranking competitors. The completed child research treats these scores as tool-specific diagnostics and finds no public Google-equivalent content-score target. |
| **Longer content ranks better, so match or exceed the top-ranking competitor's word count.** | Candidate | On-Page SEO / Page Content & Structure | Community advice still recommends fixed long-form targets and competitor word-count matching. Google publishes no preferred word count, and available observational relationships are confounded. |
| **Repeated template or boilerplate copy causes a duplicate-content penalty and must always be rewritten uniquely.** | Candidate | On-Page SEO / Page Content & Structure | Community discussions continue to attribute ranking problems to repeated sitewide blocks. Research establishes boilerplate recognition without a universal boilerplate penalty; meaningful page-specific substance and resource identity remain the useful checks. |
| **Google should use the exact title tag I wrote.** | Published | On-Page SEO / Titles & Snippets | Current community discussion repeatedly treats Google's generated title link as publisher-controlled output. The completed child research establishes multi-source title-link generation and publisher control over coherent inputs. Published on the On-Page SEO root. |
| **SEO titles must stay under 60 characters.** | Verified | On-Page SEO / Titles & Snippets | T3 confirmed strong current recurrence. Google documents width-based truncation and supplies no universal 60-character ranking threshold. Retained privately because the completed child page already addresses the narrower length misconception directly. |
| **Meta descriptions improve organic rankings.** | Published | On-Page SEO / Titles & Snippets | Current community discussion still attributes ranking movement to meta-description edits. The completed child research assigns meta descriptions to query-dependent snippet presentation and leaves direct ranking use unestablished. Published on the On-Page SEO root. |
| **Google rewrites meta descriptions, so writing them is pointless.** | Verified | On-Page SEO / Titles & Snippets | Current practitioner discussion directly repeats the belief. Meta descriptions remain optional publisher-authored snippet candidates for important pages. Retained privately because the correction substantially overlaps the published meta-description ranking myth. |
| **Use exact-match anchor text systematically for internal links.** | Published | On-Page SEO / Internal Linking | Current community discussions still promote exact-match anchor formulas. The completed child research supports descriptive destination wording and surrounding context, allows stable repeated anchors, and finds no documented exact-match percentage, quota, or forced variation rule. Published on the On-Page SEO root. |
| **Nofollow or remove internal links to concentrate PageRank and improve rankings.** | Published | On-Page SEO / Internal Linking | Current community discussions still promote PageRank sculpting through internal `nofollow` or link removal. Google documents ordinary internal links as useful for discovery and context, documents `nofollow` as a relationship qualification, and exposes no publisher formula for exact PageRank transfer. Published on the On-Page SEO root. |
| **Use a fixed number of internal links per page.** | Verified | On-Page SEO / Internal Linking | The scout confirmed recurring fixed-count advice. Google states there is no magical ideal number of links on a page. Retained privately because the completed child page addresses the rule directly. |
| **Contextual or body links always carry a fixed multiplier over navigation or footer links.** | Verified | On-Page SEO / Internal Linking | The scout confirmed recurring placement formulas. Google exposes no universal placement multiplier, and controlled internal-link tests vary by template and context. Retained privately because the completed child page already covers the boundary. |
| **Every important page must be within three clicks of the homepage.** | Verified | On-Page SEO / Internal Linking | The scout confirmed recurring three-click guidance. Google can use link distance as one relative-importance clue and publishes no universal three-click requirement. Retained privately because the child page addresses it directly. |
| **Put the target keyword or location into every image alt text.** | Published | On-Page SEO / Image SEO | The completed Image SEO research treats alt text as one contextual semantic and accessibility input alongside visual processing and document context. The Image SEO scout confirmed the broader alt cluster, and the root publishes one concise correction. |
| **Google cannot understand an image without alt text.** | Verified | On-Page SEO / Image SEO | Community claims reduce image understanding to alt text. Completed research shows visual regions, OCR, visual features, query associations, page context, and alt text. Folded into the published alt-text myth. |
| **Every image must have non-empty alt text.** | Verified | On-Page SEO / Image SEO | W3C's role model permits `alt=""` for decorative or fully redundant images and requires role-specific treatment for informative, functional, and complex images. Folded into the published alt-text myth. |
| **Keyword-optimized image filenames are an important ranking lever.** | Verified | On-Page SEO / Image SEO | Community advice overstates filenames. Google calls filenames very light clues, and engineer guidance describes them as helpful a little. Retained privately because the completed child page already gives the appropriate priority. |
| **Geotagging or EXIF metadata improves image/local rankings.** | Pending research | Local SEO | Image SEO research supports embedded metadata for rights, licensing, attribution, and provenance. Local ranking adjudication belongs to Local SEO. |
| **Reused or stock images trigger a duplicate-image SEO penalty.** | Rejected | On-Page SEO / Image SEO | Recurrence was too weak for standalone publication. The completed child page already explains image clustering without a simple duplicate-content penalty analogy. |
| **A fixed image dimension or aspect ratio improves general rankings.** | Rejected | On-Page SEO / Image SEO | Community recurrence was weak, and the completed research supports feature-specific presentation requirements instead of a general ranking formula. |

## 2026-09-08 On-Page SEO Scout Pass

The required post-editor pass ran `seo-myth-scout-v1` against the completed On-Page SEO root and its focused research record.

### Published

**Keyword density should be kept around 1% to 2%.**

- Community recurrence: [r/SEO: How do you handle keyword density for modern SEO?](https://www.reddit.com/r/SEO/comments/1vhydyi/how_do_you_handle_keyword_density_for_modern_seo/) debates percentage targets for current SEO, while knowledgeable replies reject fixed density formulas. [r/SEO: keyword density discussion](https://www.reddit.com/r/SEO/comments/1fjkvbu/) directly asks for an appropriate keyword-density percentage.
- Researched correction: [On-Page SEO](./on-page-seo.md) establishes no documented Google target percentage. Search Essentials recommends relevant searcher language in prominent and descriptive locations, and Google's spam policies define unnatural manipulative repetition as keyword stuffing.
- Practical consequence: writers can distort useful copy to satisfy arbitrary percentages or plugin scoring systems.
- Recommendation: published on the On-Page SEO root.

### Private candidates

| Candidate | Community evidence | Research owner | Scout recommendation |
| --- | --- | --- | --- |
| **The exact target keyword must appear in the title, H1, URL, first paragraph, H2s, and throughout the body.** | [Exact-match primary keyword discussion](https://www.reddit.com/r/SEO/comments/1t9cxjv/how_much_do_exact_match_primary_keywords_still/), [keyword-based content creation discussion](https://www.reddit.com/r/SEO/comments/1w2eu6c/what_exactly_is_content_creation_based_on_keywords/), and [SEO headline question](https://www.reddit.com/r/SEO/comments/1f6vhkk/seo_headline_question/) show recurring placement formulas. | Page Content & Structure | Publish candidate |
| **SEO titles must stay under 60 characters.** | [Meta tag character limits discussion](https://www.reddit.com/r/SEO/comments/1rqrkgs/are_meta_tag_character_limits_a_myth_in_seo/) and [title length discussion](https://www.reddit.com/r/SEO/comments/1sgt1sm/what_do_you_think_is_it_really_better_for_seo/) show continued treatment of the number as an optimization threshold. | Titles & Snippets | Publish candidate |
| **Meta descriptions improve organic rankings.** | [Ranking decline after meta-description edits](https://www.reddit.com/r/SEO/comments/1nvtl5k/did_i_kill_my_websites_chances/) and [meta-description discussion](https://www.reddit.com/r/SEO/comments/1eiln59/) reflect recurring ranking attribution. | Titles & Snippets | Publish candidate |
| **Use exact-match anchor text systematically for internal links.** | [Internal anchor-text discussion](https://www.reddit.com/r/SEO/comments/1h69ot6/) and [exact-match internal anchors](https://www.reddit.com/r/SEO/comments/1ds1je8/) show ratio and formula seeking. | Internal Linking | Publish candidate |
| **Put the target keyword or location into every image alt text.** | [Repeated keyword in image alt discussion](https://www.reddit.com/r/SEO/comments/1aqmvql/) and [location/keyword alt-text discussion](https://www.reddit.com/r/SEO/comments/1it61s8/) show recurring keyword-first alt-text advice. | Image SEO | Publish candidate |

The one-H1 and LSI-keyword beliefs were also found in community discussion. Their incremental practical consequence was weaker than the retained candidates, so they were rejected from this pass.

### 2026-09-08 On-Page SEO Follow-up Myth Pass

The user proposed E-E-A-T and content-score misconceptions after the initial On-Page root myth pass. Persistent scout `seo-myth-scout-v1` ran a focused community check against the completed On-Page research and the existing Google Quality/Q* evidence.

**E-E-A-T is a ranking factor.**

- Community recurrence: 2026 Reddit discussions continue to ask whether E-E-A-T directly moves rankings and whether author bios, credentials, expert review, and first-hand-experience additions produce an algorithmic boost. Knowledgeable replies repeatedly distinguish the rater framework from direct ranking signals.
- Researched correction: Google's SEO Starter Guide directly says E-E-A-T is not a ranking factor. Its helpful-content guidance says automated systems use a mix of factors that can identify aspects of E-E-A-T, while Search Quality Rater data is not used directly in ranking algorithms.
- Practical consequence: teams can prioritize cosmetic trust-signaling checklists and forecast ranking gains from changes whose direct algorithmic effect is unestablished.
- Recommendation: published on the On-Page SEO root.

**Google is content agnostic.**

- Community recurrence: [r/SEO: GSC poor performance in April](https://www.reddit.com/r/SEO/comments/1szp4ou/gsc_poor_performance_in_april/), [r/SEO: Anyone can explain this organic search success?](https://www.reddit.com/r/SEO/comments/1q7vszh/anyone_can_explain_this_organic_search_success/), [r/SEO: LLM Content is woefully inaccurate](https://www.reddit.com/r/SEO/comments/1f10cr3/), and [r/bigseo: Thoughts on Keyword Density as a ranking metric?](https://www.reddit.com/r/bigseo/comments/1as8pl5/) explicitly or substantively argue that Google is content agnostic and relies on authority, links, or user behavior to determine quality.
- Researched correction: PXR0356 says Google signal development uses webpage content and structure alongside clicks and human-rater labels. PXR0356/PXR0357 establish Quality/Q* as production document-quality ranking machinery. Current Google documentation confirms systems for original, helpful, reliable, and high-quality review content. Content Warehouse additionally documents an LLM-based `contentEffort` estimate for article pages, UGC effort scoring, and specialized review-quality classifiers.
- Evidence boundary: Quality/Q* is composite and includes non-content evidence such as PageRank and site authority. The evidence does not establish one universal prose-quality model applied to every page, nor any equivalence between third-party content scores and Google's internal systems.
- Practical consequence: treating Google as content agnostic can lead teams to dismiss originality, effort, review quality, and other content-derived signals while over-attributing outcomes to links or behavior alone.
- Recommendation: published on the On-Page SEO root after focused court, internal, public-Google, and community adjudication.

### 2026-09-12 Page Content & Structure Scout Pass

The required post-editor pass ran `seo-myth-scout-v2` against the completed Page Content & Structure page and its focused research record.

**The exact target keyword must appear in the title, H1, URL, first paragraph, H2s, and throughout the body.**

- Community recurrence: current Reddit discussions directly repeat mandatory placement checklists covering the title, H1, first paragraph, H2s, URL, and repeated body usage.
- Researched correction: [Page Content & Structure](./page-content-and-structure.md) supports accurate searcher language in prominent and descriptive locations while Google's language systems can match synonyms and related wording. No universal exact-match field checklist or first-100-words threshold is established.
- Practical consequence: writers can force awkward headings, repetitive prose, and unnecessary exact-match wording across otherwise useful pages.
- Recommendation: published on the On-Page SEO root.

### Private candidates from this pass

| Candidate | Research owner | Scout recommendation |
| --- | --- | --- |
| **A high Surfer, Clearscope, TF-IDF, or NLP content score means the page should rank better.** | Page Content & Structure | Publish candidate; retained privately pending separate publication judgment. |
| **Longer content ranks better, so match or exceed the top-ranking competitor's word count.** | Page Content & Structure | Publish candidate; retained privately pending separate publication judgment. |
| **Repeated template or boilerplate copy causes a duplicate-content penalty and must always be rewritten uniquely.** | Page Content & Structure | Publish candidate with narrow wording; retained privately pending separate publication judgment. |

The one-H1 belief remains recurrent but has comparatively low practical consequence, so it stays rejected as a standalone myth. The first-100-words rule is covered by the published exact-match placement myth. LSI, entity-quota, and semantic-keyword formulas substantially overlap the retained content-score candidate.

### 2026-09-14 Titles & Snippets Scout Pass

The post-editor community pass tested the completed Titles & Snippets research against current practitioner discussion. Root adjudication published two myths and retained two verified findings privately.

- **Google should use the exact title tag I wrote. Published.** Community recurrence: [r/SEO: Google using just site name for author content pages](https://www.reddit.com/r/SEO/comments/1w6nqs9/google_using_just_site_name_for_author_content/) and [r/SEO: Google rewrites homepage title as Brand: Keyword](https://www.reddit.com/r/SEO/comments/1t2umd9/google_rewrites_homepage_title_as_brand_keyword/) treat generated title links as output publishers should force back to the authored string. Researched correction: [Titles & Snippets](./titles-and-snippets.md) establishes multi-source title-link generation and Google-owned final selection. Practical consequence: teams can churn titles, headings, anchors, and branding to chase one displayed string. Root decision: published on the On-Page SEO root.
- **Meta descriptions improve organic rankings. Published.** Community recurrence: [r/SEO: Did I kill my websites chances?](https://www.reddit.com/r/SEO/comments/1nvtl5k/did_i_kill_my_websites_chances/) and [r/SEO: Is this a big deal or not really?](https://www.reddit.com/r/SEO/comments/1eiln59/) attribute ranking movement to description edits or description-driven CTR. Researched correction: meta descriptions are optional snippet inputs, while direct ranking use remains unestablished in the completed research. Practical consequence: teams can misdiagnose ranking volatility and overinvest in hidden copy as a ranking lever. Root decision: published on the On-Page SEO root.
- **SEO titles must stay under 60 characters. Verified, private.** Community recurrence: [r/SEO: Asking for best practice for SEO title and On-page title](https://www.reddit.com/r/SEO/comments/1so2ont/asking_for_best_practice_for_seo_title_and_onpage/) and [r/SEO: Are Meta Tag Character Limits a Myth in SEO?](https://www.reddit.com/r/SEO/comments/1rqrkgs/are_meta_tag_character_limits_a_myth_in_seo/) show the fixed count remains active. Researched correction: Google documents width-based truncation and no universal character-count ranking threshold. Practical consequence: teams can remove useful distinguishing terms to satisfy tool warnings. Root decision: retained privately because the child page already addresses the narrower rule directly.
- **Google rewrites meta descriptions, so writing them is pointless. Verified, private.** Community recurrence: [r/TechSEO: Meta descriptions pointless and useless?](https://www.reddit.com/r/TechSEO/comments/1uf7qmz/meta_descriptions_pointless_and_useless/) and [r/SEO: Google replacing Meta-Descriptions with its own AI summary](https://www.reddit.com/r/SEO/comments/1nyd3lx/google_replacing_metadescriptions_with_its_own_ai/) directly repeat the belief. Researched correction: descriptions remain optional publisher-authored snippet candidates when they provide a useful summary. Practical consequence: teams can discard a useful presentation input on high-value pages. Root decision: retained privately because it overlaps the published meta-description ranking correction.

### 2026-09-14 Internal Linking Scout Pass

The post-editor scout pass was adjudicated against the completed Internal Linking research. Root published two myths and retained three narrower recurrent formulas privately.

- **Nofollow or remove internal links to concentrate PageRank and improve rankings. Published.** Community recurrence: [r/SEO: Is it OK to have many nofollow internal links?](https://www.reddit.com/r/SEO/comments/1sk4ch4/is_it_ok_to_have_many_nofollow_internal_links_on/) and [r/SEO: Diluting link juice with footers](https://www.reddit.com/r/SEO/comments/1tbwz6e/diluting_link_juice_wfooters/) frame internal linking as PageRank that should be conserved or sculpted. Researched correction: [Internal Linking](./internal-linking.md) establishes discovery, relationship context, and relative-importance roles for ordinary internal links; `nofollow` is a relationship qualification; exact PageRank transfer remains undisclosed. Practical consequence: sculpting can weaken useful crawl, context, and navigation paths. Root decision: published on the On-Page SEO root.
- **Use exact-match anchor text systematically for internal links. Published.** Community recurrence: [r/SEO: internal anchor-text discussion](https://www.reddit.com/r/SEO/comments/1h69ot6) and [r/seogrowth: underrated SEO technique discussion](https://www.reddit.com/r/seogrowth/comments/1w37sv0/whats_one_underrated_seo_technique_that_actually/) continue to promote exact-match internal anchors as a systematic tactic. Researched correction: descriptive destination wording and surrounding context are supported, repeated stable anchors can be normal, and no exact-match percentage, quota, or forced variation rule is documented. Practical consequence: formula-driven anchors can distort useful labels and prose. Root decision: published on the On-Page SEO root.
- **Verified, private:** fixed internal-link count, fixed contextual/body-versus-navigation/footer placement multiplier, and universal three-click rule. Each remains recurrent, and the completed child page already gives the correction with low incremental value from separate root publication.
- **Rejected standalone:** first-link-priority and orphan-pages-as-invisible beliefs. Recurrence was weaker or fragmented, and their useful corrections overlap the completed child page.

### 2026-09-14 Image SEO Scout Pass

The post-editor Image SEO pass was adjudicated against the completed mechanism-first research. Root publication uses one broader alt-text correction and keeps narrower findings private.

- **Put the target keyword or location into every image alt text. Published.** Community recurrence includes repeated keyword and location-first alt advice. Researched correction: [Image SEO](./image-seo.md) establishes alt text as one contextual semantic and accessibility input alongside visual processing and surrounding document context. Decorative or fully redundant images can use `alt=""`, and Google warns against keyword stuffing. Practical consequence: repeated target terms can create inaccurate alternatives, weaker accessibility, and formula-driven copy. Root decision: published on the On-Page SEO root.
- **Google cannot understand an image without alt text. Verified, private.** [r/SEO, July 6 2026](https://www.reddit.com/r/SEO/comments/1uop0zr/is_writing_an_alt_text_for_images_even_needed/) and [r/DoSEO, September 9 2026](https://www.reddit.com/r/DoSEO/comments/1wbcef6/do_you_use_alt_text_for_image_seo_or_do_you_skip/) reduce image understanding to alt text or filenames. Completed research shows visual regions, OCR, visual features, query associations, image-specific representations, page context, and alt text. Practical consequence: teams can treat one HTML attribute as the entire image-understanding system. Decision: fold into the public alt-text myth.
- **Every image must have non-empty alt text. Verified, private.** [r/SEO, February 19 2025](https://www.reddit.com/r/SEO/comments/1it61s8/alt_image_text/) and current audit/checklist discussions frame missing non-empty alt as a universal defect. W3C permits `alt=""` for decorative or fully redundant images and uses role-specific treatment for informative, functional, and complex images. Practical consequence: forced descriptions can create redundant or noisy accessibility output. Decision: fold into the public alt-text myth.
- **Keyword-optimized image filenames are an important ranking lever. Verified, private.** [r/SEO, July 6 2026](https://www.reddit.com/r/SEO/comments/1uop0zr/is_writing_an_alt_text_for_images_even_needed/) calls keyword-optimized filenames crucial, and [r/SEO, September 8 2025](https://www.reddit.com/r/SEO/comments/1nbplfn/did_i_just_waste_years_not_naming_photo_files_or/) contains the same targeting claim. Google describes filenames as very light clues, and engineer guidance characterizes their benefit as small. Practical consequence: teams can prioritize renaming work over image selection, document context, and accessibility. Decision: verified and retained privately.
- **Geotagging or EXIF metadata improves image/local rankings. Deferred to Local SEO.** Recurrence appears in [r/SEO, March 25 2025](https://www.reddit.com/r/SEO/comments/1jjlbi8/how_geotagging_photos_affects_google_business/), [r/SEO, October 1 2025](https://www.reddit.com/r/SEO/comments/1nvk2op/does_image_exif_data_affect_local_rankings/), and [r/localseo, March 30 2026](https://www.reddit.com/r/localseo/comments/1s7w36h/how_important_are_geotagging_images_to_improve/). Image SEO research supports embedded metadata for rights, licensing, attribution, and provenance. Local ranking adjudication belongs to Local SEO.
- **Rejected standalone:** reused or stock images causing a duplicate-image SEO penalty, and fixed image dimension or aspect-ratio rules for general rankings. Recurrence was too weak for separate publication.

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
