# Part 2: Refunds and Cancellations

[Back to the report](../README.md) · [Part 1 refunds](../issues/refunds.md) · [Screenshot evidence](../appendix/screenshot-evidence.md)

## Existing Evidence

ReMeal allows customers to request cancellation through in-app support before vendor acceptance. Customer-requested cancellations after acceptance are not eligible for a refund (ReMeal, 2024b, §§ 5.7–5.8).

During the Part 1 walkthrough on 3 November 2026, no cancellation warning was visible on the delivery cart and checkout screens before the "Proceed to Payment" button ([Fig. A18](../appendix/screenshots/18-delivery-cart.png), [Fig. A19](../appendix/screenshots/19-checkout-top.png), [Fig. A20](../appendix/screenshots/20-checkout-bottom.png)). Payment and order acceptance were not tested.

To better understand the reasons behind this restriction, we contacted ReMeal directly regarding its cancellation policy, order acceptance and the process for requesting refunds for missing or incorrect items. ReMeal Customer Support responded on 5 December 2026 ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

## ReMeal's Operational Position

ReMeal explained that vendors set aside food specifically for customers once an order has been accepted. Its cancellation policy is intended to honour this commitment and minimise the risk of food going to waste (ReMeal Customer Support, personal communication, 5 December 2026; [r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

This explanation is consistent with ReMeal's seller guide, which states that unpaid orders are automatically cancelled after ten minutes and reserved inventory is restored. Paid orders are marked as Open, at which point vendors are instructed to prepare them (ReMeal, n.d.-c).

ReMeal also confirmed that customers receive order confirmation through email and the app, where they can track their order status. However, the response does not specify whether order confirmation and vendor acceptance occur at the same point, or whether customers receive a separate notification when cancellation becomes non-refundable. The seller guide does not identify a separate Accepted status.

For missing or incorrect items, ReMeal stated that customers can submit refund requests directly through the app. Its support team investigates the matter and liaises with the respective vendor to reach an appropriate resolution ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

ReMeal's seller documentation also describes full refunds for cancelled orders and partial refunds for unfulfilled items. Its fees are recalculated after partial refunds, and no ReMeal fee applies to fully refunded orders. Refunds after completion must be processed by ReMeal and may reduce the vendor's balance (ReMeal, n.d.-d).

These findings establish the company's stated operational and environmental justification for the cancellation restriction. They also distinguish voluntary cancellations from refunds arising from problems with order fulfilment. The accessibility and effectiveness of the refund mechanism remain to be tested.

## Comparison with Too Good To Go

Too Good To Go operates a similar surplus-food marketplace. Yang and Yu (2026) found through economic modelling that surprise-bag sales can improve vendor profitability and reduce food waste, although waste reduction is not guaranteed under every condition.

Too Good To Go's published UK Terms describe a reservation-based system in which the purchase takes place upon collection. Customers are permitted to cancel reservations before collection is completed or the collection window ends, whichever occurs first. Eligible cancellations result in the release or refund of payment (Too Good To Go, 2024, §§ 3.3, 3.6, 5.4).

This differs from ReMeal's acceptance-based restriction and illustrates another approach to balancing customer flexibility with surplus-food sales. Both platforms must consider the consequences of reserving food that may subsequently go uncollected.

However, differences in payment arrangements, food preparation and jurisdiction limit the comparison. Too Good To Go's published Terms were reviewed, but its cancellation interface and practical implementation were not tested firsthand.

## SE Code Analysis: Refunds

### Clause 1.06: Fair and honest communication (partially meets)

**Claim.** ReMeal publishes its cancellation conditions and provides refund mechanisms, but the financial consequences of cancellation may not be sufficiently visible during the ordering process.

**Evidence.** Sections 5.7–5.8 establish the cancellation restriction, but no warning was visible on the cart and checkout screens examined during Part 1 (Figs. A18–A20). ReMeal confirmed that customers receive order confirmation through email and the app, but did not specify whether a separate cancellation warning accompanies vendor acceptance ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

**Reasoning.** Clause 1.06 requires fair and non-deceptive communication about software and related documents (IEEE-CS/ACM Joint Task Force, 1999). Customers should understand the financial conditions of an order before committing to payment. An order confirmation alone does not necessarily explain when cancellation becomes non-refundable.

**Counterpoint.** ReMeal makes its Terms publicly available and provides customer support. We have not examined the payment stage or completed an order, so we cannot conclude that the restriction is absent throughout the entire ordering process.

### Clause 3.01: Appropriate and clear trade-offs (partially meets)

**Claim.** ReMeal's cancellation restriction serves a legitimate operational purpose, but the trade-off between vendor protection and customer flexibility should be communicated clearly.

**Evidence.** ReMeal explained that vendors reserve food for accepted orders and that the restriction is intended to minimise food waste ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)). Its seller guide also explains when inventory is reserved and restored (ReMeal, n.d.-c).

