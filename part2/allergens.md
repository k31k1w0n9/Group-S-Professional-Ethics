# Part 2 — Allergens and Food Safety

[Back to the report](../README.md) · [Part 1 allergen findings](../issues/food-listings-and-allergens.md#54-allergen-and-food-safety-information)

## New Evidence: Allergen Survey of All Public Listings

Part 1 reviewed four listings from two stores. To test whether the gaps found there are typical, on 12 November 2026 we reviewed every listing (including sold-out items) at all 18 stores shown on ReMeal’s public web shop, with the location set to Kuala Lumpur (ReMeal, n.d.-e). We recorded any allergen wording in each listing (Appendix, Table B1). The Android app shows the same free-text descriptions, with no separate allergen field on the listing sheet (privacy screenshots e06–e07, 16 November).

**Table 5.1. Allergen information across 178 listings**

| Measure | Result |
|---|---|
| Listings with any allergen statement | 32 of 178 (18%), from 2 of 18 stores |
| Stores with no allergen statement on any listing | 16 of 18 |
| Mystery or surprise items with no allergen statement | 15 of 15 (bakery bags, cakes, bento) |
| Listings sold specifically for children with no allergen statement | 13 of 13 |
| Allergen statements with an unclear or contradictory meaning | 2 of 32 |

Excluding one grocer’s 31 items (raw produce, rice and coffee), the share with an allergen statement is 32 of 147 (22%). The seven listings recorded for the descriptions section on 26 November, three of them from stores added since our survey, show the same pattern: only one (Linkway Cafe, also at Sunway Resort Hotel) names allergens (Descriptions section, Table 1).

Allergen information is written as free text inside each description, so its format depends on the vendor. Sunset Terrace’s newer set meals separate “Contains” from “May contain” and warn of cross-contamination risk. Its earlier menus list allergens without saying which category applies. Two notes are unclear. One reads “Shelfish,Dairy,Nuts,Gluten free”, which could mean that the dish is free of all four or only of gluten. Another lists “shellfish (razor clam)” and then “no shellfish, fish, egg as ingredients”. Krem Tarik uses a short, consistent line (“Contains dairy”), once misspelt “Contains diary”.

Customers also cannot narrow listings by allergen. On 29 November the web shop offered only course-type categories (Mystery Bags, Dine-In, Meals, Desserts and others) and a search box, with no dietary filter; the app’s home screen shows the same (e06). Search matches listing titles, not descriptions: “waffle” found 10 items, but “dairy”, “gluten” and “allergen” found none, although 12 Krem Tarik listings say “Contains dairy” (screenshots a01–a05 in `appendix/screenshots/part2-allergens/`; a05 shows one such listing).

Checkout adds no allergen warning either (Fig. A20). The only place to mention an allergy is a free-text “Notes to Seller” box, which vendors may decline without refund (ReMeal, 2024b, § 5.2), and the out-of-stock option defaults to “Replace with alternative if available”, so a customer may receive an item whose description they never read.

## Analysis Using the SE Code

### Clause 1.04 — Disclose potential dangers: partly meets

**Claim.** ReMeal discloses the general allergen risk, but not where customers decide what to buy.
**Evidence.** The Terms say goods are not guaranteed allergen-free and tell customers to contact the vendor (ReMeal, 2024b, § 5.3). Yet 146 of 178 listings carry no allergen statement or warning, and checkout repeats none (Fig. A20).
**Reasoning.** Clause 1.04 asks engineers to disclose potential dangers associated with software or related documents to appropriate persons. A warning placed only in the Terms reaches few users, since most people skip such documents (Obar & Oeldorf-Hirsch, 2020).
**Counterpoint.** The danger comes from the food, not the software, and ReMeal does disclose it. However, listing pages are the documents customers rely on, so a warning there falls within the clause.

### Clause 1.03 — Approve only safe software: partly meets

**Claim.** The listing design leaves safety information entirely to vendors’ free text.
**Evidence.** Formats vary, two notes are contradictory, and misspellings appear. Sunset Terrace shows that clear “Contains / May contain” statements are feasible.
**Reasoning.** Software that publishes a note such as “Shelfish,Dairy,Nuts,Gluten free” without a structured field or a prompt to check it gives no well-founded belief that allergen information is safe to rely on.
**Counterpoint.** Even a perfect field depends on vendors’ knowledge and food handling, which ReMeal cannot verify (Tan et al., 2023). The platform can improve how information is collected, but cannot guarantee it is accurate.

### Clause 1.07 — Consider factors that reduce access: diverges

**Claim.** Customers with food allergies get little of ReMeal’s benefit.
**Evidence.** Sixteen of 18 stores give no allergen information. All 15 mystery items and all 13 children’s listings lack it. Neither the app nor the web shop has an allergen filter, and search ignores the allergen statements that do exist.
**Reasoning.** Clause 1.07 asks engineers to consider factors that diminish access to software’s benefits. Food hypersensitivity is such a factor: an allergic customer must open listings one by one, and the cheapest items (mystery bags) are the least usable.
**Counterpoint.** Mystery items are uncertain by design, and customers can ask vendors. That shifts the burden to each customer, however, and we did not test how quickly or accurately vendors answer, so the cost of asking remains unmeasured.

## Why the Code Cannot Settle This (input for Section 6)

The tension sits inside clause 1.03 itself, which asks for software that is safe and does not harm the environment. Requiring a structured allergen field supports safety, but it may deter small vendors from listing surplus food, which works against waste reduction. Mystery bags are the hardest case: their contents change daily, so an accurate allergen list may be impossible, yet they make up a large share of affordable items. The decision also lies with ReMeal’s management and its vendors rather than with individual engineers. The evidence for the theories section is:

- **Feasibility:** Sunset Terrace (20 detailed statements) and Krem Tarik (12 one-line statements) show that disclosure is possible.
- **Hardest case:** 15 mystery items carry no statement.
- **Who is exposed:** the 13 children’s listings show that the people at risk may not be the people placing the order.

## Stakeholders Affected (input for Section 2)

| Stakeholder | Feature or practice | Effect | Evidence |
|---|---|---|---|
| Customers with food allergies (direct) | Free-text allergen notes; the Terms tell customers to ask vendors | Must check with each vendor before ordering, or avoid most listings | 146 of 178 listings with no statement; § 5.3 |
| Children and others who eat food someone else bought (indirect) | Children’s and mystery listings without allergen information | Exposed to risk without seeing the listing themselves | 13 of 13 children’s listings, 15 of 15 mystery items |
| Vendors and kitchen staff (business partners, workers) | Vendors write all allergen information; ReMeal disclaims its accuracy | Carry the disclosure burden and answer allergen questions | § 9.3; varied formats; staff knowledge gaps (Tan et al., 2023) |
| ReMeal and its developers (operator) | Listing form with no structured allergen field | Control how allergen information is collected and shown | Formats vary by vendor; contradictory notes are published |
| Regulators (indirect) | Food-labelling rules written for packaged food | Unclear oversight of allergen information in app listings | Food Regulations 1985; Soon (2018) |

## Recommendation (input for Section 8)

**Require a choice, not a list.** Every listing should carry one of three structured options: “Contains: …”, “May contain: …”, or “Allergen information not provided — ask the store”. Customers should also see the § 5.3 warning on the listing and at checkout, not only in the Terms. The form should flag notes that name an allergen and also deny it, such as the razor-clam note, for the vendor to correct. Once the field exists, it can drive an allergen filter, which neither the app nor the web shop currently offers.

- **Utilitarian grounding.** The third option costs vendors one tap, so it should not deter surplus listings and keeps the waste-reduction benefit. Clear statements reduce the expected harm to customers with allergies.
- **Kantian grounding.** Even when a vendor provides nothing, customers are told so, rather than having to infer it from silence. That respects their ability to make an informed choice, and it does not depend on whether the overall outcome improves.
- **Mystery bags.** A store-level “May contain” line covering the allergens a bakery typically uses gives customers honest information when the exact contents are unknown.

## Appendix Table B1. Allergen Statements by Store (web shop, 12 November 2026)

| Store | Type | Listings | With allergen statement | Notes |
|---|---|---:|---:|---|
| Sunset Terrace, Sunway Resort Hotel | Hotel restaurant | 32 | 20 | Set meals only; none on 12 buffets (4 for children) |
| CitraRasa @ Dorsett Putrajaya | Hotel restaurant | 20 | 0 | 5 children’s listings; 1 surprise bento |
| Palms Café, Palm Garden Hotel | Hotel café | 23 | 0 | Some list ingredients (e.g. prawn, egg, cheese); 3 children’s listings |
| Cafe Mint, Cosmo Hotel KL | Hotel café | 5 | 0 | |
| Dorsett Kuala Lumpur | Hotel restaurant | 6 | 0 | 1 children’s listing; 1 surprise pastry bag |
| Miss Shortcakes | Bakery | 22 | 0 | 1 mystery item |
| fivetrees.kl | Café | 10 | 0 | 1 mystery bag |
| El Ocho – KLGCC | Café (sells Gula Cakery bags) | 1 | 0 | Mystery bag |
| Gula Cakery (4 outlets) | Bakery | 4 | 0 | All mystery bags |
| YAFA Restaurant | Restaurant | 2 | 0 | |
| FORUS Farmers Market & Cafe | Grocer | 31 | 0 | Mostly raw produce, rice and coffee |
| Terazza Brasserie, Dorsett Grand Subang | Hotel restaurant | 2 | 0 | |
| Hogan Bakery, Cheras Leisure Mall | Bakery | 6 | 0 | All surprise or mystery items |
| Dorsett Hartamas Kuala Lumpur | Hotel restaurant | 2 | 0 | Breakfast includes a children’s menu |
| Krem Tarik, Kota Damansara | Ice-cream shop | 12 | 12 | “Contains dairy” on all; one “may contain nuts”; one “diary” |
| **Total** | | **178** | **32** | |
