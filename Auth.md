# Auth
The mobile app and the website are both set up to communicate with the API using the same user base. We developed this product with Okta. As with all other third party dependency values and secrets, it is specified in the code where you have to update values such as the issuer url and client id provided by Okta.

## Okta
You will need to create an [Okta organization](https://developer.okta.com/docs/concepts/okta-organizations/) if you don't already have one. Instructions for creating this are available [on Okta's website](https://developer.okta.com/docs/guides/quickstart/cli/create-org/).

### Mobile App
Please refer to the instructions and guide at [okta-oidc-xamarin](https://github.com/okta/okta-oidc-xamarin).

### Website
Please refer to the instructions and guide at [Okta's official documentation](https://developer.okta.com/code/vue/).