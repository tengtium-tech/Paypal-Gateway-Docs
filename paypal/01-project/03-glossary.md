# Glossary

Version 1.0 | January 2027 | Status: first version.

This page explains the words that the other pages use. A word has the same meaning everywhere.

## People and parts

| Word | Meaning |
| --- | --- |
| Demo user | The person who uses the demo. As a buyer, they sign in with Clerk. As cashier, operations, shipping or administrator, they use a fixed staff account |
| Clerk | The service that keeps the accounts of the demo users |
| Buyer | The person who pays. In the sandbox this is a **Personal** test account |
| Seller | The business that is paid. In the sandbox this is a **Business** test account. PayPal also says "merchant" |
| Frontend | The website in the browser |
| Backend | Our program on the server. It is the only part that knows the secret |
| Sandbox | The test system of PayPal, with test accounts and test money |
| Live | The real system of PayPal. The demo never uses it |

## Money

| Word | Meaning |
| --- | --- |
| Order | What the buyer wants to pay for, with the amount. An order alone moves no money |
| Approve | The buyer agrees to pay in the PayPal window. The money has still not moved |
| Capture | Takes the money. It is also the name of the finished payment, and it has its own number |
| Authorize | Holds the money for a later capture. The pages of the demo say "reserve" |
| Void | Releases money that was held |
| Refund | Gives captured money back, in full or in part |
| Dispute | The buyer asks PayPal or the bank for the money back |
| Payout | The seller sends money to other people |

## Technology

| Word | Meaning |
| --- | --- |
| API | The way our backend asks PayPal to do something |
| SDK | Ready-made code from PayPal. The JavaScript SDK shows the buttons and opens the PayPal window |
| Client ID | The public name of our app at PayPal. The browser needs it to show the button |
| Secret | The password of our app at PayPal. It stays in the backend |
| Access token | A pass that the backend gets for the client ID and the secret. It works for a limited time |
| Idempotency key | A number that we send with a request. If the same number comes again, PayPal does not do the work twice. PayPal calls it `PayPal-Request-Id` |
| Debug ID | A number in every answer of PayPal. PayPal support can find the request with it |
| Webhook | A message that PayPal sends to our backend when something changes |
| Message broker | A program that takes messages from one program and keeps them until another one has finished the work. The demo has four: RabbitMQ, Azure Service Bus, Amazon SNS and Google Pub/Sub |
| Outbox | A list in our database with the messages that must still be sent. A message is saved there together with the change it tells about |
| Worker | The program that does the work after a payment: email, fulfillment and shipping |

**Next page:** [Scenario list](../02-scenarios/README.md).
