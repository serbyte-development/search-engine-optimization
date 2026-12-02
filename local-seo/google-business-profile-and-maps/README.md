# Google Business Profile & Maps

Google Business Profile (GBP) is the system businesses use to manage their information in Google Search and Maps. Effective profile optimization helps Google identify the business, understand its offerings, and connect customers with it.

A profile has two jobs: represent the business accurately in local search and help customers choose it. Start with eligibility, ownership, and accurate business information. Then optimize the fields that influence relevant searches and the features customers use to make decisions.

## How Google represents a business

Google Maps organizes geographic entities in a system called Geostore. Its internal `GeostoreFeatureProto` structure represents a place's identity, geometry, business information, associated websites, and data sources.[^feature]

RESONEO's 2026 technical investigation describes separate identifiers for geographic features and merchant listings. Information can come from several providers, with source provenance and trust recorded at the field level.[^resoneo] A claimed Business Profile gives the merchant authority to manage business information. Google reconciles that information with other sources before publishing it.

This distinction matters when investigating inaccurate details, duplicate listings, or rejected updates. Check the public listing alongside the information in the management interface.

[Local SEO](../) explains the broader relationship between relevance, distance, prominence, and geographic search demand.

## Establish eligibility and ownership

Identify the real business and the location where it operates before creating a profile.

| Business model | Profile configuration |
| --- | --- |
| **Storefront** | Display the actual location where customers can visit during business hours. Maintain permanent business signage. |
| **Service-area business** | Represent the business's operating location and the areas where it travels to customers. Hide the address when customers cannot visit. |
| **Hybrid business** | Display the customer-facing location and define the areas served away from it. |
| **Multi-location business** | Maintain an eligible profile for each genuine operating location. Service locations require separate staff and service areas. |

Google generally requires in-person customer contact and allows specific exceptions. Online-only businesses, lead-generation companies, remote mailboxes, and virtual offices without qualifying operations are ineligible. A coworking office needs permanent signage, business staff, and customer access during stated hours.[^eligibility][^guidelines]

Create one profile for each eligible location. Public-facing departments and individual practitioners can qualify for separate profiles under specific rules. A practitioner must be directly contactable at the verified location during stated hours. A sole practitioner representing a branded organization should generally share the organization's profile.[^guidelines]

### Claim and verify the profile

Search Google Maps for the existing business before creating a listing. Claim an unmanaged listing or request access from the current owner. The business should retain primary ownership and grant employees or agencies their own access.[^ownership][^roles]

Google determines the available verification methods. Depending on the business, these may include video, live video, phone, email, or mail.

Video verification demonstrates three things:

- **Location:** The address, surroundings, and actual place of operation.
- **Business operations:** Signage and premises for storefronts, or equipment and other evidence of real service operations.
- **Management authority:** Access to business-only areas, equipment, or relevant documents.

Prepare evidence that matches the business information and complete the available verification method. Significant information changes may require reverification.[^verification][^video]

Verification is part of a broader publication process. Google's Verifications API distinguishes `hasBusinessAuthority` (authority over the business) from `hasVoiceOfMerchant` (permission to have edits published). Its response describes separate resolution paths for verification, ownership conflicts, pending review, and policy compliance.[^voice]

## Configure the business information

Use the actual business name, operating location, direct contact information, opening hours, and official website. Check the map pin and the publicly displayed information.

### Business name

Business names influence query relevance. In a reversible experiment published in 2023, Sterling Sky added descriptive terms to a restaurant's profile name, observed stronger rankings for those terms, and observed declines after removing them.[^name-test]

Use the business name recognized by customers and supported by real-world branding. Google prohibits unnecessary services, locations, and promotional terms added to the profile name. Violations can result in suspension.[^guidelines]

### Address and service area

Set the pin at the actual operating location. Display a street address when customers can visit the premises. For businesses that travel to customers, specify the areas they genuinely serve and hide non-customer-facing addresses.

A service area communicates operational coverage. Adding more cities does not establish a larger Maps ranking radius.[^service-area-test]

