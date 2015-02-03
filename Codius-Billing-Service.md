Contracts are financed based on rules surrounding their account balance, which is managed and can be credited and debited using the Codius Billing Service.

## Get Contract Balance
````
GET /contracts/:uid
````
Response Body:
- balance (cpu)

## Credit Contract Balance
````
POST /contracts/:uid/credits
````
Request Parameters:
- amount (cpu)
- payment_uri

Response Body:
- balance (cpu)

## Debit Contract Balance
````
POST /contracts/:uid/debits
````
Request Parameters:
- amount (cpu)

Response Body:
- balance (cpu)