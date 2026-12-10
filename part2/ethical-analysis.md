# Part 2 — Ethical Analysis

[Back to the report](../README.md)

## 5.1 Why the Code Is Not Enough

The SE Code (IEEE-CS/ACM Joint Task Force, 1999) could not settle three findings. It does not say whether a privacy choice should start switched on or off, so default-on marketing can meet the law (clause 6.06) while treating silence as consent. It does not say when a cancellation restriction must be shown to customers. And clause 1.03 asks for software that is safe and does not harm the environment, yet these aims pull apart for allergens: a required allergen field supports safety but may deter small vendors from listing surplus food. The Code offers no way to weigh them, and the decision lies with management and vendors rather than individual engineers, so we turn to two ethical theories.

## 5.2 Similar Systems

Al Rezan et al. (2025) found that none of nine Malaysian food delivery apps offered separate approvals for different parts of their agreements, a weakness ReMeal shares. Koidis et al. (2024) asked 36 UK customers with food hypersensitivities, who mostly ordered through Just Eat, Deliveroo or Uber Eats, to browse up to three online ordering platforms each; the ratings are reported overall, not per platform. They rated the clarity and sufficiency of allergen information as negative, at about −0.6 on a scale from −2 to +2. For refunds, Too Good To Go's published terms let customers cancel a reservation before collection is completed (Too Good To Go, 2024), whereas ReMeal restricts cancellation once a vendor accepts an order. Yang and Yu (2026) modelled Too Good To Go's surprise bags and found that they can improve vendor profitability and reduce retailer waste, but can also increase waste by consumers, so less food waste is not a guaranteed outcome. These studies cover other services and markets, so they show the issues are not unique to ReMeal, not that ReMeal has them.

## 5.3 Stakeholders

Table 5.1 combines the stakeholders from the four issue sections, from direct users to groups who never open the app, with evidence for each.

**Table 5.1.** Stakeholders affected by the four issues

| Stakeholder | Type | Issue(s) | How they are affected | Example from our evidence |
|---|---|---|---|---|
| Customers | Direct | Privacy, refunds, descriptions | Share personal and location data; may lose payment after vendor acceptance; rely on photos and descriptions | Location prompt pre-selected "Precise" (e03); Terms §§ 5.7–5.8; Listing 2 shows five or twelve pieces without saying which the photo shows |
| Customers with food allergies | Direct | Allergens | Must ask each vendor before ordering, or avoid most listings | 146 of 178 listings with no allergen statement; Terms § 5.3 |
| Children and others who eat food someone else bought | Indirect | Allergens, descriptions | At risk without seeing the listing themselves | 13 of 13 children's listings with no allergen statement; Listing 4 names ages 6–12 but not the dishes |
| Vendors | Business partner | Refunds, descriptions, allergens | Protected from late cancellations; write all listing and allergen information | Terms § 9.3; ReMeal Customer Support reply |
| Kitchen staff | Worker | Refunds, allergens | Lose preparation time if orders are cancelled; answer allergen questions | ReMeal (n.d.-b); Tan et al. (2023) |
| ReMeal management and support staff | Operating company | All four | Set the policies and handle refund requests | ReMeal (2024b); support reply (5 December 2026) |
| ReMeal's developers (in-house or contracted; not known to us) | Developers | All four | Build the checkout, order status, listing form and consent screens that management's policies are delivered through | Figs. A18–A20; no structured allergen field |
| Other customers | Indirect | Refunds | Less stock available while it is reserved | ReMeal (n.d.-b) |
| Payment service providers | Indirect | Refunds | Process payments and refunds | ReMeal (n.d.-c) |
| Regulators (consumer protection, personal data, food) | Indirect | All four | Oversee disclosure, data protection and food labelling | Consumer Protection (Electronic Trade Transaction) Regulations 2024; PDPA 2010; Food Regulations 1985 |
| The environment | Indirect | All four | Benefits if the app reduces food waste | ReMeal's stated purpose; CO₂e figures unverified |