A profile's address visibility can affect its performance. Sterling Sky reported ranking declines after hiding the address of a home-service company and recovery after restoring it.[^hidden-address] Apply the configuration that matches the business's eligibility and operating model. If a service business needs a storefront, establish a genuine customer-facing location before displaying its address.

### Opening hours

Set accurate regular and special hours, including holidays and temporary changes.

In December 2023, Google Search liaison Danny Sullivan confirmed that whether a business is open had become a stronger local ranking signal for non-navigational queries. BrightLocal's study of 50 businesses across ten categories observed ranking differences between open and closed hours.[^openness][^hours-test]

Customers searching for an immediate service may benefit from a business that is available now. Compare local rankings at equivalent times and advertise 24-hour operations only when the business actually provides them.

### Contact and website links

Provide a phone number that reaches the business. Link the profile to the website page representing that business or its individual location.

Sterling Sky observed improved local rankings after changing a law firm's profile destination from its home page to the relevant location page.[^landing-page] The linked page should explain the location's services, provide accurate contact details, and give customers a clear next step.

Test website, call, booking, and other available action links as a customer. Link to the most appropriate destination for each action. [Local Website SEO](../#local-website-seo) covers the supporting website workflow.

## Optimize categories and services

Categories help Google understand what a business is. Services describe the work it performs.

Google's research on class-level knowledge demonstrates how Maps can use business categories to infer likely offerings when individual place data is incomplete.[^category-research] This helps explain why choosing the right business classification is a high-priority optimization.

### Primary and additional categories

Select the most specific accurate category that represents the business's principal activity. Review additional categories for other substantial business activities.

Whitespark's 2026 observational study of 1.8 million profiles found that listings with specific primary categories appeared in the top ten more frequently than listings with generic categories: 12.5% versus 9.2%. Relevant combinations of primary and additional categories were also associated with stronger rankings.[^category-study]

Additional categories can broaden the searches for which a business is relevant. Sterling Sky's category testing found improvements from adding relevant categories without observed losses for the primary category.[^category-test]

For example, a dental practice that primarily provides general dentistry may choose Dentist as its primary category and Cosmetic Dentist as an additional category if it genuinely provides that service. A practice specializing in orthodontics should choose the category that represents that specialty.

Review categories offered by Google, customer search demand, and the business's actual service mix. A competitor's categories can reveal useful options. Select the categories that describe your own business accurately.

### Predefined and custom services

Complete the relevant services available for each category. Google's Business Information API distinguishes structured service items from free-form custom service items.[^business-api]

Sterling Sky initially found no ranking effect from predefined services in 2019. Its repeated tests beginning in 2022 found improvements for searches related to newly added services. Whitespark subsequently reproduced improvements in its own testing. Sterling Sky also observed improvements after adding relevant custom services.[^services-test][^services-replication][^custom-services]

Use predefined services when they match the work performed. Add custom services for genuine offerings the predefined list does not cover. Describe services clearly and accurately.

Review categories and services when the business changes its offerings or when Google adds relevant options.

## Complete customer-facing features

Once the core information is accurate, make the profile useful to the people who discover it.

| Feature | How to use it |
| --- | --- |
| **Business description** | Explain the business's services, specializations, and useful differentiators. |
| **Photos and videos** | Show actual premises, team members, products, equipment, and completed work. |
| **Posts** | Share timely updates, offers, and events. |
| **Products, menus, and inventory** | Describe available offerings through supported features for the business type. |
| **Attributes** | Answer specific customer questions about accessibility, facilities, amenities, and services. |
| **Action links** | Make appointments, reservations, orders, and other supported customer actions easy to complete. |

Available features depend on the business's categories and market. The description, products, posts, media, and attributes have distinct purposes.[^profile-fields][^business-api]

A completed profile gives customers more information to evaluate the business. Whitespark's completeness study found an association between complete profiles and stronger rankings, but its index combined several fields and did not isolate individual ranking effects.[^category-study]

### Photos and posts

Use real, representative photographs and publish updates when you have useful information to share.

Sterling Sky added photos to four profiles in different industries and measured no local ranking improvement. Its separate posting experiment published weekly updates across three profiles for nine weeks and found no measurable ranking gains from the posts.[^photos-test][^posts-test]

Prioritize relevant categories, services, and accurate operational information when improving search relevance. Use photos and posts to communicate value and help customers decide whether to contact the business.

## Maintain the profile and resolve problems

Periodically check the published listing, pending updates, ownership, and any restrictions.

Google's Business Information API distinguishes differences between merchant-submitted and Google-updated information through `diffMask` and identifies pending changes through `pendingMask`.[^updates-api] Google can review or reject edits. In April 2026, Google Maps product manager Bibek Samantaray announced additional protections and proactive alerts for important suggested edits.[^maps-protection]

Investigate the source of incorrect information and submit accurate corrections with supporting evidence. Maintain a record of business changes and important profile edits.

### Duplicates, relocations, and business changes

When two listings represent the same business, resolve the duplicate instead of maintaining competing copies. When separate eligible businesses share an address, establish their distinct identities with appropriate evidence.[^duplicates]

Generally, preserve the existing profile when the same business relocates or changes ownership. Google requires a new profile for relocated businesses whose physical location defines the customer experience, such as certain dining, lodging, and entertainment venues. A substantially different business also requires a new profile.[^business-changes]

Keep ownership access, website information, and supporting business documents current. [Local Citations & Business Data](../#local-citations--business-data) covers reconciling business information across external platforms.

### Suspensions and verification problems

A restriction can interrupt the business's ability to appear or publish information in Maps. Google's 2017 study of suspended listings documented fraudulent business representations and verification abuse, illustrating the purpose of these protections.[^abuse-research]

If a profile is suspended or disabled:

1. Identify the affected profile and the enforcement reason.
2. Check eligibility and correct policy violations.
3. Prepare genuine supporting documents, such as business registration, licensing, or utility bills, with information matching the profile.
4. Resolve account-level restrictions when applicable and submit an appeal through Google's official process.
5. Review the outcome and follow the available resolution steps.

Avoid creating a replacement profile for the same business during an appeal.[^appeals] When verification or an ownership conflict prevents publication, resolve that underlying condition first.

## Prioritize the work

An existing profile audit should progress from the ability to publish to the ability to match relevant searches, then to the customer experience.

- Resolve eligibility, ownership, verification, duplicates, and restrictions first.
- Correct the business's name, location, hours, and contact information.
- Improve the category and service choices and the linked website destination.
- Complete the useful customer-facing fields, manage genuine reviews, and keep the profile current.
- Compare visibility and customer acquisition before and after meaningful changes.

Measure ranking effects for specific searches across representative locations and at comparable times. Track actual leads and sales alongside profile interactions. [Local Rank Tracking & Measurement](../#local-rank-tracking--measurement) explains how those measurements fit into the wider Local SEO program.

[^feature]: [Google Content Warehouse: GeostoreFeatureProto](https://google-api-content-warehouse.hexdocs.pm/0.4.0/GoogleApi.ContentWarehouse.V1.Model.GeostoreFeatureProto.html).
[^resoneo]: RESONEO, [Google Map dissected: 72 ranking signals, 395 methods and the architecture linking the Web, places and AI](https://think.resoneo.com/google-map-dissected/), August 2026, sections 3 to 7.
[^eligibility]: [Google Business Profile: Business eligibility and ownership guidelines](https://support.google.com/business/answer/13763036), product policy.
[^guidelines]: [Google Business Profile: Guidelines for representing your business on Google](https://support.google.com/business/answer/3038177), product policy.
[^ownership]: [Google Business Profile: Request ownership of a Business Profile](https://support.google.com/business/answer/4566671).
[^roles]: [Google Business Profile: Add and remove profile owners and managers](https://support.google.com/business/answer/3403100).
[^verification]: [Google Business Profile: Verify your business on Google](https://support.google.com/business/answer/7107242).
[^video]: [Google Business Profile: Verify your business with a video recording](https://support.google.com/business/answer/14271705).
[^voice]: [Verifications API: getVoiceOfMerchantState](https://developers.google.com/my-business/reference/verifications/rest/v1/locations/getVoiceOfMerchantState).
[^name-test]: Joy Hawkins, [Google Business Profile: How Much Do Keywords in the Business Name Impact Ranking?](https://www.sterlingsky.ca/keyword-stuffing-gmb-name/), August 9, 2023.
[^service-area-test]: [Sterling Sky: Does the Service Area in Google My Business Impact Ranking?](https://www.sterlingsky.ca/does-the-service-area-in-google-my-business-impact-ranking/).
[^hidden-address]: Joy Hawkins, [Sterling Sky: Hiding your address and Google Business Profile rankings](https://www.sterlingsky.ca/hiding-address-google-business-ranking/), updated September 2026.
[^openness]: Barry Schwartz, [Google local search ranking algorithm strengthens openness signal](https://searchengineland.com/google-local-search-ranking-algorithm-strengthens-openness-signal-435834), December 16, 2023, reporting Danny Sullivan's confirmation.
[^hours-test]: Sammy Paget, [BrightLocal: Study: Business Opening Hours and Local Rankings](https://www.brightlocal.com/research/study-business-opening-hours-and-local-rankings/), December 2023.
[^landing-page]: [Sterling Sky: Google Business Profile landing pages](https://www.sterlingsky.ca/google-business-profile-landing-pages/).
[^category-research]: Google Research, [Addressing Label Sparsity with Class-Level Common Sense for Google Maps](https://research.google/pubs/addressing-label-sparsity-with-class-level-common-sense-for-google-maps/), 2022.
[^category-study]: Darren Shaw, [What 1.8 million Google Business Profiles tell us about local SEO success](https://searchengineland.com/google-business-profiles-local-seo-success-data-485727), August 25, 2026.
[^category-test]: [Sterling Sky: 99 Problems but GMB Category Dilution Ain't One](https://www.sterlingsky.ca/99-problems-but-gmb-category-dilution-aint-one/), 2020.
[^business-api]: [Business Information API: Location resource](https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations).
[^services-test]: [Sterling Sky: Do services in Google Business Profile impact ranking?](https://www.sterlingsky.ca/services-in-google-business-profile-impact-ranking/), tests beginning in 2019 and 2022.
[^services-replication]: [Whitespark: How to Easily Boost Local Rankings with Google's Predefined Services](https://whitespark.ca/blog/how-to-easily-boost-local-rankings-with-googles-predefined-services/), October 2024.
[^custom-services]: [Sterling Sky: Do Custom Google Business Profile Services Impact Ranking?](https://www.sterlingsky.ca/do-custom-google-business-profile-services-impact-ranking/), 2024.
[^profile-fields]: [Google Business Profile: Edit your Business Profile](https://support.google.com/business/answer/3039617), supported fields.
[^photos-test]: Joy Hawkins, [Does Adding Photos in Google My Business Increase Ranking?](https://www.sterlingsky.ca/photos-ranking-google-my-business/), October 4, 2021.
[^posts-test]: Joy Hawkins, [Do Google Posts Impact Ranking?](https://www.sterlingsky.ca/do-google-posts-impact-ranking/), July 26, 2021.
[^updates-api]: [Google Business Profile APIs: Accept or reject Google updates](https://developers.google.com/my-business/content/accept-or-reject-updates).
[^maps-protection]: Bibek Samantaray, [New ways we're protecting businesses on Maps](https://blog.google/products-and-platforms/products/maps/new-ways-were-protecting-businesses-on-maps/), April 16, 2026.
[^duplicates]: [Google Business Profile: Resolve duplicate profiles and ownership issues](https://support.google.com/business/answer/12756178).
[^business-changes]: [Google Business Profile: Policy overview](https://support.google.com/business/answer/13762416), changes to business identity and location.
[^abuse-research]: Google Research, [Pinning Down Abuse on Google Maps](https://research.google/pubs/pinning-down-abuse-on-google-maps/), 2017.
[^appeals]: [Google Business Profile: Fix suspended or disabled profiles](https://support.google.com/business/answer/4569145).
