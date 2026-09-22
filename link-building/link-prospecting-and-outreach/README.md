# Link Prospecting & Outreach

Link Prospecting & Outreach is the direct-acquisition workflow for finding external publishers with a defensible reason to link, qualifying the opportunity, contacting the right person, and recording the result.

The workflow starts with a resource that already deserves external references. [Information Architecture](../../seo-fundamentals/information-architecture/) owns the resource identity, and [SEO Content](../../seo-content/) owns the substance of the resource. Prospecting finds places where that resource can legitimately help another publisher or audience.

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

The core artifact is a **campaign record** that preserves the target resource, prospect source, qualification evidence, contact, outreach history, placement outcome, link context, and measurement fields.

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

The reason-to-link should make sense without assuming ranking value for the source publisher.

If the target has no clear reference value, return the problem to Link Earning & Linkable Assets or [SEO Content](../../seo-content/) before building the prospect list.

## Discover Prospect Pools From the Relationship

Different tactics mainly change the **prospect source**. They feed the same downstream qualification and outreach workflow.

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

### Competitor backlinks generate leads

Competitor backlink analysis asks:

> Who linked to this competing or substitute resource, why did they link, and does our target legitimately satisfy the same reference need?

Ahrefs' practitioner workflow explicitly distinguishes links that can plausibly be replicated from the broader backlink profile.[^competitor-links]

A competitor link supplies evidence that a relationship existed. It does not establish that the source should link to every alternative resource or that the competitor's referring-domain count is a ranking quota.

Review the linking page, its current content, why the original link exists, and whether your target provides a useful reason for a new or replacement citation.

### Broken-link building changes the prospect source

Broken-link building finds pages that reference a dead or unusable resource, then offers a relevant replacement.[^broken-links]

The downstream work remains ordinary outreach:

1. confirm the external link is genuinely broken
2. understand what the source author intended to reference
3. verify that your target satisfies that reference need
4. contact the responsible publisher
5. let the publisher decide whether the replacement improves the page

Recreating a dead resource purely because it has many backlinks still requires a valid resource decision and useful content. [Information Architecture](../../seo-fundamentals/information-architecture/) and [SEO Content](../../seo-content/) own those upstream decisions.

### Resource-page opportunities are curated-reference opportunities

Resource pages and resource sections exist to direct readers to useful material. Practitioner workflows commonly find these pages, verify that they genuinely link to external resources, qualify the fit, and contact the maintainer.[^resource-pages]

The page's purpose matters more than the footprint used to discover it. A useful resource directory can be a strong relationship opportunity. A low-quality directory built primarily to sell or manufacture links creates a different risk profile.

### Unlinked mentions are new acquisition

An unlinked mention references a brand, person, product, image, research finding, or resource without creating a hyperlink.

The publisher already knows the subject, which can make the request warmer than ordinary cold outreach. Ahrefs distinguishes this from link reclamation because there was no link to reclaim.[^reclamation][^unlinked]

Ask for a link when it would help the reader verify, navigate to, or understand the referenced source. Some mentions are already complete without a link.

## Qualify the Source Page and Relationship

Prospecting quality matters more than the size of the raw list.

Google's internal anchor data includes source-page quality classifications, PageRank-related information, source outdegree, context, spam information, timing, and relationship metadata.[^anchors][^anchor-source] These fields support a multi-dimensional evaluation of the actual source page.

Use a qualification record such as:

| Dimension | Question |
| --- | --- |
| **Source-page purpose** | Is this a real resource with a legitimate reason to reference external material? |
| **Target fit** | Does the target satisfy the exact need created by the source passage? |
| **Audience overlap** | Would the source audience plausibly benefit from the destination? |
| **Contextual relevance** | Does the surrounding topic make the source-to-target relationship intelligible? |
| **Editorial independence** | Can the publisher freely decide whether and how to link? |
| **Source quality** | Does the page show credible editorial, informational, commercial, or functional value? |
| **Link pattern** | Does the site appear to manufacture, sell, automate, or systematically exchange ranking-credit links? |
| **Referral value** | Could the placement produce useful visits or business outcomes? |
| **Durability** | Is the link likely to remain because it naturally belongs on the page? |

This framework is publisher synthesis. It does not reproduce Google's internal link scoring.

## Use Third-Party Metrics to Prioritize Review

Link prospecting tools can attach metrics such as Domain Rating, Domain Authority, estimated organic traffic, referring domains, or vendor-specific spam scores.

Use these fields to sort large prospect sets and find cases worth inspection. [SEO Authority](../../seo-fundamentals/authority/) explains that domain-level authority metrics are proprietary proxies with separate methodologies from Google's internal systems.

