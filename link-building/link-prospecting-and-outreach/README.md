# Link Prospecting & Outreach

Link prospecting and outreach involves finding publishers who have a reason to link to your resource, qualifying the opportunity, contacting the right person, and verifying the result.

Google represents external links through anchor text, source context, source-page information, PageRank-related data, spam information, and other relationship properties.[^pxr0356][^anchors][^anchor-source] Outreach therefore works best when the proposed link makes sense on the actual source page and for the actual reader.

## The Prospecting and Outreach Workflow

```mermaid
flowchart LR
    T[Choose target resource] --> R[Define reason to link]
    R --> P[Discover prospect pools]
    P --> Q[Qualify source pages]
    Q --> C[Find responsible contact]
    C --> M[Make relevant request]
    M --> F[Follow up selectively]
    F --> V[Verify placement]
    V --> O[Record outcome]
```

Record the target, prospect source, qualification evidence, contact, outreach history, and placement outcome for each opportunity.

## Start With a Resource That Has a Reason to Be Referenced

Before building a prospect list, state why another publisher would reasonably link to the target.

Common reasons include:

- the target is the original source of cited data or research
- it explains a concept the source page references
- it provides a useful tool, calculator, template, dataset, image, or example
- it is the official destination for a product, organization, standard, or resource
- it replaces a genuinely broken reference
- it provides useful detail that would improve an existing resource list
- the source already mentions the brand, product, research, person, or asset and a link would improve attribution or navigation
- the organizations have a legitimate partnership, membership, event, sponsorship, customer, vendor, or community relationship

Base the request on publisher or reader benefit, independent of ranking credit. If the target lacks reference value, improve it using [SEO Content](../../seo-content/) and [Link Earning & Linkable Assets](../link-earning-and-linkable-assets/).

## Discover Prospect Pools From the Relationship

| Prospect source | What it reveals |
| --- | --- |
| **Competitor backlinks** | Publishers that have linked to a comparable resource or used a similar acquisition pattern |
| **Broken references** | Pages whose existing external citation no longer resolves to a useful resource |
| **Resource pages** | Curated pages or sections designed to reference useful external material |
| **Unlinked mentions** | Publishers already referencing the brand, product, research, image, or person without a hyperlink |
| **Related-topic publishers** | Writers and sites covering the subject or audience served by the target |
| **Guest or expert contributions** | Publications that accept useful outside expertise or contributions |
| **Partners and associations** | Existing relationships where a reference can genuinely help users understand the relationship |
| **Industry directories** | Legitimate directories whose purpose is to help users find relevant organizations or resources |

Ahrefs' current outreach workflow similarly treats broken-link building, unlinked mentions, guest blogging, resource pages, and related tactics as different ways to identify the people most likely to care about the request.[^ahrefs-outreach]

### Competitor backlinks

Competitor backlink analysis asks:

> Who linked to this competing or substitute resource, why did they link, and does our target legitimately satisfy the same reference need?

Ahrefs' practitioner workflow explicitly distinguishes links that can plausibly be replicated from the broader backlink profile.[^competitor-links]

A competitor link shows that a relationship existed. Inspect the current source passage and decide whether your target adds value as a new or replacement citation. Treat competitor referring-domain counts as research data; they establish no ranking quota.

### Broken-link building

Broken-link building finds pages that reference a dead or unusable resource, then offers a relevant replacement.[^broken-links]

Confirm the link fails and identify what the author originally cited. Offer a replacement that satisfies that need. Before recreating a dead resource with many backlinks, use [Information Architecture](../../seo-fundamentals/information-architecture/) to assess whether a new page is warranted.

### Resource pages

Resource pages and resource sections exist to direct readers to useful material. Practitioner workflows commonly find these pages, verify that they genuinely link to external resources, qualify the fit, and contact the maintainer.[^resource-pages]

Check the page's editorial purpose. Directories created to sell or manufacture links carry spam risks.

### Unlinked mentions

An unlinked mention references a brand, person, product, image, research finding, or resource without creating a hyperlink.

The publisher already knows the subject, which can make the request warmer than ordinary cold outreach. Ahrefs distinguishes this from link reclamation because there was no link to reclaim.[^reclamation][^unlinked]

Ask for a link when it would help the reader verify, navigate to, or understand the referenced source. Some mentions are already complete without a link.

