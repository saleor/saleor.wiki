The checkout code lives in the `saleor.checkout` app.

The steps are as follows but it's easy to customize the flow to suit a particular business case: **Billing** → **Shipping** → **Confirmation** → **Payment**

The confirmation step is where an `Order` object is created in the database. Up to that step checkout operates on the user's `Cart`. We finalize the order before payment to make sure that the contents of the order (and thus price) do not change between initiating the payment process and charging the customer.