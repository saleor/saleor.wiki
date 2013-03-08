Here's my vision of checkout:

1. The steps: **Billing** → **Delivery** → **Confirmation** → **Payment**

2. Implement payment as a process separate from checkout. Only allow payment if order's status is "confirmed", have a separate status field for payment process.

3. We need to make it easy to implement multiple payments for the same order (coupon + credit card, gift card + credit card or even bizarre combinations like gift card + cash on delivery). This probably means separate `is_fully_paid()` and `is_payment_complete()` (for CoD the former would be `False` and the latter `True`).

4. Have a separate checkout step for each delivery group. If more than one group is present, have the page say *“package X of N”*.

5. Have the billing screen say *“Don't worry, we'll let you register at the end so you don't have to type this again.”*

6. If a delivery group cannot be dispatched to the given address¹, allow the group to be dropped from the order (put it back to cart). If it's the only remaining group, offer to abort the checkout process instead.

¹ We need to check availability separately from validation, a semantically valid address is not the same thing as an address we can actually ship to.