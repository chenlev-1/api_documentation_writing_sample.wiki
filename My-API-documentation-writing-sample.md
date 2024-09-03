This is the technical writing portfolio of Chen.


#Samples Stripe API Documentation
## Introduction
Stripe API is a robust and widely-used platform that allows businesses to handle online payments. Designed to facilitate seamless transactions, Stripe provides developers with a comprehensive set of tools to integrate payment processing into websites and mobile applications. With Stripe, businesses can accept a variety of payment methods, including credit and debit cards, digital wallets, and even bank transfers.

The API is known for its developer-friendly approach, featuring well-documented resources, libraries for multiple programming languages, and a strong focus on security and compliance. It also offers advanced features like subscription billing, invoicing, fraud prevention, and global scalability, making it a go-to solution for businesses of all sizes.

In essence, Stripe API simplifies the complexities of payment processing, allowing businesses to focus on growth and customer experience while ensuring secure and efficient transactions.
##How to connect to the Stripe
To connect to the Stripe API you need to use the following link: https://api.stripe.com 
You also need to register for an account on stripe.com to be able to get full access.
## How to authenticate to the Stripe API
You can authenticate to Stripe API by obtaining the secret keys by entering your Stripe account and searching for secret keys by using the search option and entering API keys. Stripe API supports different types of authentication such as bearer authentication and using the secret keys, the token.

## Requests and responses of the Stripe APIs
The following could be the different types of requests:
Creating a Charge request
Retrieving a customer
Creating a refund request
A status 200 code response would show that the request was successful

## Functionality
What can one do using the Stripe API?
As a developer using Stripe API you can:
Check the balance on a credit card

### Balance 
You can use the balance request to find out the available amount on a credit card.
To do this, a `GET` operation can be performed for this request.
End-point operation for this request:
`**{{baseUrl}}/v1/balance**`
### Responses 
Responses will return standard codes.
Response Code 200 OK
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}

### Parameters
parameter1