## Qualify the Source Page and Relationship

Google's internal anchor data includes source-page quality classifications, PageRank-related information, source outdegree, context, spam information, timing, and relationship metadata.[^anchors][^anchor-source] Evaluate each opportunity on its merits:

| Dimension | Question |
| --- | --- |
| **Target fit and relevance** | Does the target satisfy a need in the source passage and serve its audience? |
| **Editorial independence** | Can the publisher freely decide whether and how to link? |
| **Source quality** | Does the page show credible editorial, informational, commercial, or functional value? |
| **Link pattern** | Does the site appear to manufacture, sell, automate, or systematically exchange ranking-credit links? |
| **Referral value** | Could the placement produce useful visits or business outcomes? |
| **Durability** | Is the link likely to remain because it naturally belongs on the page? |

Google's internal link scores remain undisclosed.

## Use Third-Party Metrics to Prioritize Review

Link prospecting tools can attach metrics such as Domain Rating, Domain Authority, estimated organic traffic, referring domains, or vendor-specific spam scores.

Use these fields to prioritize source-page review. Domain-level [authority metrics](../../seo-fundamentals/authority/) are proprietary proxies. Estimated organic traffic can indicate referral potential and search discoverability; Google's disclosed evidence establishes no link-weight multiplier based on these estimates.

## Find the Person Who Can Make the Editorial Decision

Useful contact paths include:

- the author of the source page
- an editor responsible for the relevant section
- a content, resource, partnership, or communications owner
- a site owner on smaller publications
- a submission form when the publisher explicitly requests that channel

Current Ahrefs and BuzzStream practitioner workflows both emphasize finding the person responsible for the page or relationship.[^ahrefs-outreach][^buzzstream-outreach]

Record the contact source and role. Avoid treating a scraped address as proof that the recipient is appropriate.

## Make the Request Relevant to the Source Page

Explain the opportunity and make the request easy to evaluate:

1. **Context.** Identify the specific page, passage, mention, relationship, or broken reference.
2. **Reason.** Explain why the target resource helps that page or its readers.
3. **Request.** State the suggested action clearly.
4. **Evidence.** Provide the exact destination and any factual detail needed to assess it.
5. **Identity.** Make the sender and relationship transparent.

BuzzStream analyzed more than 12,000 campaigns across 2,000 accounts and over 30,000 coded emails. Its 2024 analysis found that top-performing accounts spent more time finding highly relevant contacts and writing contextually relevant messages. Template-only campaigns averaged a 16% reply rate in that dataset; irrelevant or cursory personalization slightly reduced replies, while relevant contextual personalization was associated with higher reply rates.[^buzzstream-study]

A separate 2019 Backlinko/Pitchbox analysis of 12 million outreach emails found an overall 8.5% response rate and higher response rates associated with personalized subject lines, personalized message bodies, and follow-up sequences.[^backlinko-study]

These observational datasets cover different populations and periods. They support thoughtful personalization as a practice to test; causal effects and universal reply-rate benchmarks remain unestablished.

The Backlinko/Pitchbox study found higher response rates for longer, more descriptive subject lines in its sample.[^backlinko-study] Identify the request in the subject line and test wording against your campaign history.

### Avoid fake personalization

Personalize the reason for contact and the proposed link. Adding the recipient's name, article title, or a generic compliment alone contributes little context.

## Follow Up Selectively

The 2019 Backlinko/Pitchbox dataset found that one additional follow-up was associated with substantially more replies and that multi-message sequences outperformed one-off emails.[^backlinko-study] Current BuzzStream link-building guidance recommends a restrained follow-up sequence.[^buzzstream-outreach]

Use a follow-up when the opportunity remains relevant. Stop after a restrained unanswered sequence, a decline, or a request for no further contact.

The evidence supplies no universal number of follow-ups or best sending day. Backlinko's day-of-week differences were small.[^backlinko-study]

## Scale the System Without Scaling Irrelevance

Outreach software can help with prospect data, contact discovery, deduplication, templates, sending, follow-up reminders, and campaign tracking.

AI can assist with:

- classifying prospect pages
- extracting contact and page context
- drafting message variants
- summarizing why a prospect may fit
- checking campaign records for missing fields

