---
summary: "Verified pre-publication state, proposed URL/query sample, and the measurements needed to test GitHub search visibility."
---

# Search Visibility Experiment

## Initial verified state: 2026-10-02

The experiment asks whether GitHub directory and file URLs can independently index and earn useful visibility for SEO searches. It has **not reached a public observation phase**.

Read-only checks at approximately 06:48 UTC established:

- `gh repo view serbyte-development/seo --json nameWithOwner,isPrivate,visibility,url,defaultBranchRef` returned `isPrivate: true`, `visibility: PRIVATE`, default branch `main`.
- `git ls-remote --heads origin main` returned `e96c28509de6ff577125d96bdad4733dd3cff964`. At the start of the completion pass, local HEAD was `fb2e294`, four content commits ahead. This is the initial historical baseline; the authorized checkpoint sync below supersedes its remote-commit state.
- An unauthenticated fetch of `https://github.com/serbyte-development/seo` returned 404. That is consistent with private access and does not diagnose a search-indexing problem.
- Web-search queries `site:github.com/serbyte-development/seo "SEO"`, `site:github.com/serbyte-development/seo "Link Building"`, and `site:github.com/serbyte-development/seo "Link Earning"` returned no results in the available search tool. These are retrieval observations, not an exhaustive Google index check or a rank measurement.

No Search Console property, URL Inspection verdict, impressions, clicks, or controlled ranking observations were obtained. Record these as **unmeasured**, not zero. Those initial checks changed no repository visibility, remote branch, or service state.

## Authorized private checkpoint sync: 2026-10-02

Austin subsequently authorized a commit and sync containing `[checkpoint]`. Commit `249fc2449bbe7c05222f8c9b768bff0f198b6d60` was pushed to the existing private `origin/main`, and the live remote head was verified against that exact commit. Repository visibility remained private. This sync did not begin the public search experiment.

The later selective diagrams and 28-page prose revision remain local. Review and any further push or publication are separate from the completed checkpoint authorization.

## Initial observation sample

Targets below are a proposed panel for a future authorized publication. Query targets are hypotheses, not measured demand or claimed rankings. Preserve both the directory view and README file view to observe which URL, if either, search engines select.

| Resource | Directory or repository URL | File URL | Query target | Current observation |
| --- | --- | --- | --- | --- |
| Homepage | `https://github.com/serbyte-development/seo` | `https://github.com/serbyte-development/seo/blob/main/README.md` | SEO knowledge base | Private; indexing and rank unmeasured |
| Link Building | `https://github.com/serbyte-development/seo/tree/main/link-building` | `https://github.com/serbyte-development/seo/blob/main/link-building/README.md` | link building | Private; indexing and rank unmeasured |
| Technical SEO | `https://github.com/serbyte-development/seo/tree/main/technical-seo` | `https://github.com/serbyte-development/seo/blob/main/technical-seo/README.md` | technical SEO | Private; indexing and rank unmeasured |
| How Google Search Works | `https://github.com/serbyte-development/seo/tree/main/how-google-search-works` | `https://github.com/serbyte-development/seo/blob/main/how-google-search-works/README.md` | how Google search works | Private; indexing and rank unmeasured |
| Link Earning & Linkable Assets | `https://github.com/serbyte-development/seo/tree/main/link-building/link-earning-and-linkable-assets` | `https://github.com/serbyte-development/seo/blob/main/link-building/link-earning-and-linkable-assets/README.md` | link earning and linkable assets | Present in private checkpoint; public indexing and rank unmeasured |

## Publication dependency

Austin must authorize the publication destination and visibility change before this experiment can test public GitHub visibility. The completed push to the existing private repository does not satisfy that dependency. The subsequent diagram and prose revision is local only.

After authorization:

1. Record the published commit, visibility, exact publication timestamp, and accessible sample URLs. Check rendered content and public access without an authenticated GitHub session.
2. Establish the observation method: search engine, country, language, device, location where relevant, query, result depth checked, and whether personalization is controlled. Keep the same panel and method across observations.
3. Record the returned URL, page type, observed position within the inspected results, date/time, and a reproducible evidence reference. If absent, say "not observed in the inspected results"; do not invent a rank or claim deindexing.
4. Keep crawl/indexing evidence separate from search visibility. Use verified first-party evidence only if access to an appropriate property is actually available. Owning this repository does not establish ownership of `github.com` in Search Console.
5. Observe at an agreed cadence and log content, linking, and distribution changes alongside results. Do not attribute a ranking change to one edit when several inputs changed.

An outcome requires dated observations. The presence of complete content or local commits is not evidence that the experiment succeeded.
