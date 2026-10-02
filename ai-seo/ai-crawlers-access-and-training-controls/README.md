# AI Crawlers, Access & Training Controls

AI access governance identifies which product may fetch or use content and for what purpose. Search discovery, model training, and user-triggered actions require separate decisions.

**Set policy by product purpose.** Search discovery, model training, and user-triggered fetches have different controls and different evidence.

## Maintain a Product-Purpose Registry

Record the platform, product, purpose, desired policy, effective control, owner, and last verification. Include the relevant property, hostname, path, or other scope.

Current examples, checked October 2, 2026:

| Control or agent | Documented purpose |
| --- | --- |
| Google Search generative AI control | Participation in covered Search AI features |
| Googlebot | Google Search crawling |
| Google-Extended | Specified Gemini training and grounding uses |
| OAI-SearchBot | ChatGPT Search discovery |
| GPTBot | Crawling for potential OpenAI foundation-model training |
| ChatGPT-User | Certain user-triggered fetches and actions |

The table is a purpose map, not an exhaustive bot inventory. Consult current vendor contracts before implementing a policy.[^google-control][^google-extended][^openai]

## Separate OpenAI Search, Training, and User Requests

**OpenAI exposes three distinct access purposes.** `OAI-SearchBot` is the Search crawler, `GPTBot` is the foundation-model training crawler, and `ChatGPT-User` serves certain user-triggered fetches and actions. Search and training preferences are independent; user-triggered actions can fall outside ordinary bot assumptions.[^openai]

**Search opt-out has a navigational exception.** OpenAI says sites opted out of `OAI-SearchBot` are excluded from ChatGPT Search answers, while navigational links can still be possible. Its publisher FAQ also explains that links or titles obtained through other sources can still appear in applicable experiences, and that a crawler must fetch a page to read its `noindex` directive.[^openai][^publisher]

Choose the intended outcome precisely. Withholding content from one use is different from trying to remove every reference to its URL. [Indexability](../../technical-seo/indexability/) owns the indexing-directive mechanics.

## Check Google's Search AI Setting Separately

**Google's Search generative AI control governs covered Search AI participation; model training has a separate control path.** Google states that the setting rolled out worldwide by August 31, 2026 and covers AI Overviews, AI Mode, and named generative features in Discover. Exclusion affects covered links and grounding while leaving other Search features and training under separate controls.[^google-control]

Inspect the effective property setting and inheritance. A child property can inherit a parent's choice or have an explicit override. Record which property governs the resources under review.

The control does not override separate participation choices for services such as Merchant Center and Ads. Propagation can take days, with some cached content taking longer.[^google-control] Preserve the change time before interpreting an immediate observation.

## Understand Google-Extended's Scope

**Google-Extended is a use-control token with no standalone HTTP crawler identity.** It governs specified Gemini training and grounding uses. Google fetches through existing agents, and Google states that the token does not affect Search inclusion or ranking.[^google-extended]

Verify the configured Google-Extended token against the current product contract. Server logs cannot confirm it through a distinct Google-Extended HTTP user-agent because no such standalone agent exists.

Keep the Search AI participation decision and the relevant model-use decision as separate records.

## Implement Through Technical SEO

Hand [Crawlability](../../technical-seo/crawlability/) and [Indexability](../../technical-seo/indexability/) the desired scope and purpose before choosing robots, server, or page-level controls.

Test the effective response, including CDN or firewall behavior. A robots allowance cannot overcome a server denial. A page directive cannot be read when the relevant crawler cannot fetch the page.

Use current vendor verification mechanisms, including published IP ranges where supplied, to distinguish verified crawler traffic from a request that merely claims a familiar user agent. Avoid freezing a full versioned user-agent string into a permanent policy.[^openai]

For each change, record configuration, scope, deployment time, expected propagation, observed requests, and validation results. General release and rollback ownership stays with [SEO Migrations & Change Management](../../seo-strategy/seo-migrations-and-change-management/).

## Interpret Logs at the Fetch Stage

**A verified crawler request proves a fetch event.** Prompt selection, retrieval use, citation, answer influence, and human referral remain downstream unknowns unless measured separately.

Label training-crawler requests separately from Search-crawler requests and user-triggered access. A rise in GPTBot requests measures training-crawler activity and leaves ChatGPT Search citation visibility unresolved.

Use [AI Search Measurement](../ai-search-measurement/) for downstream observations. Keep unknown stages explicit when bot volume is the only available evidence.

## Recheck Changing Product Contracts

Review controls when vendors add products, rename agents, change scope, or introduce reporting. Preserve the contract URL and check date with the policy.

The reviewed OpenAI and Google publisher contracts do not establish `llms.txt` as a Search ranking or citation control.[^openai][^google-control] A documentation index can be useful for a particular consumer without providing a guaranteed inclusion or citation mechanism.

Decide optional formats from a documented consumer need and measurable outcome. Keep the standard access controls accurate regardless of experimental additions.

[^openai]: OpenAI, [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), checked October 2, 2026. Search, training, user-triggered access, independent preferences, and crawler verification resources.
[^publisher]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. Content inclusion, links obtained through other sources, and fetchable indexing directives.
[^google-control]: Google Search Console, [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), checked October 2, 2026. Covered products, inheritance, exclusion scope, and propagation.
[^google-extended]: Google Crawling Infrastructure, [Google-Extended contract](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers#google-extended), checked October 2, 2026. Product-use token, distinct from Search participation and from a standalone HTTP crawler identity.