Estimated organic traffic can also indicate referral opportunity or whether a page appears discoverable to search users. Current Google evidence establishes no publisher-facing rule that a backlink from a page with more third-party estimated traffic automatically carries more ranking weight.

The actual source page and relationship remain the unit of review.

## Find the Person Who Can Make the Editorial Decision

The right website can still be the wrong outreach target if the message reaches someone who cannot update the page.

Useful contact paths include:

- the author of the source page
- an editor responsible for the relevant section
- a content, resource, partnership, or communications owner
- a site owner on smaller publications
- a submission form when the publisher explicitly requests that channel

Current Ahrefs and BuzzStream practitioner workflows both emphasize finding the person responsible for the page or relationship.[^ahrefs-outreach][^buzzstream-outreach]

Record the contact source and role. Avoid treating a scraped address as proof that the recipient is appropriate.

## Make the Request Relevant to the Source Page

The strongest outreach message explains a real source-page problem or opportunity and makes the requested action easy to evaluate.

A practical message should communicate:

1. **Context.** Identify the specific page, passage, mention, relationship, or broken reference.
2. **Reason.** Explain why the target resource helps that page or its readers.
3. **Request.** State the suggested action clearly.
4. **Evidence.** Provide the exact destination and any factual detail needed to assess it.
5. **Identity.** Make the sender and relationship transparent.

Large outreach datasets support contextual relevance more strongly than superficial personalization.

BuzzStream analyzed more than 12,000 campaigns across 2,000 accounts and over 30,000 coded emails. Its 2024 analysis found that top-performing accounts spent more time finding highly relevant contacts and writing contextually relevant messages. Template-only campaigns averaged a 16% reply rate in that dataset; irrelevant or cursory personalization slightly reduced replies, while relevant contextual personalization was associated with higher reply rates.[^buzzstream-study]

A separate 2019 Backlinko/Pitchbox analysis of 12 million outreach emails found an overall 8.5% response rate and higher response rates associated with personalized subject lines, personalized message bodies, and follow-up sequences.[^backlinko-study]

These are observational outreach datasets from different populations and periods. They support relevance and thoughtful personalization as useful operating practices. They do not establish a universal reply-rate benchmark or causal uplift for every tactic.

Subject-line findings are similarly campaign-specific. The Backlinko/Pitchbox study found higher response rates for longer, more descriptive subject lines in its sample.[^backlinko-study] Use the subject line to identify the real context of the request. Test wording against your own campaign history and skip universal character targets.

### Avoid fake personalization

Adding a recipient's name, article title, or generic compliment can make a template look personalized without improving the actual request.

BuzzStream's coded-email study found that irrelevant or cursory personalization performed slightly worse than template-only outreach, while contextually relevant personalization performed better in its sample.[^buzzstream-study]

Personalize the reason for contact and the proposed relationship. Surface-level tokens remain secondary.

## Follow Up Selectively

Recipients miss messages, postpone decisions, or need a second reminder. Follow-up can improve reply rates, with diminishing practical value as sequences grow.

The 2019 Backlinko/Pitchbox dataset found that one additional follow-up was associated with substantially more replies and that multi-message sequences outperformed one-off emails.[^backlinko-study] Current BuzzStream link-building guidance recommends a restrained follow-up sequence.[^buzzstream-outreach]

Use a follow-up when the opportunity remains genuinely relevant. Stop when the publisher declines, requests no further contact, or the outreach becomes repetitive.

There is no evidence-backed universal number of follow-ups or best sending day for every campaign. Backlinko's own day-of-week differences were small.[^backlinko-study]

## Scale the System Without Scaling Irrelevance

Outreach software can help with prospect data, contact discovery, deduplication, templates, sending, follow-up reminders, and campaign tracking.

Automation changes the production method. The same qualification and relevance requirements still apply to each proposed link relationship.

AI can assist with:

- classifying prospect pages
- extracting contact and page context
- drafting message variants
- summarizing why a prospect may fit
- checking campaign records for missing fields

Verify AI-generated claims, page references, names, and personalization before sending. Automated fabrication of relevance turns scaling into spam.

High-volume email operations also have independent deliverability requirements. Gmail requires authentication and other sender controls, and senders reaching roughly 5,000 messages per day to personal Gmail accounts face additional requirements.[^gmail]

Email deliverability is an outreach-channel constraint. It does not change Google's evaluation of the resulting backlink.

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

[Local SEO](../../local-seo/) owns local citation, NAP, and local-directory workflows. This page covers general external directories only where they are legitimate reference opportunities.

## Verify the Placement

Record outreach success from the live source page after the placement appears.

Verify:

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

Separate campaign operations from downstream SEO outcomes.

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

One acquired backlink is not one equal unit of PageRank or authority. The [Link Building](../) parent explains the multidimensional relationship model.

