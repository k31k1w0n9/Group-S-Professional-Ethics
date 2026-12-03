# Part 2: Privacy and Personal Data

[Report](../README.md) · [Part 1 privacy section](../issues/privacy.md) · [Evidence plan and test results](privacy-evidence-plan.md)

## SE Code Analysis: Privacy

We re-read ReMeal’s Privacy Notice and Terms on 12 November 2026, tested the web shop on 15 November and the Android app (version 1.1.19) on 16 November. Screenshots (app [e01](../appendix/screenshots/part2-privacy/e01-launch.png)–[e24](../appendix/screenshots/part2-privacy/e24-profile.png) without e20; web shop [w01](../appendix/screenshots/part2-privacy/w01-shop-default-location.jpg)–[w05](../appendix/screenshots/part2-privacy/w05-notice-contact-section.jpg)) are in `appendix/screenshots/part2-privacy/`.

### Clauses 3.12 and 1.06: documents that match the software — does not meet

Clause 3.12 covers software “and related documents”, and clause 1.06 asks for fair, non-deceptive statements about software (IEEE-CS/ACM Joint Task Force, 1999). ReMeal’s documents misdescribe the app in both directions.

They understate it in three places. The Terms say an account is needed to use the Platform and never mention guests (ReMeal, 2024b, § 2.1), yet in the app a guest can browse and fill a cart, and is stopped only at checkout ([e07](../appendix/screenshots/part2-privacy/e07-listing.png)–[e10](../appendix/screenshots/part2-privacy/e10-guest-checkout.png)). The Terms say accounts are deleted by email (§ 2.2), yet the Profile screen has a “Delete Account” button ([e24](../appendix/screenshots/part2-privacy/e24-profile.png)). They also list a phone number for registration, which neither sign-up form requests ([e12](../appendix/screenshots/part2-privacy/e12-signup-form.png)–[e13](../appendix/screenshots/part2-privacy/e13-signup-form-lower.png)).

The Notice overstates it. It lists selfie images, device identifiers such as IMEI, emergency contacts and sharing with credit bureaus (ReMeal, 2024a, §§ 1.A–1.C, 3.C), none of which matched a feature we saw. We found no sign this is deliberate, so we treat it as inaccurate documentation, not deception.

### Clause 3.13: properly authorised data use — partly meets

Clause 3.13 requires data to be used only “in ways properly authorized”. ReMeal treats using the Platform as consent (ReMeal, 2024b, § 1.0). The app’s sign-up form has no tick box, only a line saying that creating an account means agreeing to both documents ([e13](../appendix/screenshots/part2-privacy/e13-signup-form-lower.png)). The web shop’s form has no consent wording ([w04](../appendix/screenshots/part2-privacy/w04-signup-form.jpg)), and the shop set analytics cookies before any choice was offered. The Personal Data Protection Regulations 2013 require consent sought alongside another matter to be “presented distinguishable in its appearance” (reg 3(2)), which one line covering both documents does not clearly do.

Marketing shows the weakness most clearly. In our test account, “Marketing Notifications” was already switched on when we first opened the settings ([e23](../appendix/screenshots/part2-privacy/e23-notification-settings-signed-in.png)). The PDPA requires consent for processing (Personal Data Protection Act 2010, s 6(1)) and requires a “clear and readily accessible means” to exercise choice (s 7(3)). A switch that starts on, inside the Account tab, treats silence as agreement.

Health data needs separate care. The Notice processes volunteered allergy details on “legitimate interests” (§ 1.D; Fig. A6), but section 40 allows sensitive data only on listed conditions, mainly explicit consent, and legitimate interests is not one of them. Because the Terms send customers to vendors for allergen information (§ 5.3), following that advice may put health data into chat.

### Clause 1.03: software that does not diminish privacy — largely meets

Part 1 noted that providing a location and granting device access are different; the tests show why this matters. The Terms only require customers to “provide your location” so that nearby vendors can be shown (ReMeal, 2024b, § 5.5). That can be an area chosen once on a map. Device access is different: Android’s permission lets the app read the phone’s GPS whenever it is in use, and because ReMeal requests precise location, the prompt pre-selected “Precise” ([e03](../appendix/screenshots/part2-privacy/e03-location-prompt.png)).