Verify AI-generated claims, page references, names, and personalization before sending. Automated fabrication of relevance turns scaling into spam.

High-volume email operations also have independent deliverability requirements. Gmail requires authentication and other sender controls, and senders reaching roughly 5,000 messages per day to personal Gmail accounts face additional requirements.[^gmail]

Email deliverability affects outreach; Google's evaluation of the backlink is a separate question.

## Keep Paid, Sponsored, and Reciprocal Relationships Explicit

Google's link-spam policy identifies buying or selling links for ranking purposes, exchanging goods or services for links, excessive link exchanges, automated link creation, low-quality directory links, and optimized links in distributed content as manipulative patterns.[^spam-policy]

### Guest and expert contributions

Google's 2017 guidance says contributor, guest, partner, and syndicated articles can legitimately inform or educate another site's audience. It identifies large-scale article campaigns whose primary intent is link building, especially those with keyword-rich links or mass placement, as link-scheme risk.[^guest-campaigns]

A guest contribution should exist because the contribution itself serves the publication's audience. The publisher should control editorial acceptance and the resulting link relationship.

### Partnerships and sponsorships

Legitimate business relationships can create useful references. Compensation changes the relationship and should be represented accurately.

Google's spam policy specifically covers money, goods, services, product exchange, advertorials, native advertising, and other compensation when links pass ranking credit.[^spam-policy]

Treat sponsorship and partnership value as business value first. Qualify paid links appropriately.

### Reciprocal links

Two organizations can naturally link to one another when both relationships help users. Google's policy targets **excessive** exchanges and partner pages created primarily for cross-linking.[^spam-policy]

Evaluate why each link exists. Avoid making reciprocal exchange the qualification rule for the campaign.

### Directories

Useful industry directories can help users find relevant organizations and resources. Google's spam policy identifies low-quality directory or bookmark links created for ranking manipulation as link spam.[^spam-policy]

For local directories, see [Local SEO](../../local-seo/) for citation and NAP guidance.

## Verify the Placement

Verify the live placement and record:

- source URL
- target URL
- anchor text
- surrounding context
- relationship attribute such as `nofollow`, `sponsored`, or `ugc`
- whether the link is visible and functional
- placement date
- acquisition tactic and campaign
- whether the placement is editorial, sponsored, UGC, partnership, directory, or another relationship type

The publisher may choose different anchor wording or placement from the request. Record the actual relationship.

## Measure the Outreach Funnel

### Outreach funnel

Track:

- prospects discovered
- prospects qualified
- valid contacts found
- pitches sent
- delivered messages where reliable
- replies
- positive replies
- placements
- live links
- unique referring pages and domains
- retained and lost placements over time

**Reply rate** measures communication response. **Placement rate** measures acquired links. They answer different questions.

Published outreach datasets show materially different reply rates across samples and years. Backlinko reported 8.5% across 12 million outreach emails in 2019, BuzzStream reported a 12% median across its 12,000-campaign study, and a separate 2025 BuzzStream analysis reported a 3.59% reply rate for its link-building sample.[^backlinko-study][^buzzstream-study][^reply-time]

Use external benchmarks as context. Compare each campaign with its own tactic, prospect quality, industry, sender, and historical baseline.

### Search and business outcomes

For target resources, separately monitor:

- impressions and clicks
- ranking distributions
- organic traffic
- referral visits
- conversions
- leads or revenue
- relationship or partnership outcomes

For interpreting acquired links, see [Link Building](../). Use [Backlink Analysis & Monitoring](../backlink-analysis-and-monitoring/) for lost-link monitoring, reclamation, profile audits, and disavow decisions. Use [Technical SEO](../../technical-seo/) to repair broken destinations. Journalist campaigns built around newsworthiness call for [Digital PR](../digital-pr/).

For affiliate, vendor, marketplace, influencer, and product-seeding campaigns, apply the same prospecting principles to relevant commercial relationships. Use your [SEO Strategy](../../seo-strategy/) to identify which subjects and resources the outreach campaign should help strengthen.

## Myths

### A backlink from a page with organic traffic is inherently stronger

An Ahrefs observational study across 44,589 SERPs found that counts of backlinks and referring domains from pages with estimated organic traffic did not correlate more strongly with rankings than the corresponding overall counts.[^traffic-study] The study is correlational and uses third-party traffic estimates, so it cannot reveal Google's exact link weighting.