## Keep Adjacent Work in Its Primary Domain

| Activity | Primary home |
| --- | --- |
| Creating assets that attract citations without one-to-one requests | Link Earning & Linkable Assets |
| Journalist/media campaigns built around newsworthiness | Digital PR |
| Lost-link monitoring, reclamation, backlink audits, toxic-link/disavow diagnosis | Backlink Analysis & Monitoring |
| Resource identity and whether a new page should exist | [Information Architecture](../../seo-fundamentals/information-architecture/) |
| Creating and improving the target resource | [SEO Content](../../seo-content/) |
| Redirects, canonicals, status codes, and broken-target implementation | [Technical SEO](../../technical-seo/) |
| Local citations, NAP, local directories, local-specific partnerships | [Local SEO](../../local-seo/) |
| Ecommerce affiliate, vendor, marketplace, influencer, and product-seeding specialization | [Ecommerce SEO](../../ecommerce-seo/) |
| Campaign budget, staffing, vendor selection, channel mix, risk tolerance | [SEO Strategy](../../seo-strategy/) |

Unlinked mentions belong here when no hyperlink previously existed. A genuinely lost backlink belongs to Backlink Analysis & Monitoring.

## A Practical Prospecting and Outreach Checklist

1. **Choose the target resource.** Confirm that the destination genuinely deserves external references.
2. **State the reason to link.** Define what the source publisher or reader gains from the relationship.
3. **Choose prospect pools.** Use competitor links, broken references, resource pages, mentions, relevant publishers, contributions, or business relationships as lead sources.
4. **Qualify the source page.** Review target fit, audience, context, editorial independence, quality, spam risk, referral value, and durability.
5. **Find the responsible person.** Identify the author, editor, owner, or requested submission channel.
6. **Make the relevant request.** Explain the specific source-page context, value, destination, and requested action.
7. **Follow up selectively.** Send another message when the opportunity remains relevant, then respect non-response or decline.
8. **Verify the live placement.** Record the source, target, anchor, context, attributes, date, and relationship type.
9. **Measure the funnel.** Separate reply, positive-response, placement, and live-link rates.
10. **Measure downstream outcomes.** Track search, referral, conversion, and relationship effects separately.

## Myths

### A backlink from a page with organic traffic is inherently stronger

Estimated organic traffic is useful for prospect triage and referral planning. Current Google evidence does not expose it as a link-weight input.

An Ahrefs observational study across 44,589 SERPs found that counts of backlinks and referring domains from pages with estimated organic traffic did not correlate more strongly with rankings than the corresponding overall counts.[^traffic-study] The study is correlational and uses third-party traffic estimates, so it cannot reveal Google's exact link weighting.

Evaluate the source page, graph relationship, context, editorial independence, and target fit. Use traffic as one prospecting clue.

### `.edu` and `.gov` backlinks receive an inherent authority bonus

Google states that top-level domains such as `.com`, `.org`, and `.gov` do not receive a ranking advantage simply because of the TLD.[^tld]

The same source-page evaluation applies to educational and government pages. A legitimate university research page or government resource can be valuable because of the actual page, source, context, links, and audience. The domain suffix alone provides no documented special multiplier.

### A paid guest post is safe when the site has high DR or traffic

Third-party authority and traffic metrics do not override the relationship that created the link.

Google's spam policy includes buying or selling links for ranking purposes and paid articles whose links pass ranking credit.[^spam-policy] Google's guidance on large-scale guest and contributor campaigns also identifies keyword-rich links and campaigns whose main purpose is link acquisition as link-scheme risk.[^guest-campaigns]

A guest contribution can legitimately inform another publication's audience. Evaluate the editorial purpose, compensation, relationship qualification, and actual source page. High vendor metrics do not make a manipulative placement compliant.

### All reciprocal links are spam

Websites can naturally reference one another when each link serves its own readers. Google's spam policy specifically identifies **excessive** link exchanges and partner pages created for cross-linking as manipulative patterns.[^spam-policy]

Evaluate each direction independently. A reciprocal relationship with a real editorial or business reason differs from a campaign whose primary rule is exchanging links for ranking credit.

## Evidence and Interpretation

Google's court-released and internal technical evidence establishes the link context used for qualification: anchor wording, source context, source-page information, PageRank-related data, and spam systems. Google's public spam policies establish relationship boundaries around paid links, excessive exchanges, automation, directories, and distributed content.

Prospecting tactics and outreach operations are publisher workflows. Current evidence for messaging, personalization, follow-ups, and response rates comes primarily from large practitioner datasets and platform studies. Those studies are observational, cover different user populations, and are best used as testing inputs for each campaign.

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
