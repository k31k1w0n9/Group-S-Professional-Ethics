# Part 2: Refunds and Cancellations

[Back to the report](../README.md) · [Part 1 refunds](../issues/refunds.md) · [Screenshot evidence](../appendix/screenshot-evidence.md)

## Existing Evidence

ReMeal allows customers to request cancellation through in-app support before vendor acceptance. Customer-requested cancellations after acceptance are not eligible for a refund (ReMeal, 2024b, §§ 5.7–5.8).

During the Part 1 walkthrough on 3 November 2026, no cancellation warning was visible on the delivery cart and checkout screens before the "Proceed to Payment" button (Figs. A18–A20). Payment and order acceptance were not tested.

## ReMeal's Operational Position

ReMeal's seller guide explains that unpaid orders are automatically cancelled after ten minutes and reserved inventory is restored. Paid orders are marked as Open, at which point vendors are instructed to prepare them (ReMeal, n.d.-c).

Restricting cancellations may protect vendors from lost sales, wasted food and preparation costs. However, the guide does not identify a separate Accepted status, making it unclear when the customer's cancellation rights change.

ReMeal permits full refunds and partial refunds for unfulfilled items. Its fees are recalculated after partial refunds, and no ReMeal fee applies to fully refunded orders. Refunds after completion must be processed by ReMeal and may reduce the vendor's balance (ReMeal, n.d.-d).

These arrangements provide a possible operational justification for the restriction, although ReMeal does not explicitly explain why vendor acceptance was chosen as the cut-off.

## Comparison with Too Good To Go

Too Good To Go operates a similar surplus-food marketplace. Yang and Yu (2026) found through economic modelling that surprise-bag sales can improve vendor profitability and reduce food waste, although waste reduction is not guaranteed under every condition.

Too Good To Go's published UK Terms allow customers to cancel through the app before collection is completed or the collection window ends, whichever occurs first. Eligible cancellations result in the release or refund of payment (Too Good To Go, 2024, §§ 3.6, 5.4).

This differs from ReMeal's acceptance-based restriction and illustrates another way of balancing customer flexibility with surplus-food sales. However, differences in payment arrangements, food preparation and jurisdiction limit the comparison. Too Good To Go's documents were reviewed, but its cancellation process was not tested firsthand.

## SE Code Analysis: Refunds

### Clause 1.06: Fair and honest communication (partially meets)

ReMeal publishes its cancellation conditions and provides refund mechanisms. However, the restriction was not visible on the checkout screens examined. Publishing accurate Terms is beneficial, but customers should also understand important financial conditions before committing to an order. The untested payment stage prevents a stronger conclusion.

### Clause 3.01: Appropriate and clear trade-offs (partially meets)

Restricting cancellations may reduce vendor losses and unnecessary food preparation. Customers, however, risk losing their payment after acceptance. The comparison with Too Good To Go shows that surplus-food platforms can adopt different cancellation arrangements. ReMeal's approach may be reasonable, but the point at which cancellation becomes non-refundable should be clearly communicated.

### Clause 2.07: Reporting significant concerns

Engineers should document and raise concerns about unclear cancellation conditions with the responsible management team. Further testing is necessary before concluding that the current implementation fails to communicate these conditions.

## Comparison with Malaysian Consumer Rules

The Consumer Protection (Electronic Trade Transaction) Regulations 2024 require suppliers to disclose sale conditions (reg. 3 and the Schedule), provide mechanisms for correcting order errors (reg. 6), and require marketplace operators to provide complaint channels (reg. 7).

ReMeal publishes its Terms and provides support. These regulations do not explicitly require a separate checkout cancellation warning or establish an unrestricted right to cancel after acceptance. The current evidence does not establish a legal breach.

## Stakeholders Affected

| Stakeholder | Feature or practice | Potential effect | Evidence |
|---|---|---|---|
| Customers (direct) | Cancellation restriction | Financial loss following acceptance | Terms §§ 5.7–5.8; Figs. A18–A20 |
| Vendors (business partners) | Preparation and reservation of paid orders | Lost sales and wasted stock following cancellations | ReMeal, n.d.-c |
| Kitchen staff (workers) | Preparing accepted orders | Wasted preparation time and labour | ReMeal, n.d.-c |
| ReMeal management and support staff (operator) | Refund approval and complaint handling | Responsibility for resolving completed-order disputes | ReMeal, n.d.-d |
| Software developers | Checkout and order-status design | Responsibility for clearly communicating restrictions | Figs. A18–A20 |
| Payment service providers | Payment and refund processing | Financial transaction and refund administration | ReMeal, n.d.-d |
| Other customers (indirect) | Reserved inventory | Reduced availability while stock is reserved | ReMeal, n.d.-c |
| Consumer protection authorities (indirect) | Marketplace disclosures and complaint mechanisms | Oversight of consumer protection requirements | Consumer Protection Regulations 2024 |

## Critical Reflection

A restrictive cancellation policy is not necessarily unethical. Vendors need protection from losses, particularly when dealing with perishable food. The concern is whether customers understand the restriction before paying and can distinguish voluntary cancellations from legitimate refund requests.

Software engineers must consider both interests when designing the ordering process. The Code supports honest communication but does not establish an exact cancellation cut-off or determine where the warning must appear.

## Proposed Recommendations for the Four Issues

1. **Privacy:** Keep marketing notifications off by default and allow users to opt in during sign-up. This supports informed choice under Kantian deontology and addresses the default-on setting found during Part 2 testing.

2. **Refunds:** Display the cancellation restriction before payment, clearly communicate vendor acceptance and provide an accessible refund request process. This respects customer autonomy while protecting vendors from late cancellations.

3. **Descriptions and photos:** Ask vendors to clarify portions, distinguish illustrative photos from actual products and state the minimum value of mystery bags. This supports honest communication under Kantian deontology without removing the flexibility of surplus-food sales.

4. **Allergens:** Introduce structured fields for known allergens, possible cross-contact and unavailable information. Display this information on listings and at checkout. This supports utilitarian harm reduction while allowing vendors to acknowledge uncertainty.

## Still to Check

- Ask ReMeal to clarify its reasons for the acceptance-based cancellation restriction.
- Inspect the payment-stage screens for cancellation warnings.
- Investigate how vendor acceptance is communicated and how refund requests are submitted.
- Review refund-related feedback in the group's shared app-store sample.
- Record new findings and supporting screenshots.

## References

- Consumer Protection (Electronic Trade Transaction) Regulations 2024 (Malaysia), P.U. (A) 449. https://repositori.kpdn.gov.my/bitstream/123456789/5299/1/PERATURAN%20URUSNIAGA%20DALAM%20ELEKTRONIK%202024.pdf
- IEEE-CS/ACM Joint Task Force. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://www.computer.org/education/code-of-ethics
- ReMeal. (n.d.-c). *Making your first sale*. https://remeal.app/guides/making-your-first-sale
- ReMeal. (n.d.-d). *Refunds and payouts*. https://remeal.app/guides/refunds-and-payouts
- ReMeal. (2024b). *Terms and Conditions*. https://remeal.app/terms-and-conditions
- Too Good To Go. (2024). *User terms*. https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app
- Yang, L., & Yu, M. (2026). Too Good To Go: Combating food waste with surprise clearance. *Management Science, 72*(3), 2307–2325. https://doi.org/10.1287/mnsc.2023.03001
