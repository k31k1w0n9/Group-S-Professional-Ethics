# Part 2 — Privacy and Personal Data

[Back to the report](../README.md) · [Part 1 privacy findings](../issues/privacy.md) · [Privacy test log](privacy-test-log.md)

## New Evidence: App, Web Shop and Policy Review

We re-read ReMeal’s Privacy Notice and Terms on 12 November 2026, tested the web shop on 15 November 2026 and tested the Android app (version 1.1.19) on 16 November 2026. Screenshots (app [e01](../appendix/screenshots/part2-privacy/e01-launch.png)–[e24](../appendix/screenshots/part2-privacy/e24-profile.png) without e20; web shop [w01](../appendix/screenshots/part2-privacy/w01-shop-default-location.jpg)–[w05](../appendix/screenshots/part2-privacy/w05-notice-contact-section.jpg)) are in `appendix/screenshots/part2-privacy/` and detailed in the [privacy test log](privacy-test-log.md).

## SE Code Analysis

### Clauses 3.12 and 1.06 — Documents that match the software: does not meet

Clause 3.12 covers software “and related documents”, and clause 1.06 asks for fair, non-deceptive statements about software (IEEE-CS/ACM Joint Task Force, 1999). ReMeal’s documents misdescribe the app in both directions (Table P1).

**Table P1.** What the documents say and what we saw

| Document says | What we saw | Direction |
|---|---|---|
| An account is needed to use the Platform; guests are not mentioned (ReMeal, 2024b, § 2.1) | Guests can browse and fill a cart, and are stopped only at checkout ([e07](../appendix/screenshots/part2-privacy/e07-listing.png)–[e10](../appendix/screenshots/part2-privacy/e10-guest-checkout.png)) | Understates |
| Accounts are deleted by email (§ 2.2) | The Profile screen has a “Delete Account” button ([e24](../appendix/screenshots/part2-privacy/e24-profile.png)) | Understates |
| A phone number is collected at registration | Neither sign-up form asks for one ([e12](../appendix/screenshots/part2-privacy/e12-signup-form.png)–[e13](../appendix/screenshots/part2-privacy/e13-signup-form-lower.png), [w04](../appendix/screenshots/part2-privacy/w04-signup-form.jpg)) | Overstates |
| Selfie images, device identifiers such as IMEI, emergency contacts, sharing with credit bureaus (ReMeal, 2024a, §§ 1.A–1.C, 3.C) | No feature we saw uses them | Overstates |

We found no sign this is deliberate, so we treat it as inaccurate documentation, not deception.

### Clause 3.13 — Properly authorised data use: partly meets

Clause 3.13 requires data to be used only “in ways properly authorized”. ReMeal treats using the Platform as consent (ReMeal, 2024b, § 1.0). The app’s sign-up form has no tick box, only a line saying that creating an account means agreeing to both documents ([e13](../appendix/screenshots/part2-privacy/e13-signup-form-lower.png)); the web shop’s form has no consent wording at all ([w04](../appendix/screenshots/part2-privacy/w04-signup-form.jpg)), and the shop set analytics cookies before any choice was offered. Regulation 3(2) of the Personal Data Protection Regulations 2013 requires consent sought alongside another matter to be “presented distinguishable in its appearance”, which one line covering both documents does not clearly do.

Marketing shows the weakness most clearly. In our test account, “Marketing Notifications” was already on when we first opened the settings ([e23](../appendix/screenshots/part2-privacy/e23-notification-settings-signed-in.png)). The PDPA requires consent (Personal Data Protection Act 2010, s 6(1)) and a “clear and readily accessible means” to exercise choice (s 7(3)). A switch that starts on treats silence as agreement.

Health data needs separate care. The Notice processes volunteered allergy details on “legitimate interests” (§ 1.D), but section 40 allows sensitive data only on listed conditions, mainly explicit consent. Because the Terms send customers to vendors for allergen information (§ 5.3), following that advice may put health data into chat.

### Clause 1.03 — Software that does not diminish privacy: largely meets

