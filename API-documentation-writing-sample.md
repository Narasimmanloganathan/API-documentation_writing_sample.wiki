Welcome to the API-documentation_writing_sample wiki!

#  Introduction

> This API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

> You can use this API in test mode, which doesn’t affect your live data or interact with the banking networks. The API key you use to [authenticate](https://docs.stripe.com/api/authentication) the request determines whether the request is live mode or test mode.

# How to connect this API:
> This API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).
> Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.
# How to authenticate to the stripe API:
1. Go the stripe website: https://stripe.com
1. Sign up to get the api keys.
1. On the search bar type api keys and enter.
1. Make sure that the API secret key shown on the page as below.
`sk_test_51R52OYC8RIiU7hI1eew7v7ZD6MgQRtpgNhutNLBD11wbsh5svA4367KFZR03Or0uMAyszvlo67FSGNrNT0GonlAZ0068Bokn2F`
1. Copy the secret key and paste it in the bearer token to authenticate.
# Login API
## Endpoint:
`POST /api/v1/auth/login`
## Request:
### Headers:
`Content-Type: application/json
Authorization: Bearer <token> (if required)`
### Body:
`{
  "email": "user@example.com",
  "password": "P@ssw0rd"
}`
# Response:
## Success Response:
> ****Status Code:**** 200 OK
## Body:
`{
  "status": "success",
  "message": "Login successful",
  "data": {
    "user_id": 12345,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI..."
  }
}
`
## Error Responses:
* Invalid Credentials:
> **Status Code:** 401 Unauthorized
## Body:
`{
  "status": "error",
  "message": "Invalid email or password"
}
`
* Missing Fields:
> **Status Code:** 400 Bad Request
## Body:
`{
  "status": "error",
  "message": "Email and password are required"
}
`