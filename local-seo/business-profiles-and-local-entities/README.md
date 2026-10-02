# Business Profiles & Local Entities

**A missing relevant category is worth checking before writing more city-targeted copy.** Categories describe the business type directly. In one Sterling Sky case, a landscaper added Landscape Designer, Landscape Architect, and Retaining Wall Supplier, then improved visibility for matching niche-service searches.[^category-test]

The case is uncontrolled and gives no effect size. It nevertheless supplies a useful diagnosis: when a real service has weak Local Pack visibility, check whether the profile accurately represents that service.

A profile also represents a real place. Categories cannot compensate for a false location, and a service-area field does not move the business closer to the searcher.

## Match Categories to Real Offerings

Map the important discovery queries to what the business actually does. Inspect the primary category and relevant additional categories, then compare them with consistently visible competitors.

Use the comparison to find omissions, not to copy every category a competitor uses. Select categories for actual business types; represent individual services in their supported service fields. Google's category resource distinguishes categories from their available service types and supplies no ideal category count.[^categories]

Represent the real public business name. Put services and coverage in their appropriate fields and supporting pages rather than inserting search phrases into the identity field.[^location]

After a meaningful category change, compare the same queries at the same geographic points. Keep other changes limited where practical. An improvement confined to newly represented services is more informative than a single aggregate grid score.

## Separate Physical Location From Service Coverage

A storefront receives customers. A service-area business travels to them. The profile's address and operating model should represent that distinction accurately.[^location]

Physical location can materially change visibility. In two published relocation cases, a home-services business improved after moving closer to the scan point, and a lawyer improved after leaving a building with competing attorneys.[^relocation] The second case changes co-location as well as position, so neither establishes a universal distance effect.

By contrast, Sterling Sky's service-area observations did not show corresponding visibility expansion when distant service areas were added.[^service-area] Adding cities describes coverage; it does not establish that the business will rank throughout them.

Use [geographic measurement](../local-search-visibility-and-geography/) to identify the area where the business competes and the queries for which it remains weak.

## Make the Website Destination Specific Enough to Help

A profile click should reach the resource that fulfills the local task. For a multi-location business, that is often a location page with the correct service, branch, contact route, and booking state.

For example, a clinic's profile should not send a visitor into a booking flow that silently defaults to another office. A branch page should show services available there, useful arrival information, staff or facilities when relevant, and current operating details.

The location API supports a location-specific website URL and stable location identifiers.[^location] Use those IDs to connect reporting across name changes and to avoid mixing branches.

## Correct Consequential Conflicts

Prioritize discrepancies by their effect on discovery and use:

| Conflict | Why it matters | Fix |
| --- | --- | --- |
| Wrong category or omitted real business type | The profile may poorly represent relevant service queries | Correct the category representation and remeasure |
| Wrong address or pin | The location and customer arrival route are wrong | Verify the real location and published position |
| Old phone, hours, or booking destination | Interested customers cannot complete the task | Repair the route and test the live result |
| Duplicate or confused location identity | Edits and reporting may refer to the wrong business record | Resolve which real entity each record represents |
| Cosmetic address abbreviation | It may still describe the same place | Confirm equivalence before spending effort |

Google-updated profile data can diverge from an internal spreadsheet. The API exposes that state for comparison.[^updates] Verify the real-world fact before overwriting a change; the outside update may be correct.

## Coordinate Moves, Closures, and Rebrands

A move can change both ranking geography and customer access. Record the effective date, real new location, profile treatment, website destination, and important references. Measure the spatial pattern before and after the move so it is not confused with a category or review effect.

A closure requires a truthful status and a useful explanation of any successor. An old branch page may still serve customers looking for records, support, or relocation information. Choose its fate from that continuing task; [redirects and status codes](../../technical-seo/redirects-and-status-codes/) implement the decision.

For several locations, keep one small record per place: stable ID, real facts, profile/page URLs, responsible contact, and consequential change dates. The purpose is to prevent repeated errors and make performance changes interpretable.

## Common Myth

### A Service Business Needs a Profile for Every Target City

**A target city is not automatically a business location.** Separate profiles require genuinely eligible locations; serving customers in another city does not create one.[^eligibility] Represent the real service footprint and improve the relevant resources instead of manufacturing addresses.

[^category-test]: Joy Hawkins, [How Many Categories Does Your Google Business Profile Need?](https://www.sterlingsky.ca/google-business-profile-categories/), August 12, 2025. One landscaper added three relevant categories; no magnitude, control, or duration reported.
[^categories]: Google Business Profile, [Categories resource](https://developers.google.com/my-business/reference/rest/v4/categories). Structured category identifiers and labels.
[^location]: Google Business Profile, [Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations). Identity, store-code, name, and operating-model contracts. Used only for product behavior.
[^relocation]: Joy Hawkins, [Does Moving Your Business Impact Rankings? Two Case Studies](https://www.sterlingsky.ca/moving-impact-ranking-local-seo/), November 15, 2023. Underlying case dates unspecified; two uncontrolled relocation cases with different mechanisms.
[^service-area]: Colan Nielsen, Sterling Sky, [Does the Service Area in Your Google Business Profile Impact Ranking?](https://www.sterlingsky.ca/does-the-service-area-in-google-my-business-impact-ranking/). Page dated September 22, 2026; includes earlier field observations. Limited practitioner evidence.
[^updates]: Google Business Profile, [locations.getGoogleUpdated](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations/getGoogleUpdated). Product operation for inspecting Google-updated location information.
[^eligibility]: Google Business Profile, [Guidelines for representing your business](https://support.google.com/business/answer/3038177?hl=en), service-area and storefront eligibility rules, checked October 2, 2026. Product participation requirements; separate provisions exist for eligible departments and practitioners.
