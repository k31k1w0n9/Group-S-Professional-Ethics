# Part 2: Introduction and Ethical Analysis (DRAFT)

## Introduction

Part 1 raised concerns about ReMeal's privacy practices, refund terms, food descriptions and allergen information. In Part 2 we tested these concerns. We ran the Android app (version 1.1.19) on an emulator on 16 November 2026 and the web shop on 15 November, and on 12 November we reviewed all 178 listings at 18 stores on the public web shop. We bought no food and could not inspect what the app sends or stores, so our findings concern what customers can see.

The results are mixed. ReMeal allows guest browsing, works when location is refused and publishes a bilingual Privacy Notice. However, marketing notifications were already switched on in our test account, 146 of 178 listings carried no allergen statement, and the cancellation restriction was absent from the cart and checkout screens we captured. These are gaps to investigate, not evidence of misuse or harm.

## 6.1 Why the Code Is Not Enough

The IEEE-CS/ACM Software Engineering Code (IEEE-CS/ACM Joint Task Force, 1999) gave us useful questions, but it could not settle three of our findings.

First, it does not say whether a privacy choice should start switched on or off. Default-on marketing may comply with the law (clause 6.06) while still treating silence as consent, and the decision belongs to product managers rather than individual engineers.

Second, clause 1.03 asks for software that is safe and does not harm the environment, yet these aims pull apart for allergens. A required allergen field supports safety, but it may deter small vendors from listing surplus food, which works against waste reduction. The Code gives no way to weigh the two, and ReMeal cannot verify vendors' food handling or knowledge (Tan et al., 2023).

Third, the Code does not say when a cancellation restriction must be shown to customers, or how clearly vendor acceptance must be communicated.

Because the Code names principles without ranking them, we use two ethical theories to evaluate options where it is silent.

## 6.2 The Shared Dilemma

Should ReMeal require every listing to carry a structured allergen choice ("Contains", "May contain" or "Allergen information not provided"), even though this adds work for small vendors and might reduce the surplus food rescued?

Our evidence supports the dilemma. Only 32 of 178 listings (18%) had any allergen statement, from 2 of 18 stores. None of the 15 mystery items and none of the 13 children's listings had one. Yet Sunset Terrace (20 statements) and Krem Tarik (12) show that disclosure is feasible. The Terms tell customers to ask vendors (ReMeal, 2024b, § 5.3).

## 6.3 Utilitarianism

Utilitarianism judges an option by its overall consequences (Mill, 1863). The benefits of ReMeal are cheaper meals, vendor income and possible waste reduction, although its displayed CO₂e figures are unverified. The costs are the risk of allergic reaction, which falls partly on children who eat food someone else bought, and the extra work placed on vendors.

Requiring a structured choice scores well on this test. The "not provided" option costs a vendor one tap, so it should not deter listings, while clear statements reduce the chance that an allergic customer buys unsafe food. For mystery bags, whose contents change daily, a store-level "May contain" line gives honest information without a full list.

The weakness is that utilitarian reasoning depends on evidence we lack. We have not measured how vendors would respond or how large the benefit is, so this conclusion is a prediction, not a finding.

## 6.4 Kantian Deontology

Kantian ethics asks whether people are treated as autonomous agents who can choose knowingly, not merely as sources of income or data (Kant, 1785/1998). Silence on allergens forces customers to guess, and the Terms shift the work of asking to each customer. The people at risk may not even be the buyers.

A Kantian view therefore supports the same requirement, and it does so whatever the effect on the number of listings. Even when a vendor provides nothing, saying so honestly respects the customer's ability to decide. The same test applies to privacy: a marketing switch that starts on assumes agreement from inaction, which does not respect consent.

This theory has limits too. It does not say how much information is enough, and it does not weigh the burden on vendors.

## 6.5 Comparing the Theories

Both theories support the same recommendation but for different reasons. Utilitarianism supports it because it reduces expected harm at low cost, so the case would weaken if the requirement drove many vendors away and reduced food rescued. Kantian ethics supports it because honest disclosure is owed to customers, so it holds whatever the outcome.

This difference matters most for mystery bags and for small vendors. A utilitarian might accept a lighter rule if the evidence showed heavy costs, while a Kantian would still require an honest statement that information is missing. Taken together, the theories fill the gaps the Code leaves: utilitarianism assesses costs and benefits, and Kantian ethics tests whether customers can choose knowingly.

Our conclusions are limited. We reviewed the web shop, bought no food and did not test vendor responses to allergen questions, so we cannot show that ReMeal has caused harm.

---

**Notes for the coordinator (delete before submitting)**
- [ ] Add Part 1 feedback response here: ___
- [ ] Add refund review findings once the shared review sample is coded: ___
- [ ] Confirm the dilemma wording with Person 5.
- [ ] Check every number against `part2/allergens.md` and `part2/privacy.md`.
- [ ] Confirm the Kant and Mill citations match your reference list.
