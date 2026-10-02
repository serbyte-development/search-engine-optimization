# AI Crawlers, Access & Training Controls

AI access governance identifies which product may fetch or use content and for what purpose. Search discovery, model training, and user-triggered actions require separate decisions.

**Set policy by product purpose.** An “AI bot” label is too broad to determine what a request means or which publisher control applies.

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

OpenAI documents independent `OAI-SearchBot` and `GPTBot` preferences: a publisher can permit Search while declining training. `ChatGPT-User` serves certain user-initiated actions and is not the Search-inclusion control; ordinary robots rules may not apply to those actions.[^openai]

OpenAI also distinguishes Search-answer inclusion from possible navigational links for opted-out sites.[^openai] Its publisher FAQ explains that links or titles obtained through other sources can still appear in applicable experiences, and that a crawler must be able to fetch a page to read its `noindex` directive.[^publisher]

Choose the intended outcome precisely. Withholding content from one use is different from trying to remove every reference to its URL. [Indexability](../../technical-seo/indexability/) owns the indexing-directive mechanics.

## Check Google's Search AI Setting Separately

Google states that its Search generative AI control rolled out worldwide by August 31, 2026. It covers AI Overviews, AI Mode, and named generative features in Discover. Exclusion affects covered links and grounding, without acting as a ranking or inclusion signal for other Search features or controlling model training.[^google-control]

Inspect the effective property setting and inheritance. A child property can inherit a parent's choice or have an explicit override. Record which property governs the resources under review.

The control does not override separate participation choices for services such as Merchant Center and Ads. Propagation can take days, with some cached content taking longer.[^google-control] Preserve the change time before interpreting an immediate observation.

## Understand Google-Extended's Scope

Google-Extended is a robots product token for specified Gemini training and grounding uses. It has no separate HTTP request user-agent string; Google fetches through existing agents and applies the token as a use control. Google states that the token does not affect Search inclusion or ranking.[^google-extended]

Do not search logs for a nonexistent distinct Google-Extended crawler and treat its absence as evidence that the policy failed. Verify the configured token and the current product contract instead.

Keep the Search AI participation decision and the relevant model-use decision as separate records.

## Implement Through Technical SEO

Hand [Crawlability](../../technical-seo/crawlability/) and [Indexability](../../technical-seo/indexability/) the desired scope and purpose before choosing robots, server, or page-level controls.

Test the effective response, including CDN or firewall behavior. A robots allowance cannot overcome a server denial. A page directive cannot be read when the relevant crawler cannot fetch the page.

Use current vendor verification mechanisms, including published IP ranges where supplied, to distinguish verified crawler traffic from a request that merely claims a familiar user agent. Avoid freezing a full versioned user-agent string into a permanent policy.[^openai]

For each change, record configuration, scope, deployment time, expected propagation, observed requests, and validation results. General release and rollback ownership stays with [SEO Migrations & Change Management](../../seo-strategy/seo-migrations-and-change-management/).

## Interpret Logs at the Fetch Stage

A verified request establishes that an agent fetched a resource at a time and received a response. It does not establish a specific user's prompt, retrieval selection, citation, answer influence, or visit by a person.

Label training-crawler requests separately from Search-crawler requests and user-triggered access. A rise in GPTBot requests is not evidence of improved ChatGPT Search citation visibility.

Use [AI Search Measurement](../ai-search-measurement/) for downstream observations. Keep unknown stages unknown instead of inferring them from bot volume.

## Recheck Changing Product Contracts

Review controls when vendors add products, rename agents, change scope, or introduce reporting. Preserve the contract URL and check date with the policy.

The reviewed OpenAI and Google publisher contracts do not establish `llms.txt` as a Search ranking or citation control.[^openai][^google-control] A documentation index can be useful for a particular consumer without providing a guaranteed inclusion or citation mechanism.

Decide optional formats from a documented consumer need and measurable outcome. Keep the standard access controls accurate regardless of experimental additions.

[^openai]: OpenAI, [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), checked October 2, 2026. Search, training, user-triggered access, independent preferences, and crawler verification resources.
[^publisher]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. Content inclusion, links obtained through other sources, and fetchable indexing directives.
[^google-control]: Google Search Console, [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), checked October 2, 2026. Covered products, inheritance, exclusion scope, and propagation.
[^google-extended]: Google Crawling Infrastructure, [Google-Extended contract](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers#google-extended), checked October 2, 2026. Product-use token, distinct from Search participation and from a standalone HTTP crawler identity.
