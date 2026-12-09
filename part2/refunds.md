# Part 2: Refunds and Cancellations

[Back to the report](../README.md) · [Part 1 refunds](../issues/refunds.md) · [Screenshot evidence](../appendix/screenshot-evidence.md)

## Existing Evidence

ReMeal permits customers to request cancellation through in-app support before vendor acceptance. Voluntary cancellations after acceptance are not eligible for a refund (ReMeal, 2024b, §§ 5.7–5.8).

During the Part 1 walkthrough on 3 November 2026, the cart and checkout showed the item price, delivery fee and total, but no cancellation warning was visible before the "Proceed to Payment" button ([Fig. A18](../appendix/screenshots/18-delivery-cart.png), [Fig. A19](../appendix/screenshots/19-checkout-top.png), [Fig. A20](../appendix/screenshots/20-checkout-bottom.png)).

We contacted ReMeal to clarify its cancellation policy, order acceptance and refund process for missing or incorrect items.

## ReMeal's Operational Position

ReMeal explained that vendors set aside food for customers once an order is accepted. The restriction protects this commitment and aims to minimise food waste (ReMeal Customer Support, personal communication, 5 December 2026; [r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

The seller guide states that unpaid orders are cancelled after ten minutes and reserved inventory is restored. Paid orders become Open, and vendors are instructed to prepare them (ReMeal, n.d.-c).

ReMeal confirmed that order confirmation is sent by email and through the app, where customers can track their orders. Neither its response nor the seller guide establishes whether customers are separately notified when vendor acceptance makes cancellation non-refundable.

Customers can submit refund requests for missing or incorrect items through the app. ReMeal investigates and liaises with vendors ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)). Its seller documentation describes full refunds for cancelled orders and partial refunds for unfulfilled items. Platform fees are adjusted after partial refunds, and fully refunded orders incur no ReMeal fee. Refunds after completion are processed by ReMeal and may reduce the vendor's balance (ReMeal, n.d.-d).

## Comparison with Too Good To Go

Too Good To Go's UK Terms describe a reservation-based model with purchase upon collection, allowing cancellation before collection is completed or the collection window ends, whichever occurs first (Too Good To Go, 2024, §§ 3.3, 3.6, 5.4). Yang and Yu (2026) found that surprise-bag sales can improve profitability and reduce waste, although these benefits are not guaranteed. Different payment arrangements and jurisdictions limit the comparison, and we did not test Too Good To Go's cancellation interface.

## SE Code Analysis: Refunds

### Clause 1.06: Fair and honest communication (partially meets)

**Claim.** Cancellation conditions are published but may not be sufficiently visible during ordering.

**Evidence.** The restriction was absent from the screens examined (Figs. A18–A20), and ReMeal's response did not clarify whether acceptance triggers a separate warning ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

**Reasoning.** Clause 1.06 calls for fair, non-deceptive communication (IEEE-CS/ACM Joint Task Force, 1999). Customers should understand the financial consequences before paying.

**Counterpoint.** ReMeal publishes its Terms and offers support. Our observations cannot establish that the warning is absent throughout the ordering process.

### Clause 3.01: Appropriate and clear trade-offs (partially meets)

**Claim.** The restriction has a legitimate purpose, but its trade-offs need clearer communication.

**Evidence.** Vendors reserve food for accepted orders, and ReMeal's policy aims to reduce waste ([r01](../appendix/screenshots/part2-refunds/r01-remeal-support-response.png)).

**Reasoning.** Clause 3.01 requires significant trade-offs to be clear to and accepted by users and employers. Late cancellations could leave vendors with unsold food, while customers may lose their payment if unaware of the restriction.

**Counterpoint.** Perishable stock has a limited resale window, making the restriction reasonable. The concern is how it is communicated.

### Clause 2.07: Reporting significant concerns (cannot be assessed externally)

Clause 2.07 requires engineers to identify, document and report significant social concerns. Unclear cancellation conditions warrant investigation because they could cause avoidable financial loss. However, we cannot observe ReMeal's internal reporting practices or determine whether engineers have already raised these concerns.

## Comparison with Malaysian Consumer Rules

The Consumer Protection (Electronic Trade Transaction) Regulations 2024 require disclosure of sale conditions (reg. 3 and the Schedule), means to correct order errors (reg. 6) and complaint channels (reg. 7). ReMeal publishes its Terms and provides support. These regulations do not expressly require a separate checkout warning or unrestricted cancellation rights. Our evidence does not establish a legal breach.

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

Our Part 1 findings emphasised the customer's potential financial loss. ReMeal's response helped us recognise the competing interests of vendors and customers. Utilitarian reasoning supports restrictions that reduce waste (Mill, 1863), while Kantian ethics requires customers to be able to make informed choices (Kant, 1785/1998). A reasonable policy can still be communicated poorly. Engineers should raise this issue with management, but the Code does not determine the exact cancellation cut-off.

## Limitations

We did not complete or cancel any orders, to avoid imposing unnecessary costs on vendors, so the payment stage, vendor acceptance notifications and refund process itself remain untested. ReMeal's email describes its intended process rather than independently verified outcomes.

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
