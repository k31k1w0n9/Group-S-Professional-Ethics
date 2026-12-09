# Part 2 — Allergens and Food Safety

[Back to the report](../README.md) · [Part 1 allergen findings](../issues/food-listings-and-allergens.md#54-allergen-and-food-safety-information)

## New Evidence: Allergen Survey of All Public Listings

Part 1 reviewed four listings from two stores. To test whether its gaps are typical, on 12 November 2026 we recorded the allergen wording of every listing, sold-out items included, at all 18 stores on ReMeal’s public web shop, with the location set to Kuala Lumpur (ReMeal, n.d.-e; Appendix, Table B1). The Android app shows the same free-text descriptions, with no allergen field on the listing sheet ([e07](../appendix/screenshots/part2-privacy/e07-listing.png)).

**Table A1.** Allergen information across 178 listings

| Measure | Result |
|---|---|
| Listings with any allergen statement | 32 of 178 (18%), from 2 of 18 stores |
| Stores with no allergen statement on any listing | 16 of 18 |
| Mystery or surprise items with no allergen statement | 15 of 15 (bakery bags, cakes, bento) |
| Listings sold specifically for children with no allergen statement | 13 of 13 |
| Allergen statements with an unclear or contradictory meaning | 2 of 32 |

Excluding one grocer’s 31 items (raw produce, rice and coffee), the share is 32 of 147 (22%). The 20 listings recorded for the descriptions section between 26 November and 4 December 2026, several from stores outside our survey, show the same pattern: only two name allergens, both from Linkway Cafe, which shares Sunset Terrace’s hotel (Descriptions section, [Table D1](descriptions-and-photos.md#new-evidence-observed-food-listings)).

Allergen information is free text inside each description, so its format depends on the vendor. Sunset Terrace’s newer set meals separate “Contains” from “May contain” and warn of cross-contamination; its earlier menus do not say which applies. Two notes are unclear: “Shelfish,Dairy,Nuts,Gluten free” could mean the dish is free of all four or only of gluten, and another lists “shellfish (razor clam)” and then “no shellfish, fish, egg as ingredients”. Krem Tarik uses one consistent line, “Contains dairy”, once misspelt “diary”.

Customers also cannot filter by allergen. On 29 November 2026 the web shop offered only course-type categories (Mystery Bags, Dine-In, Meals, Desserts and others) and a search box, and the app’s home screen is the same ([e06](../appendix/screenshots/part2-privacy/e06-home-default-location.png)). Search matches titles, not descriptions: “waffle” found 10 items, but “dairy”, “gluten” and “allergen” found none, although 12 Krem Tarik listings say “Contains dairy” ([a01](../appendix/screenshots/part2-allergens/a01-web-shop-categories.jpg)–[a05](../appendix/screenshots/part2-allergens/a05-listing-contains-dairy.png)).

Checkout adds no allergen warning ([Fig. A20](../appendix/screenshots/20-checkout-bottom.png)). The only place to mention an allergy is a free-text “Notes to Seller” box, and the Terms do not require a refund if such notes are not followed (ReMeal, 2024b, § 5.2). The out-of-stock option also defaults to “Replace with alternative if available”, so a customer may receive an item whose description they never read.

## SE Code Analysis

### Clause 1.04 — Disclose potential dangers: partly meets

**Claim.** ReMeal discloses the general allergen risk, but not where customers decide what to buy.
**Evidence.** The Terms say food is not guaranteed allergen-free and tell customers to contact the vendor (ReMeal, 2024b, § 5.3). Yet 146 of 178 listings carry no allergen statement, and checkout repeats no warning.
**Reasoning.** Clause 1.04 asks engineers to disclose potential dangers associated with software or related documents to appropriate persons (IEEE-CS/ACM Joint Task Force, 1999). A warning placed only in the Terms reaches few users, since most people skip such documents (Obar & Oeldorf-Hirsch, 2020).
**Counterpoint.** The danger comes from the food, not the software. However, listing pages are the documents customers rely on, so a warning there falls within the clause.

### Clause 1.03 — Approve only safe software: partly meets

**Claim.** The listing design leaves safety information entirely to vendors’ free text.
**Evidence.** Formats vary, two notes are contradictory and misspellings appear, although Sunset Terrace shows that clear “Contains / May contain” statements are feasible.
**Reasoning.** Clause 1.03 asks for a well-founded belief that software is safe. A form that publishes “Shelfish,Dairy,Nuts,Gluten free” without a structured field or a prompt to check it gives no such belief about allergen information.
**Counterpoint.** Even a perfect field depends on vendors’ knowledge and food handling, which ReMeal cannot verify (Tan et al., 2023). The platform can improve how information is collected, not guarantee its accuracy.

### Clause 1.07 — Consider factors that reduce access: diverges

**Claim.** Customers with food allergies get little of ReMeal’s benefit.
**Evidence.** Sixteen of 18 stores give no allergen information, nor do any of the 15 mystery items or 13 children’s listings. There is no allergen filter, and search ignores the statements that exist.
**Reasoning.** Clause 1.07 asks engineers to consider factors that can diminish access to the benefits of software. Food hypersensitivity is one: an allergic customer must open listings one by one, and mystery items are the least usable.
**Counterpoint.** Mystery items are uncertain by design, and customers can ask vendors. That shifts the burden to each customer, however, and we did not test how vendors answer, so the cost of asking is unmeasured.

## Stakeholders Affected

**Table A2.** Stakeholders affected by allergen disclosure practices

| Stakeholder | Feature or practice | Effect | Evidence |
|---|---|---|---|
| Customers with food allergies (direct) | Free-text allergen notes; the Terms tell customers to ask vendors | Must check with each vendor before ordering, or avoid most listings | 146 of 178 listings with no statement; ReMeal (2024b, § 5.3) |
| Children and others who eat food someone else bought (indirect) | Children’s and mystery listings without allergen information | Exposed to risk without seeing the listing themselves | 13 of 13 children’s listings, 15 of 15 mystery items |
| Vendors and kitchen staff (business partners, workers) | Vendors write all allergen information; ReMeal disclaims its accuracy | Carry the disclosure burden and answer allergen questions | ReMeal (2024b, § 9.3); varied formats; staff knowledge gaps (Tan et al., 2023) |
| ReMeal and its developers (operator) | Listing form with no structured allergen field | Control how allergen information is collected and shown | Formats vary by vendor; contradictory notes are published |
| Regulators (indirect) | Food-labelling rules written for packaged food | Unclear oversight of allergen information in app listings | Food Regulations 1985; Soon (2018) |

## Recommendation

We recommend requiring every listing to carry one structured allergen choice (“Contains”, “May contain” or “Allergen information not provided”), which could also drive an allergen filter (see Recommendations).

## Critical Reflection

Part 1 looked at four listings; the full survey shows the gap is platform-wide, not limited to a few stores. The survey is a snapshot of the web shop on one day, and we did not ask vendors how they answer allergen questions, so the burden on customers is inferred rather than measured.

## References

- Food Regulations 1985 (Malaysia), P.U. (A) 437/85. [Ministry of Health Malaysia](https://hq.moh.gov.my/fsq/peraturanperaturan-makanan-1985)
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Obar, J. A., & Oeldorf-Hirsch, A. (2020). The biggest lie on the internet: Ignoring the privacy policies and terms of service policies of social networking services. *Information, Communication & Society, 23*(1), 128–147. https://doi.org/10.1080/1369118X.2018.1486870
- ReMeal. (n.d.-e). *Stores* [Web shop store and listing pages]. Retrieved 12 November 2026, from https://remeal.app/shop/stores
- ReMeal. (2024b). *Terms and Conditions*. Last updated 21 May 2024. https://remeal.app/terms-and-conditions
- Soon, J. M. (2018). Food allergen labelling: “May contain” evidence from Malaysia. *Food Research International, 108*, 455–464. https://doi.org/10.1016/j.foodres.2018.03.068
- Tan, A. L., Trupp, A., & Tan, J. X. (2023). Dining out safely with food allergies: A comparative perspective from restaurant managers and servers in Malaysia. *International Food Research Journal, 30*(3), 750–763. https://doi.org/10.47836/ifrj.30.3.17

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