The Terms only require customers to “provide your location” so nearby vendors can be shown (ReMeal, 2024b, § 5.5). That can be an area picked once on a map; device access instead lets the app read the phone’s GPS whenever it is in use, and the prompt pre-selected “Precise” ([e03](../appendix/screenshots/part2-privacy/e03-location-prompt.png)). ReMeal treats device access as optional: after we refused it, the app opened at a default Kuala Lumpur address and “Set From Map” let us choose any area ([e04](../appendix/screenshots/part2-privacy/e04-after-deny.png)–[e06](../appendix/screenshots/part2-privacy/e06-home-default-location.png), [e19](../appendix/screenshots/part2-privacy/e19-set-from-map.png)). Customers can therefore meet the Terms with far less data. The weaker point came next: the app asked for notifications straight after the refusal and kept a banner urging users to enable them ([e05](../appendix/screenshots/part2-privacy/e05-after-notif-deny.png)–[e06](../appendix/screenshots/part2-privacy/e06-home-default-location.png)).

### Comparison with similar apps

Al Rezan et al. (2025, pp. 137–141) assessed the terms and privacy policies of nine Malaysian food delivery apps, including Grab and Foodpanda. None offered separate approvals, five described a right to withdraw consent, and three dated their documents. ReMeal shares the first weakness but describes withdrawal (§ 8) and dates both documents. That study examined documents only; our tests show a document review alone can misjudge an app.

### Clause 6.06 — Obey the law (and where the Code stops)

On paper ReMeal may obey the law, as clause 6.06 asks. Its Notice is bilingual, withdrawal by email fits section 38, and users can stop direct marketing under section 43; it gives only an email for its data protection officer, not the phone number regulation 4 lists ([w05](../appendix/screenshots/part2-privacy/w05-notice-contact-section.jpg)). Default-on marketing can still be lawful and treat silence as consent, and the Code does not say whether a privacy choice should start on or off (see Section 6). We found no evidence that personal data was misused.

## Stakeholders Affected

**Table P2.** Stakeholders affected by privacy practices

| Stakeholder | How the privacy issue affects them | Example from our evidence |
|---|---|---|
| Customers who sign up | Agree to both documents in one step and receive marketing unless they find the switch | Marketing on by default ([e23](../appendix/screenshots/part2-privacy/e23-notification-settings-signed-in.png)) |
| Customers with allergies | May share health data in chat on a weak legal basis | Terms § 5.3 sends them to vendors; Notice § 1.D cites legitimate interests |
| Guests | Can use most of the app without an account, but the Terms do not say so | Guest cart ([e10](../appendix/screenshots/part2-privacy/e10-guest-checkout.png)) |
| Vendors | Receive customer messages that may contain health details | Chat route in Terms § 5.3 |
| ReMeal’s engineers and product managers | Write the documents and choose the defaults | Notice lists features the app does not have (Table P1) |
| Personal Data Protection Commissioner | Relies on accurate notices to judge compliance | Missing DPO phone number ([w05](../appendix/screenshots/part2-privacy/w05-notice-contact-section.jpg)) |

## Critical Reflection

Testing corrected our Part 1 view. Part 1 focused on location, but the app already offers the choice we planned to recommend; the sign-up and marketing defaults proved weaker, so our recommendation moves to consent defaults.

Our evidence has limits. We tested an emulator and a desktop browser, could not see what the app sends or stores, and did not press “Delete Account”. Our PDPA comparison is not a legal finding. Testing also meant giving ReMeal a name and email, so the review handed data to the system it assessed; because we went looking for problems, we also recorded what ReMeal does well.

## References

- Al Rezan, M. I., Hosain, M. M., & Karim, M. E. (2025). User acceptance of terms & conditions and privacy policy: A legal analysis of the position of food delivery mobile apps in the Malaysian context. *UUM Journal of Legal Studies, 16*(1), 130–149. https://doi.org/10.32890/uumjls2025.16.1.8
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Personal Data Protection Act 2010 (Malaysia), Act 709 (Reprint as at 15 September 2026). https://www.pdp.gov.my/wp-content/uploads/2026/10/Akta-709-cetakan-semula-2026-BI.pdf
- Personal Data Protection Regulations 2013 (Malaysia), P.U. (A) 335. https://www.pdp.gov.my/wp-content/uploads/2024/06/PERATURAN-PERLINDUGAN-DATA-PERIBADI-2013.pdf
- ReMeal. (2024a). *Privacy Notice*. Last updated 9 June 2024. https://remeal.app/privacy-policy
- ReMeal. (2024b). *Terms and Conditions*. Last updated 21 May 2024. https://remeal.app/terms-and-conditions
