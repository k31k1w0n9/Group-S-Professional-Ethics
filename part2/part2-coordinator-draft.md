# Part 2: Introduction and Ethical Analysis (DRAFT v2)

## Introduction

Part 1 raised concerns about ReMeal's privacy practices, refund terms, food descriptions and allergen information. Part 2 tests them first-hand. Between 12 November and 5 December 2026 we reviewed all 178 listings at 18 stores on the public web shop, recorded 20 listings in detail, tested the Android app (version 1.1.19) as a guest and a signed-in user, and asked ReMeal Customer Support about its cancellation policy. We bought no food and could not inspect what the app sends or stores, so our findings concern what customers can see.

The results are mixed. ReMeal allows guest browsing, works when device location is refused and publishes a dated Privacy Notice that describes withdrawing consent. However, marketing notifications were switched on in our test account, 146 of 178 listings carried no allergen statement, and the cancellation restriction was absent from the cart and checkout screens we captured. These are gaps to investigate, not evidence of misuse or harm.

## 6.1 Why the Code Is Not Enough

The IEEE-CS/ACM Software Engineering Code (IEEE-CS/ACM Joint Task Force, 1999) gave us useful questions, but it could not settle three findings. It does not say whether a privacy choice should start switched on or off, so default-on marketing can meet the law (clause 6.06) while treating silence as consent. It does not say when a cancellation restriction must be shown to customers. And clause 1.03 asks for software that is safe and does not harm the environment, yet these aims pull apart for allergens: a required allergen field supports safety but may deter small vendors from listing surplus food. The Code offers no way to weigh them, and the decision lies with management and vendors, not individual engineers. We therefore use two ethical theories where the Code is silent.

## 6.2 Similar Systems

Studies of comparable services point to similar problems. Al Rezan et al. (2025) found that none of nine Malaysian food delivery apps offered separate approvals for different parts of their agreements, a weakness ReMeal shares. Koidis et al. (2024) found that UK customers with food hypersensitivities rated the clarity and sufficiency of allergen information on ordering platforms slightly negatively. For refunds, Too Good To Go's published terms let customers cancel a reservation before collection is completed (Too Good To Go, 2024), whereas ReMeal restricts cancellation once a vendor accepts an order. These studies concern other services, so they show the issues are not unique to ReMeal but do not show that ReMeal has them.

## 6.3 Stakeholders

Direct stakeholders are customers, customers with food allergies, vendors and their kitchen staff, ReMeal's management and support staff, and its developers. Indirect stakeholders include children and others who eat food someone else bought, other customers when stock is reserved, payment providers, consumer-protection and food regulators, and the environment, since the app's purpose is to reduce food waste. Each issue file in Part 2 tabulates its own stakeholders.

## 6.4 The Shared Dilemma

Should ReMeal require every listing to carry a structured allergen choice ("Contains", "May contain" or "Allergen information not provided"), even though this adds work for vendors and might reduce the surplus food rescued?

Only 32 of 178 listings (18%) had any allergen statement, from 2 of 18 stores. None of the 15 mystery items and none of the 13 children's listings had one. Yet Sunset Terrace (20 statements) and Krem Tarik (12) show that disclosure is feasible, while the Terms tell customers to ask vendors (ReMeal, 2024b, § 5.3).

## 6.5 Utilitarianism

Utilitarianism judges an option by its overall consequences for everyone affected (Mill, 1863). ReMeal offers cheaper meals, vendor income and possible waste reduction, although its CO₂e figures are unverified. The costs are the risk of allergic reaction, which falls partly on children who did not place the order, and extra work for vendors.

A structured choice scores well. The "not provided" option costs a vendor one tap, so it should not deter listings, while clear statements reduce expected harm. For mystery bags, a store-level "May contain" line gives honest information without a full list. The weakness is that this reasoning depends on evidence we lack, such as how vendors would respond, so the conclusion is a prediction, not a finding.

## 6.6 Kantian Deontology

Kantian ethics asks whether people are treated as autonomous agents who can choose knowingly, not merely as sources of income or data (Kant, 1785/1998). Silence on allergens forces customers to guess, and the Terms shift the work of asking onto them. A Kantian view therefore supports the same requirement whatever its effect on the number of listings: even when a vendor provides nothing, saying so honestly respects the customer's ability to decide. The same test applies to privacy, where a marketing switch that starts on assumes agreement from inaction. The theory does not say how much information is enough, nor does it weigh the burden on vendors.

## 6.7 Comparing the Theories

Both theories support the same recommendation for different reasons. Utilitarianism supports it because it lowers expected harm at low cost, so the case would weaken if the requirement drove many vendors away. Kantian ethics supports it because honest disclosure is owed to customers, so it holds whatever the outcome.

The refund restriction shows the same split. ReMeal says vendors set food aside once an order is accepted, so limiting late cancellations reduces waste (ReMeal Customer Support, personal communication, 5 December 2026). A utilitarian may accept this, while a Kantian asks whether customers know the rule before they pay. Together the theories fill the Code's gaps: one weighs costs and benefits, the other tests whether customers can choose knowingly.

Our conclusions are limited. We bought no food and did not test how consistently ReMeal's processes work, so we cannot show that it has caused harm.

---

