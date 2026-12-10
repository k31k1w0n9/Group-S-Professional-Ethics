# ReMeal: Ethical Issues in a Surplus Food App

COMP3041 Professional Ethics in Computing · Group S · Part 2 Report

## Group Members

| Name | Student ID |
|---|---:|
| Wong Chuek Kei | 20602511 |
| Chai Chok Yuen | 20720830 |
| Tham Wing Lok | 20611657 |
| Moiz Israr Malik | 20705922 |
| Xinzhu Yang | 20700664 |

## Report Map

| Section | File |
|---|---|
| 1–3 Introduction, system overview and method | This README |
| 4.1 Privacy and personal data | [part2/privacy.md](part2/privacy.md) |
| 4.2 Refunds and cancellations | [part2/refunds.md](part2/refunds.md) |
| 4.3 Food descriptions and photos | [part2/descriptions-and-photos.md](part2/descriptions-and-photos.md) |
| 4.4 Allergens and food safety | [part2/allergens.md](part2/allergens.md) |
| 5 Ethical analysis: SE Code limits, similar systems, stakeholders and theories | [part2/ethical-analysis.md](part2/ethical-analysis.md) |
| 6 Recommendations | [part2/recommendations.md](part2/recommendations.md) |
| 7 Critical reflection and conclusion; references | This README |
| Appendices | [Screenshot evidence](appendix/screenshot-evidence.md) · [Privacy test log and PDPA comparison](part2/privacy-test-log.md) · [Allergen survey by store (Table B1)](part2/allergens.md#appendix-table-b1-allergen-statements-by-store-web-shop-12-november-2026) |
| Part 1 report (preliminary investigation) | [part1-report.md](part1-report.md) |

## 1. Introduction

ReMeal aims to reduce food waste and lower meal costs. We examine whether that worthwhile aim can coexist with design choices and policies that leave customers poorly informed. Our Part 1 report identified four concerns from documents and a short walkthrough: privacy and consent, refunds and cancellations, food descriptions and photos, and allergen information. Part 2 tests those concerns against the app and web shop, widens the evidence, and analyses each issue using the IEEE-CS/ACM Software Engineering Code of Ethics (IEEE-CS/ACM Joint Task Force, 1999), utilitarianism (Mill, 1863) and Kantian deontology (Kant, 1785/1998).

In response to the Part 1 feedback, we separate providing a location from granting device location access, report ReMeal's own operational reason for its cancellation rule, compare ReMeal with similar services and research, and identify stakeholders across all four issues.

## 2. System Overview

ReMeal Sdn. Bhd.'s Malaysian app connects surplus-food vendors, such as hotels, cafés and bakeries, with customers, who buy discounted meals and "mystery bags" for collection, dine-in or delivery, depending on the vendor (ReMeal, n.d.-a). Its audience is customers around Kuala Lumpur looking for cheaper meals, and vendors who would otherwise discard unsold food; in December 2024 it had 16 active stores and 1,800 sign-ups (Kasinathan, 2024). It is a small local example of the app-based surplus-food marketplaces, such as Too Good To Go, that use software to turn food waste into sales. We chose it because it can be tested hands-on and we found no academic study of its ethics. Its model raises its own questions: stock changes daily, so customers rely heavily on listings, and responsibility is shared between the platform and independent vendors.

## 3. Method

| Issue | Part 2 evidence | Dates |
|---|---|---|
| Privacy | Privacy Notice and Terms re-read; four tests on the Android app (v1.1.19, emulator) and the web shop; PDPA comparison | 12, 15 and 16 November 2026 (web-shop screenshots recaptured 26 November 2026) |
| Refunds | Terms and seller guides; Part 1 checkout screens; written response from ReMeal Customer Support; Too Good To Go's terms | 3 November and 5 December 2026 |
| Descriptions and photos | 20 listings, each description compared with its photo | 26–28 November and 4 December 2026 |
| Allergens | Allergen wording of all 178 listings at 18 stores on the web shop; category and search tests | 12 and 29 November 2026 |

Each issue section applies specific SE Code clauses with a verdict, then covers the stakeholders affected and a critical reflection.

We did not complete or cancel any orders, since a cancelled paid order costs vendors food and money, and we used one test account without identity or payment details. We could not inspect ReMeal's backend, so our findings describe what customers can see.

## 4. Findings and SE Code Analysis

- [4.1 Privacy and personal data](part2/privacy.md)
- [4.2 Refunds and cancellations](part2/refunds.md)
- [4.3 Food descriptions and photos](part2/descriptions-and-photos.md)
- [4.4 Allergens and food safety](part2/allergens.md)

## 5. Ethical Analysis

[Why the Code is not enough, similar systems, stakeholders (Table 5.1), the shared dilemma and both theories](part2/ethical-analysis.md)

## 6. Recommendations

[Recommendations for the four issues](part2/recommendations.md)

## 7. Critical Reflection and Conclusion

Applying the SE Code first showed us where ReMeal falls short, but not what to do about it. Clause 1.03 itself pulls two ways for allergens, between safe software and the environmental benefit of rescuing more food, and the Code gives no rule for when a cancellation limit must be shown or whether a privacy choice should start on or off. The theories filled that gap but did not always agree. On allergens they reached the same answer for different reasons; on refunds, utilitarianism accepts ReMeal's restriction because it reduces waste, while Kantian ethics accepts it only if customers know the rule before paying. This conflict changed our view of the problem: the restriction is reasonable, and the ethical failure lies in how it is communicated. It also changed our view of professional responsibility. Most decisions we criticise belong to management, so an engineer's duty under clauses 1.04 and 2.07 is to raise these concerns and design screens that make the trade-offs visible, not to settle them alone.

ReMeal does several things well: guest browsing, working without device location, dated bilingual documents and a cancellation rule with a genuine purpose. Its weaknesses lie in what customers see when they decide. We found no evidence of deliberate deception or misuse of data, but a beneficial purpose does not by itself make a system's design fair.

## References

- Al Rezan, M. I., Hosain, M. M., & Karim, M. E. (2025). User acceptance of terms & conditions and privacy policy: A legal analysis of the position of food delivery mobile apps in the Malaysian context. *UUM Journal of Legal Studies, 16*(1), 130–149. https://doi.org/10.32890/uumjls2025.16.1.8
- Consumer Protection (Electronic Trade Transaction) Regulations 2024 (Malaysia), P.U. (A) 449. https://repositori.kpdn.gov.my/bitstream/123456789/5299/1/PERATURAN%20URUSNIAGA%20PERDAGANGAN%20DALAM%20ELEKTRONIK%202024.pdf
- Food Regulations 1985 (Malaysia), P.U. (A) 437/85. [Ministry of Health Malaysia](https://hq.moh.gov.my/fsq/peraturanperaturan-makanan-1985)
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Kant, I. (1998). *Groundwork of the metaphysics of morals* (M. Gregor, Trans.). Cambridge University Press. (Original work published 1785)
- Kasinathan, S. (2024, December 2). Learning from “failed” biz models, these M’sians are tackling a persistent F&B pain point. *Vulcan Post*. https://vulcanpost.com/876339/remeal-malaysia-startup-food-surplus-app-reduce-waste/
- Koidis, T., Jia, W., Stoikidou, T., Walker, M., & Gowland, M. H. (2024). *Food allergy awareness champions: Improving food safety standards in online food procurement for people with food hypersensitivities*. Food Standards Agency. https://doi.org/10.46756/sci.fsa.zzx336
- Mill, J. S. (1863). *Utilitarianism*. Parker, Son, and Bourn.
- Obar, J. A., & Oeldorf-Hirsch, A. (2020). The biggest lie on the internet: Ignoring the privacy policies and terms of service policies of social networking services. *Information, Communication & Society, 23*(1), 128–147. https://doi.org/10.1080/1369118X.2018.1486870
- Personal Data Protection Act 2010 (Malaysia), Act 709 (Reprint as at 15 September 2026). https://www.pdp.gov.my/wp-content/uploads/2026/10/Akta-709-cetakan-semula-2026-BI.pdf
- Personal Data Protection (Amendment) Act 2024: Appointment of Date of Coming into Operation, P.U. (B) 522 (Malaysia). https://www.pdp.gov.my/wp-content/uploads/2024/12/PENETAPAN-TARIKH-PERMULAAN-KUAT-KUASA.pdf
- Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727. https://www.pdp.gov.my/wp-content/uploads/2024/11/Act-A1727.pdf
- Personal Data Protection Regulations 2013 (Malaysia), P.U. (A) 335. https://www.pdp.gov.my/wp-content/uploads/2024/06/PERATURAN-PERLINDUGAN-DATA-PERIBADI-2013.pdf
- ReMeal. (2024a). *Privacy Notice*. Last updated 9 June 2024. https://remeal.app/privacy-policy
- ReMeal. (2024b). *Terms and Conditions*. Last updated 21 May 2024. https://remeal.app/terms-and-conditions
- ReMeal. (n.d.-a). *ReMeal*. https://remeal.app/
- ReMeal. (n.d.-b). *Making your first sale*. https://remeal.app/guides/making-your-first-sale
- ReMeal. (n.d.-c). *Refunds and payouts*. https://remeal.app/guides/refunds-and-payouts
- ReMeal. (n.d.-d). *Stores* [Web shop store and listing pages]. Retrieved 12 November 2026, from https://remeal.app/shop/stores
- ReMeal. (n.d.-e). *Listing your Products* [Seller guide]. https://remeal.app/guides/listing-your-products
- Soon, J. M. (2018). Food allergen labelling: “May contain” evidence from Malaysia. *Food Research International, 108*, 455–464. https://doi.org/10.1016/j.foodres.2018.03.068
- Tan, A. L., Trupp, A., & Tan, J. X. (2023). Dining out safely with food allergies: A comparative perspective from restaurant managers and servers in Malaysia. *International Food Research Journal, 30*(3), 750–763. https://doi.org/10.47836/ifrj.30.3.17
- Too Good To Go. (2024). *User terms*. https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app
- Yang, L., & Yu, M. (2026). Too Good To Go: Combating food waste with surprise clearance. *Management Science, 72*(3), 2307–2325. https://doi.org/10.1287/mnsc.2023.03001
