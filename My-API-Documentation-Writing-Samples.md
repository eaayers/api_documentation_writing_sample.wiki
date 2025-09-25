This is the technical writing portfolio of Earl Ayers



# Sample Stripe API Documentation
## Introduction
 -) The Stripe API allows developers to integrate Stripe's payment functionalities into their applications.
## How to Connect to the Stripe API
To connect to the Stripe API, you need to use the https://apl.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get access.

## How to Authenticate to the Strip API
go there ... do that ... obtain the API Key.
Stripe API supports the following types of authentication:
- bearer token ...
give an example of how it may look like: 

## Request and Responses of the Stipe API
What are the requests you can use ...
What can you expect as a response ...
200 OK ...
400 Bad Request ...

## Functionality
What can one do using the Stripe API?

As a developer using the Stripe API, you can:
- Check the balance on a credit card
- Check balance transactions
- Create charges
- Work with customers
- Deal with disputes
- Create different events
- Create files

### Balance
You can use the balance request to find out what's the amount available on the credit card ... 


`GET` operation is possible only for this request!
Endpoint for this operation:

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "gbp"
            }
        ],`


#### Parameters:

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example ...