**Reasoning.** Clause 3.01 requires software engineers to ensure that significant trade-offs are clear to and accepted by users and employers. Allowing unrestricted cancellations could leave vendors with reserved food that they may no longer be able to sell. Conversely, customers who are unaware of the restriction may lose their payment when their circumstances change.

**Counterpoint.** Surplus food is perishable and may have a limited resale window, so an acceptance-based cancellation restriction can be reasonable. The concern is not necessarily the restriction itself, but whether customers understand it before paying.

### Clause 2.07: Reporting significant concerns

**Claim.** Potential shortcomings in how cancellation restrictions are communicated should be investigated and reported internally.

**Evidence.** The Terms identify vendor acceptance as the cancellation cut-off, while the seller guide describes an Open status following payment. ReMeal's response confirms order tracking but does not establish the relationship between these stages.

**Reasoning.** Clause 2.07 requires engineers to identify, document and report significant matters of social concern associated with software or related documents. If further testing establishes that customers are not clearly informed of their cancellation rights, engineers should raise the resulting risk of avoidable financial loss with management.

**Counterpoint.** ReMeal already provides support and refund mechanisms. We cannot assess whether its engineers have previously identified or reported such concerns, so compliance with this clause cannot be determined externally.

## Comparison with Malaysian Consumer Rules

The Consumer Protection (Electronic Trade Transaction) Regulations 2024 require online marketplace suppliers to disclose the terms and conditions of sale (reg. 3 and the Schedule). Regulation 6 requires appropriate means for customers to correct order errors before or after confirmation and for suppliers to acknowledge orders without undue delay. Regulation 7 requires marketplace operators to ensure the required information is disclosed before electronic transactions take place and to provide channels for customer complaints.

ReMeal publishes its Terms and has confirmed that customers can track their orders and submit refund requests through the app. These practices are consistent with some of the requirements outlined in the regulations, although their implementation has not been independently verified.

The regulations do not explicitly require a separate checkout cancellation warning or establish an unrestricted right to cancel after acceptance. However, voluntary cancellations should be distinguished from complaints concerning missing, incorrect or unfulfilled items.

The current evidence does not establish a legal breach.

## Stakeholders Affected

| Stakeholder | Feature or practice | Potential effect | Evidence |
|---|---|---|---|
| Customers (direct) | Cancellation restriction and refund requests | Financial loss following voluntary cancellation; access to support for order problems | Terms §§ 5.7–5.8; Figs. A18–A20; r01 |
| Vendors (business partners) | Reservation and preparation of accepted orders | Protection from late cancellations, lost sales and wasted stock | ReMeal, n.d.-c; r01 |
| Kitchen staff (workers) | Preparing accepted orders | Wasted preparation time and labour if orders are cancelled | ReMeal, n.d.-c |
| ReMeal management and support staff (operator) | Refund investigation and complaint handling | Responsibility for investigating requests and coordinating resolutions with vendors | ReMeal, n.d.-d; r01 |
| Software developers | Checkout, order status and refund interface design | Responsibility for communicating cancellation conditions and making support accessible | Figs. A18–A20; r01 |
| Payment service providers | Payment and refund processing | Financial transaction and refund administration | ReMeal, n.d.-d |
| Other customers (indirect) | Reserved inventory | Reduced availability while stock is reserved | ReMeal, n.d.-c |
| Consumer protection authorities (indirect) | Marketplace disclosures and complaint mechanisms | Oversight of consumer protection requirements | Consumer Protection Regulations 2024 |

## Critical Reflection

The Part 1 investigation primarily focused on the potential financial disadvantage experienced by customers. ReMeal's response provides a better understanding of the reasons behind its cancellation policy and the importance of protecting vendors from wasted food and resources.

