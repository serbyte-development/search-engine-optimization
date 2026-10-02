# Business Profiles & Local Entities

A business profile is a maintained representation of a real location. Its job is to help a customer identify the business, understand what it offers, and take the correct next step.

**Manage the underlying business facts before optimizing their presentation.** An attractive profile with the wrong hours or booking destination sends people into a broken experience. For multiple locations, uncontrolled edits multiply that problem.

## Establish a Location Registry

Assign every real location a stable internal identifier and a responsible owner. Keep platform IDs and website URLs attached to that identifier so a name change does not break reporting or ownership.

Google's Business Profile API exposes a location ID and an account-unique store code for joining the profile to an organization's records. Its name field represents the real-world business name, and its address and service-area fields distinguish operating models.[^location]

The registry is an operational control system. Organize it around decisions:

| Record | Question it must answer |
| --- | --- |
| Identity and ownership | Which real business is this, and who can confirm its facts? |
| Operating model | Do customers visit it, does it visit customers, or both? |
| Customer routes | Where should a call, visit, booking, or website click lead? |
| Availability | What is open now, and which planned exceptions apply? |
| Representation map | Which profile, page, directory records, and systems refer to it? |
| Change history | What changed, who approved it, and where was it verified? |

Retain the date and evidence behind important facts. “The branch manager confirmed holiday hours yesterday” is a stronger record than an undated spreadsheet cell.

## Describe What the Business Actually Is

Use the real public name. Adding unrelated search phrases to that name corrupts the identity field. An apparent ranking benefit does not change the real-world-name requirement.[^location] Describe services through the appropriate fields and the website.

Categories have identifiers and localized labels. **Select categories for what the business actually is.** Add other categories only when they represent a real offering or business type.[^categories] The data structure establishes category semantics; ideal counts and ranking weights remain undisclosed.

Supported attributes vary with category and country and can change. Confirm the available options before publishing or synchronizing them.[^attributes] An accessibility field is a factual claim about the location. Fill it from verified information from that location.

## Model Storefronts and Service Areas Correctly

Separate where customers may visit from where the business travels to serve them. The Location API treats customer-location-only businesses differently from storefronts.[^location]

**Match the visible profile to the real operating model.** A location that cannot receive customers should not imply that it can. A declared service area should describe where work is genuinely available.

Sterling Sky's published field observations found no corresponding visibility expansion when the declared service area was enlarged in the cases it tracked. The article carries a September 2026 update date but includes older observations. Treat it as bounded practitioner evidence with limited generalizability.[^service-area]

Evaluate geographic visibility through [Local Search Visibility & Geography](../local-search-visibility-and-geography/), using consistent observation points and queries.

## Validate Customer Routes

For each important profile action, complete the same journey a customer would:

- Call the published route using an authorized test process.
- Open the website destination and confirm that it represents the intended location.
- Check whether booking links offer the correct branch and service.
- Inspect directions and arrival information where access is ambiguous.
- Confirm that regular and exceptional hours match actual availability.

Record the result and an owner for any failure. **Verify the live customer journey after every consequential profile change.**

When tracking links or phone routes, preserve reliable customer access and maintain a consistent location join in analytics. [SEO Analytics & Measurement](../../seo-analytics/) covers measurement design; tracking convenience should not determine the business identity.

## Reconcile Published Data

The source of truth and the live profile can diverge. Google's Business Information API exposes a method for reading Google-updated location data, which makes reconciliation an explicit part of the product's operating model.[^updates]

Compare the live representation with verified business facts. Classify differences before acting:

| Difference | Response |
| --- | --- |
| Internal registry is stale | Confirm the real change and update the registry first |
| Profile is inaccurate | Correct the affected field and verify the public result |
| Website or important citation is stale | Repair that representation with its owner |
| Two records may describe the same place | Investigate identity and ownership before creating another profile or removing a record |
| Change is still pending or disputed | Keep the state visible; do not mark it complete merely because it was submitted |

Investigate external changes before overwriting them. A customer or platform update may reveal a real operational change your internal system missed.

## Govern Location Changes

Treat openings, relocations, closures, rebrands, and acquisitions as coordinated events. Prepare the changes, assign owners, apply them through the appropriate systems, and verify the result.

A relocation checklist should identify the effective date, old and new customer routes, profile treatment, website changes, important references, and customer communications. A closure needs an accurate status and a useful explanation of any real alternative. Do not silently send every closed location's website visitors to the homepage.

[Information Architecture](../../seo-fundamentals/information-architecture/) determines whether an old location resource has a genuine successor. [Redirects & Status Codes](../../technical-seo/redirects-and-status-codes/) covers the resulting URL behavior.

For a chain, assign field-level responsibility. Operations may own hours, the location team may verify services, and a central team may publish changes. Whoever publishes must be able to trace the value back to its accountable source.

## Verify Completion

**A correction is complete when the intended representation is live and the customer route works.** Record the location, change, affected systems, verification date, and any unresolved differences.

Measure preventable errors, time to correction, repeated data conflicts, and failed customer journeys. These are direct operational results. A profile completeness score alone cannot establish accuracy or explain a ranking change.

## Common Myth

### A Service Business Needs a Profile for Every Target City

Serving another city does not create another eligible business location. Google's profile rules allow separate service-business profiles for genuinely separate locations with their own staff and service areas. Create profiles around eligible real entities, then describe their actual coverage. City-targeting ambitions alone do not satisfy that requirement.[^eligibility]

[^location]: Google Business Profile, [Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations). Identity, store-code, name, and operating-model contracts. Used only for product behavior.
[^categories]: Google Business Profile, [Categories resource](https://developers.google.com/my-business/reference/rest/v4/categories). Structured category identifiers and labels.
[^attributes]: Google Business Profile, [Manage Attributes](https://developers.google.com/my-business/content/attributes), checked October 2, 2026. Available attributes are dynamic and category/country dependent.
[^service-area]: Colan Nielsen, Sterling Sky, [Does the Service Area in Your Google Business Profile Impact Ranking?](https://www.sterlingsky.ca/does-the-service-area-in-google-my-business-impact-ranking/). Page dated September 22, 2026; includes earlier field observations. Limited practitioner evidence.
[^updates]: Google Business Profile, [locations.getGoogleUpdated](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations/getGoogleUpdated). Product operation for inspecting Google-updated location information.
[^eligibility]: Google Business Profile, [Guidelines for representing your business](https://support.google.com/business/answer/3038177?hl=en), service-area and storefront eligibility rules, checked October 2, 2026. Product participation requirements; separate provisions exist for eligible departments and practitioners.