Use traffic estimates as a prospecting clue.

### `.edu` and `.gov` backlinks receive an inherent authority bonus

Google states that top-level domains such as `.com`, `.org`, and `.gov` do not receive a ranking advantage simply because of the TLD.[^tld]

A university research page or government resource can be valuable because of its content, source, context, links, and audience. The suffix alone provides no documented special multiplier.

### A paid guest post is safe when the site has high DR or traffic

Google's spam policy includes buying or selling links for ranking purposes and paid articles whose links pass ranking credit.[^spam-policy] Google's guidance on large-scale guest and contributor campaigns also identifies keyword-rich links and campaigns whose main purpose is link acquisition as link-scheme risk.[^guest-campaigns]

The same spam policies apply regardless of a site's authority or traffic metrics.

### All reciprocal links are spam

Websites can naturally reference one another when each link serves its own readers. Google's spam policy specifically identifies **excessive** link exchanges and partner pages created for cross-linking as manipulative patterns.[^spam-policy]

Evaluate each direction independently for a real editorial or business reason.

## Evidence and Interpretation

Google's internal evidence and public spam policies inform source-page qualification and relationship evaluation. Messaging and follow-up guidance comes primarily from observational practitioner datasets; use these findings to guide your own campaign tests.

[^pxr0356]: [DOJ PXR0356: interview with Google engineer Hyung-Jin Kim](https://www.justice.gov/atr/media/1398871/dl), February 18, 2025.
[^anchors]: [Google Content Warehouse: AnchorsAnchor](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchor.html).
[^anchor-source]: [Google Content Warehouse: AnchorsAnchorSource](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.AnchorsAnchorSource.html).
[^ahrefs-outreach]: [Ahrefs: Link Building Outreach for Noobs](https://ahrefs.com/blog/link-outreach/), updated February 17, 2025.
[^competitor-links]: [Ahrefs: How to Find Your Competitors' Backlinks](https://ahrefs.com/blog/find-competitors-backlinks/).
[^broken-links]: [Ahrefs: Best by Links, broken-link building workflow](https://ahrefs.com/academy/how-to-use-ahrefs/site-explorer/best-by-links).
[^resource-pages]: [Ahrefs: Resource Page Link Building](https://ahrefs.com/blog/resource-page-link-building/), March 2, 2023.
[^reclamation]: [Ahrefs: Link Reclamation](https://ahrefs.com/blog/link-reclamation/), July 31, 2024.
[^unlinked]: [Ahrefs: A Simple Guide to Turning Unlinked Brand Mentions into Links](https://ahrefs.com/blog/unlinked-mentions/).
[^buzzstream-outreach]: [BuzzStream: Link Building Outreach Anyone Can Do in 5 Simple Steps](https://www.buzzstream.com/blog/link-building-outreach/), updated March 4, 2025.
[^buzzstream-study]: [BuzzStream: Outreach tactics from 12,000 campaigns](https://www.buzzstream.com/blog/buzzstream-data-the-outperforming-outreach-tactics-we-learned-from-analyzing-12000-campaigns/), updated August 28, 2024.
[^backlinko-study]: [Backlinko: We Analyzed 12 Million Outreach Emails](https://backlinko.com/email-outreach-study), April 16, 2019.
[^reply-time]: [BuzzStream: How Long Does it Take to Get Email Outreach Replies?](https://www.buzzstream.com/blog/how-long-to-get-email-replies/), May 6, 2025.
[^gmail]: [Gmail Help: Email sender guidelines](https://support.google.com/mail/answer/81126?hl=en).
[^spam-policy]: [Google Search spam policies: link spam](https://developers.google.com/search/docs/essentials/spam-policies#link-spam).
[^guest-campaigns]: [Google: A reminder about links in large-scale article campaigns](https://developers.google.com/search/blog/2017/05/a-reminder-about-links-in-large-scale), May 25, 2017.
[^traffic-study]: [Ahrefs: Do Links From Pages With Traffic Help You Rank Higher?](https://ahrefs.com/blog/links-with-traffic-study/), February 19, 2019.
[^tld]: [Google Search Central: Site position in Google Search results FAQ](https://developers.google.com/search/help/site-position-in-search-faq), updated May 6, 2026.