A restrictive cancellation policy is not necessarily unethical, particularly when dealing with perishable food. However, the justification for a policy and the adequacy of its communication are separate ethical considerations. A policy that benefits vendors and supports waste reduction may still disadvantage customers if its conditions are not clearly communicated.

Under utilitarian reasoning, restricting late cancellations may benefit vendors and reduce food waste (Mill, 1863). From a Kantian perspective, customers should nevertheless be given sufficient information to make an informed decision before purchasing (Kant, 1785/1998).

Software engineers must consider both interests when designing the ordering process. The Code supports fair communication and clear trade-offs but does not establish an exact cancellation cut-off or determine where the warning must appear.

Although ReMeal's response clarifies its intended operational process, direct communication with the company does not independently establish how consistently that process works in practice. Further testing is necessary to assess whether the customer experience reflects the company's explanation.

## Proposed Recommendations for the Four Issues

1. **Privacy:** Keep marketing notifications off by default and provide a separate opt-in during sign-up. This supports informed choice under Kantian deontology and addresses the default-on setting found during Part 2 testing ([e23](../appendix/screenshots/part2-privacy/e23-notification-settings-signed-in.png)).

2. **Refunds:** Display the cancellation restriction before payment, clearly communicate when vendor acceptance makes voluntary cancellations non-refundable, and make the existing in-app refund request mechanism easy to locate. This respects customer autonomy under Kantian deontology while protecting vendors from late cancellations and unnecessary food waste ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

3. **Descriptions and photos:** Introduce structured fields for portion sizes and guaranteed minimum values where applicable, and allow vendors to identify illustrative photographs. The uncertainty surrounding portion sizes in the Takoyaki listings demonstrates the need for clearer information ([d02](../appendix/screenshots/part2-descriptions-and-photos/02-takoyaki-surprise-box.jpg), [d16](../appendix/screenshots/part2-descriptions-and-photos/16-single-box-original.jpg)). This supports honest communication under Kantian deontology without removing the flexibility of surplus-food sales.

4. **Allergens:** Introduce structured fields for known allergens, possible cross-contact and unavailable information. Display this information on listings and at checkout, and use it to support allergen filtering without presenting unknown information as an assurance of safety. The unsuccessful dairy search, despite existing listings containing dairy warnings, demonstrates the limitations of the current search mechanism ([a04](../appendix/screenshots/part2-allergens/a04-search-dairy-closeup.png), [a05](../appendix/screenshots/part2-allergens/a05-listing-contains-dairy.png)). This supports utilitarian harm reduction while allowing vendors to acknowledge uncertainty.

## Still to Check

- Inspect the payment-stage screens for cancellation warnings.
- Place an order and examine the order confirmation and status updates.
- Verify whether order confirmation and vendor acceptance are communicated separately.
- Investigate how customers are informed when cancellation becomes non-refundable.
- Inspect the accessibility and operation of the in-app refund request mechanism.
- Review refund-related feedback in the group's shared app-store sample.
- Record new findings and supporting screenshots.

## References

- Consumer Protection (Electronic Trade Transaction) Regulations 2024 (Malaysia), P.U. (A) 449. https://repositori.kpdn.gov.my/bitstream/123456789/5299/1/PERATURAN%20URUSNIAGA%20PERDAGANGAN%20DALAM%20ELEKTRONIK%202024.pdf
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- Kant, I. (1998). *Groundwork of the metaphysics of morals* (M. Gregor, Trans.). Cambridge University Press. (Original work published 1785)
- Mill, J. S. (1863). *Utilitarianism*. Parker, Son, and Bourn.
- ReMeal. (n.d.-c). *Making your first sale*. https://remeal.app/guides/making-your-first-sale
- ReMeal. (n.d.-d). *Refunds and payouts*. https://remeal.app/guides/refunds-and-payouts
- ReMeal. (2024b). *Terms and Conditions*. https://remeal.app/terms-and-conditions
- Too Good To Go. (2024). *User terms*. https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app
- Yang, L., & Yu, M. (2026). Too Good To Go: Combating food waste with surprise clearance. *Management Science, 72*(3), 2307–2325. https://doi.org/10.1287/mnsc.2023.03001
