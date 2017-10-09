_Work in progress_

Roadmap:
- Iteration on coding conventions and naming consistency
- Replacing the dynamic category page with a static Django-based view. Dynamic page powered by GraphQL API will be kept for demo-shop purposes on separate branch. Current GraphQL client library (Relay) will be replaced with [Apollo Client](https://github.com/apollographql/apollo-client).
- New payments API - dropping integration with [django-payments](https://github.com/mirumee/django-payments) and replacing it with new saleor.payments module with support for Apple Pay, Braintree, Cybersource, Paypal and Payment Request API
- Single-page checkout
- Integration with Celery for sending emails and generating feed files
- New dashboard features:
    - Creating and editing orders
    - Creating and editing users
    - Generating PDF invoices
    - Integrating [django-impersonate](https://pypi.python.org/pypi/django-impersonate)