ReMeal treats device access as optional. After we refused it, the app opened at a default Kuala Lumpur address, “Set From Map” let us pick any area ([e04](../appendix/screenshots/part2-privacy/e04-after-deny.png)–[e06](../appendix/screenshots/part2-privacy/e06-home-default-location.png), [e19](../appendix/screenshots/part2-privacy/e19-set-from-map.png)), and the selector only said that location access gives “a greater experience” ([e18](../appendix/screenshots/part2-privacy/e18-location-selector.png)). Customers can therefore meet the Terms with far less data, which supports clause 1.03. The weaker point came next: the app asked for notifications straight after the refusal and kept a banner urging users to enable them ([e05](../appendix/screenshots/part2-privacy/e05-after-notif-deny.png)–[e06](../appendix/screenshots/part2-privacy/e06-home-default-location.png)).

### Comparison with similar apps

Al Rezan et al. (2025, pp. 137–141) assessed the terms and privacy policies of nine Malaysian food delivery apps, including Grab, Foodpanda and Lalamove. None offered separate approvals for different parts of the agreement, five described a right to withdraw consent, and three dated their documents. ReMeal shares the first weakness but does better on the other two: its Notice describes withdrawal (§ 8), and both documents are dated. That study examined documents only. Our tests show that ReMeal’s documents and app do not always match, so a document review alone can misjudge an app.

### Clause 6.06 and where the Code stops

Clause 6.06 asks engineers to obey the law, and on paper ReMeal may do so. Its Notice is bilingual as section 7(3) requires, although it gives only a general email address for its data protection officer, not the phone number that regulation 4 lists ([w05](../appendix/screenshots/part2-privacy/w05-notice-contact-section.jpg)). Withdrawal by email fits section 38, which allows withdrawal “by notice in writing”, and users can stop direct marketing under section 43.

This is where the Code is insufficient. Default-on marketing can be lawful and still treat silence as consent, and the Code does not say whether a privacy choice should start on or off. That decision also belongs to product managers rather than engineers. Section 6 weighs this choice using utilitarian and Kantian reasoning.

Across these clauses, we found no evidence that personal data was misused.

## Critical Reflection

Testing corrected our Part 1 view. Part 1 gave location the most attention, but the app already offers the choice we planned to recommend; the sign-up and marketing defaults proved weaker. Our privacy recommendation should move from location to consent defaults.

Our evidence has limits. We tested an emulator and a desktop browser, not a physical phone, and could not see what the app sends or stores. We did not press “Delete Account”, so deletion itself is untested. Our PDPA comparison sets ReMeal’s wording beside the Act; it is not a legal finding.

Our method had a cost. Testing the settings meant giving ReMeal a name and email, so the review handed data to the system it assessed. Because we went looking for problems, we also recorded what ReMeal does well: guest browsing, working without device location and a bilingual Notice.

## References

- Al Rezan, M. I., Hosain, M. M., & Karim, M. E. (2025). User acceptance of terms & conditions and privacy policy: A legal analysis of the position of food delivery mobile apps in the Malaysian context. *UUM Journal of Legal Studies, 16*(1), 130–149. https://doi.org/10.32890/uumjls2025.16.1.8
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Personal Data Protection Act 2010 (Malaysia), Act 709 (Reprint as at 15 September 2026). https://www.pdp.gov.my/wp-content/uploads/2026/10/Akta-709-cetakan-semula-2026-BI.pdf
- Personal Data Protection Regulations 2013 (Malaysia), P.U. (A) 335. https://www.pdp.gov.my/wp-content/uploads/2024/06/PERATURAN-PERLINDUGAN-DATA-PERIBADI-2013.pdf
- ReMeal. (2024a). *Privacy Notice*. Last updated 9 June 2024. https://remeal.app/privacy-policy
- ReMeal. (2024b). *Terms and Conditions*. Last updated 21 May 2024. https://remeal.app/terms-and-conditions
