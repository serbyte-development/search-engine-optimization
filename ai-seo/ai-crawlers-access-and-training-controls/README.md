# AI Crawlers, Access & Training Controls

**Allowing a training bot is not the switch for AI Search visibility.** OpenAI uses OAI-SearchBot for Search discovery, GPTBot for potential foundation-model training, and ChatGPT-User for certain user-triggered fetches.[^openai]

Choose the product use first, then configure and verify its control. If the goal is Search visibility while limiting training use, those are separate choices.

## Match the Control to the Product

Current contracts checked October 2, 2026:

| Control or agent | What it governs |
| --- | --- |
| OAI-SearchBot | ChatGPT Search discovery |
| GPTBot | Crawling for potential OpenAI foundation-model training |
| ChatGPT-User | Certain user-triggered fetches and actions |
| Googlebot | Google Search crawling |
| Google Search generative AI control | Inclusion in covered Search AI experiences |
| Google-Extended | Specified Gemini training and grounding uses |

These scopes come from the vendors' current contracts.[^openai][^google-control][^google-extended] A broad “allow AI” setting can obscure a decision about an entirely different product.

## Configure OpenAI Search Separately From Training

An illustrative robots configuration for allowing Search crawling while disallowing GPTBot is:

```text
User-agent: OAI-SearchBot
Allow: /

User-agent: GPTBot
Disallow: /
```

An explicit crawler group does not inherit the wildcard group's restrictions. Repeat any exclusions that should also apply to OAI-SearchBot, then test representative allowed and blocked URLs.[^robots-protocol] These rules express crawler preferences; they are not access protection and do not control every user-triggered action.

OpenAI documents a navigational exception to Search opt-out. Sites excluded through OAI-SearchBot can still have navigational links appear, and links or titles obtained from other sources can appear in applicable experiences.[^openai][^publisher] Blocking a crawler is therefore different from removing every reference to a URL.

A crawler must fetch a page to read a page-level `noindex`. [Indexability](../../technical-seo/indexability/) explains that prerequisite.

## Check Google's Search AI Setting

Google's Search generative-AI control covers AI Overviews, AI Mode, and specified generative features in Discover. The documented worldwide rollout date is August 31, 2026.[^google-control]

Exclusion affects covered links and use of crawled site content in the covered generated responses. It does not control model training or act as a ranking/inclusion signal for other Search features. Merchant Center and Ads participation choices also have separate scope.

Inspect the effective property and any inherited or overridden setting. Allow time for propagation before interpreting an immediate observation; changes generally take a few days, with longer caching tails possible.[^google-control]

## Understand Google-Extended

**Google-Extended has no standalone HTTP crawler identity.** It is a robots use-control token for specified Gemini training and grounding uses. Google fetches through existing agents and states that the token does not affect Search inclusion or ranking.[^google-extended]

You cannot validate it by searching logs for a distinct Google-Extended crawler. Validate the token and its current scope separately from the Search participation setting.

## Verify Access at the Server

An allowed robots rule cannot overcome a firewall denial, login requirement, failed response, or unusable delivery.

For a representative resource:

1. Inspect the effective robots and relevant product setting.
2. Check CDN/firewall behavior and the delivered response.
3. Verify crawler identity using the vendor's published mechanisms, including current IP ranges where supplied.
4. Inspect successful and failed requests to important resources.
5. Recheck after the change has propagated.

A request merely claiming a familiar user agent is not verified crawler traffic. Preserve the configuration and change time when diagnosing a later visibility shift.

## Read Logs as Access Evidence

**A verified request proves a fetch event.** It does not prove that a particular prompt retrieved the page, an answer used it, or a person clicked a citation.

Keep Search-crawler, training-crawler, and user-triggered activity separate. A rise in GPTBot requests cannot establish ChatGPT Search growth. Use [AI Search Measurement](../ai-search-measurement/) for downstream observations.

The reviewed Google and OpenAI contracts do not establish `llms.txt` as a Search ranking or citation control.[^openai][^google-control] Add optional formats when a documented consumer needs them, while keeping the actual access controls correct.

[^openai]: OpenAI, [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots), checked October 2, 2026. Search, training, user-triggered access, independent preferences, and crawler verification resources.
[^google-control]: Google Search Console, [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), checked October 2, 2026. Covered products, inheritance, exclusion scope, and propagation.
[^google-extended]: Google Crawling Infrastructure, [Google-Extended contract](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers#google-extended), checked October 2, 2026. Product-use token, distinct from Search participation and from a standalone HTTP crawler identity.
[^publisher]: OpenAI, [Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq), checked October 2, 2026. Content inclusion, links obtained through other sources, and fetchable indexing directives.
[^robots-protocol]: [RFC 9309, Robots Exclusion Protocol, §2.2.1](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.2.1). Matching named groups and wildcard fallback.