## 5.4 The Shared Dilemma

Should ReMeal require every listing to carry a structured allergen choice ("Contains", "May contain" or "Allergen information not provided"), even though this adds work for vendors and might reduce the surplus food rescued?

Only 32 of 178 listings (18%) had any allergen statement, from 2 of 18 stores. None of the 15 mystery items and none of the 13 children's listings had one. Yet Sunset Terrace (20 statements) and Krem Tarik (12) show that disclosure is feasible, while the Terms tell customers to ask vendors (ReMeal, 2024b, § 5.3).

## 5.5 Utilitarianism

Utilitarianism judges an option by its overall consequences for everyone affected (Mill, 1863). ReMeal offers cheaper meals, vendor income and possible waste reduction, although its CO₂e figures are unverified. The costs fall unevenly: customers with allergies, and the children who did not place the order, carry the largest potential harm, while vendors carry the cost of compliance.

A structured choice scores well. The "not provided" option costs a vendor one tap, so it should not deter listings, while clear statements reduce expected harm. For mystery bags, a store-level "May contain" line gives honest information without a full list. This depends on how vendors would respond, which we have not measured, so it is a prediction rather than a finding.

## 5.6 Kantian Deontology

Kantian ethics asks whether people are treated as autonomous agents who can choose knowingly, not merely as sources of income or data (Kant, 1785/1998). Silence on allergens forces customers to guess, and the Terms shift the work of asking onto them. A Kantian view therefore supports the same requirement whatever its effect on the number of listings. Mystery bags show why: a line saying that contents vary and allergens are not provided respects the customer's ability to decide, while silence does not. The same test applies to privacy, where a marketing switch that starts on assumes agreement from inaction. The theory does not say how much information is enough, nor does it weigh the burden on vendors.

## 5.7 Comparing the Theories

Both theories support the same recommendation for different reasons. Utilitarianism supports it because it lowers expected harm at low cost, so the case would weaken if the requirement drove many vendors away. Kantian ethics supports it because honest disclosure is owed to customers, so it holds whatever the outcome.

The refund restriction shows the same split. ReMeal says vendors set food aside once an order is accepted, so limiting late cancellations reduces waste (ReMeal Customer Support, personal communication, 5 December 2026). A utilitarian may accept this, while a Kantian asks whether customers know the rule before they pay. Showing the cut-off before payment satisfies both: vendors stay protected from late cancellations, and customers can decide knowingly.

## References

- Al Rezan, M. I., Hosain, M. M., & Karim, M. E. (2025). User acceptance of terms & conditions and privacy policy: A legal analysis of the position of food delivery mobile apps in the Malaysian context. *UUM Journal of Legal Studies, 16*(1), 130–149. https://doi.org/10.32890/uumjls2025.16.1.8
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Kant, I. (1998). *Groundwork of the metaphysics of morals* (M. Gregor, Trans.). Cambridge University Press. (Original work published 1785)
- Koidis, T., Jia, W., Stoikidou, T., Walker, M., & Gowland, M. H. (2024). *Food allergy awareness champions: Improving food safety standards in online food procurement for people with food hypersensitivities*. Food Standards Agency. https://doi.org/10.46756/sci.fsa.zzx336
- Mill, J. S. (1863). *Utilitarianism*. Parker, Son, and Bourn.
- Too Good To Go. (2024). *User terms*. https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app
- Yang, L., & Yu, M. (2026). Too Good To Go: Combating food waste with surprise clearance. *Management Science, 72*(3), 2307–2325. https://doi.org/10.1287/mnsc.2023.03001

Also cited here and listed in the report's main reference list: Consumer Protection (Electronic Trade Transaction) Regulations 2024; Food Regulations 1985; Personal Data Protection Act 2010; ReMeal (2024b, n.d.-b, n.d.-c); Tan et al. (2023).
