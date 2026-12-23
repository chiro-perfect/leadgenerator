# Configuration

Configure `STRIPE_SECRET_KEY` as an environment variable in the deployment's secret settings. Never commit its value.

If a Stripe key has appeared in a public repository, revoke it in Stripe and issue a replacement before updating the deployment. Removing a key from the current source does not erase it from Git history.
