# API calls and webhooks

Version 1.0 | January 2027 | Status: first version.

This page says what the backend asks PayPal, what every request has in common, and what PayPal can tell the backend. The first tables show a normal payment. The last ones list the calls of the other scenarios.

All calls go to `https://api-m.sandbox.paypal.com`.

## What every request has

| Header | Why |
| --- | --- |
| `Authorization: Bearer <access token>` | Proves who is asking |
| `PayPal-Request-Id: <idempotency key>` | On every `POST` that changes something, so a repeat does not count twice |
| `Prefer: return=representation` | PayPal sends the full result back, and not only the number |

Every answer has a `PayPal-Debug-Id`. The demo keeps it in the log.

## The access token

The backend sends the client ID and the secret to `POST /v1/oauth2/token` and gets an access token. The answer says how many seconds it works. The backend keeps it in memory and asks for a new one a minute before it ends.

## Calls for a normal payment

The first two calls of the table are steps 3 and 11 in this picture. A gray dashed arrow is an answer.

![UML sequence diagram, Sam pays for a mug. Create the order: 1, Sam to Website: clicks PayPal; 2, Website to API: one mug, no price; 3, API to PayPal: create order, $12.50; 4, PayPal to API: order number; 5, API to Website: order number. Sam agrees: 6, Website to PayPal: opens the window; 7, Sam to PayPal: agrees; 8, PayPal to Website: Sam agreed. Take the money: 9, Website to API: take the money; 10, API to API database: saves "I start now"; 11, API to PayPal: capture; 12, PayPal to API: COMPLETED; 13, API to API database: order paid + messages; 14, API to Website: paid; 15, Website to Sam: "Paid".](../story/images/seq-pay.png)

| Call | Main fields that we send | Main fields that we read |
| --- | --- | --- |
| `POST /v2/checkout/orders` | `intent`, `purchase_units` with amount and items | `id`, `status` |
| `POST /v2/checkout/orders/{id}/capture` | Nothing | `status`, and the captures with their `id` and `status` |
| `GET /v2/checkout/orders/{id}` | Nothing | The order, its captures, refunds and tracking |
| `POST /v2/payments/captures/{id}/refund` | `amount` and `note_to_payer`, both optional | `id`, `status` |
| `POST /v2/checkout/orders/{id}/track` | `capture_id`, `tracking_number`, `carrier`, `notify_payer` | The tracking entry |

The calls that reserve money, take it later or extend the reservation are on the page [SC-002](../02-scenarios/sc-002-charge-later.md#5-the-calls-to-paypal).

A payment with the card fields uses the same calls, with two additions. See [SC-004](../02-scenarios/sc-004-cards.md#5-the-check-by-the-bank).

| Field in the order | Meaning |
| --- | --- |
| `payment_source.card.attributes.verification.method` | We send it: when the bank must confirm the buyer |
| `payment_source.card.authentication_result` | We read it before the capture: what the bank answered |

With Google Pay, both fields are in another place: `payment_source.google_pay.attributes.verification.method` and `payment_source.google_pay.card.authentication_result`. See [SC-015](../02-scenarios/sc-015-google-pay.md).

With Fastlane, the capture is not empty. It carries `payment_source.card.single_use_token`, see [SC-014](../02-scenarios/sc-014-fastlane.md#2-the-steps).

A payment at the buyer's bank has no capture call. PayPal takes the money by itself, and the backend only reads the order. See [SC-023](../02-scenarios/sc-023-local-payment-methods.md#3-the-steps).

The page about declines uses two more things. See [SC-005](../02-scenarios/sc-005-declines-and-errors.md).

| What | Meaning |
| --- | --- |
| `POST /v2/checkout/orders/{id}/confirm-payment-source` | Puts a published test card into the order |
| `PayPal-Mock-Response` | A header for the sandbox: PayPal answers with the error that we ask for |

An amount is always text with two decimals and a currency, such as `"25.00"` and `"USD"`. A refund of everything that is left sends an empty object, `{}`.

## The same request twice

A lost answer is not a "no". The payment or refund may have worked.

| What happened | Which key the next try uses |
| --- | --- |
| No answer, or an error with a number from 500 | The **same** key, because nobody knows the result |
| Any other answer | A **new** key, because the result is known |

PayPal's documentation gives two different times for how long it remembers a key: up to [45 days](https://developer.paypal.com/api/rest/requests) in the general guide, and [6 hours](https://developer.paypal.com/api/rest/integration/payments-api/v1-v2-migration) in the guide for Payments v2. The demo counts on 6 hours. After that, read the order first and look at its refunds.

## Webhooks

A webhook is a message from PayPal to our backend. The page [Webhooks](../02-scenarios/sc-006-webhooks.md) says how the demo uses them. This is what happens with each one:

![UML sequence diagram, PayPal calls the shop. Is it real?: 1, PayPal to API: "payment completed"; 2, API to API database: whose order is it?; 3, API database to API: the order of Sam; 4, API to PayPal: did you send this?; 5, PayPal to API: SUCCESS. What is true now?: 6, API to API database: saves the event; 7, API to PayPal: read the order; 8, PayPal to API: the order as it is now; 9, API to API database: updates the order; 10, API to PayPal: 200, thank you.](../story/images/seq-webhook.png)

These are the important ones:

| Event | When PayPal sends it |
| --- | --- |
| `CHECKOUT.ORDER.APPROVED` | The buyer approved an order |
| `PAYMENT.CAPTURE.COMPLETED` | A payment is complete |
| `PAYMENT.CAPTURE.PENDING` | A payment is waiting |
| `PAYMENT.CAPTURE.DECLINED`, `PAYMENT.CAPTURE.DENIED` | A payment was refused. PayPal's list has both names |
| `PAYMENT.CAPTURE.REFUNDED` | The seller refunded a payment |
| `PAYMENT.CAPTURE.REVERSED` | PayPal took a payment back |
| `PAYMENT.REFUND.PENDING`, `PAYMENT.REFUND.FAILED` | A refund is waiting, or did not work |
| `PAYMENT.AUTHORIZATION.CREATED`, `PAYMENT.AUTHORIZATION.VOIDED` | Money was reserved, or the reservation ended |
| `CUSTOMER.DISPUTE.*` | A dispute was opened, changed or closed |
| `BILLING.SUBSCRIPTION.*`, `PAYMENT.SALE.*` | A subscription changed, or PayPal took a payment for it |
| `INVOICING.INVOICE.*` | An invoice was sent, paid, refunded or canceled |
| `PAYMENT.PAYOUTSBATCH.*`, `PAYMENT.PAYOUTS-ITEM.*` | A payout, or the money of one helper, has a new state |
| `CHECKOUT.PAYMENT-RESOURCE.*` | A payment link changed, or somebody paid with it |
| `VAULT.PAYMENT-TOKEN.*` | A payment method was saved or removed |

The full list is in PayPal's [event names](https://developer.paypal.com/api/rest/webhooks/event-names). What the demo respects:

- PayPal sends [only to HTTPS on port 443](https://developer.paypal.com/api/rest/webhooks/rest/), so it cannot call a developer's computer. There, the demo asks for the events.
- If the backend does not answer with a success, PayPal tries again up to 25 times in 3 days. The same event can therefore arrive more than once.
- A message counts only after its signature was checked.

## Calls of the other scenarios

| What we ask | Call |
| --- | --- |
| Find our webhook, or create it | `GET` and `POST /v1/notifications/webhooks` |
| Did PayPal send this message? | `POST /v1/notifications/verify-webhook-signature` |
| Which events did we miss? | `GET /v1/notifications/webhooks-events` |
| Send an event again | `POST /v1/notifications/webhooks-events/{id}/resend` |
| Get more kinds of events | `PATCH /v1/notifications/webhooks/{id}` |
| Is there a dispute about this payment? | `GET /v1/customer/disputes?disputed_transaction_id=…` |
| Read a dispute, and what is possible now | `GET /v1/customer/disputes/{id}` |
| Answer it | `POST /v1/customer/disputes/{id}/` with `provide-evidence`, `provide-supporting-info`, `send-message`, `make-offer`, `accept-claim` or `escalate` |
| Find, or create, the plans of the subscriptions | `GET` and `POST /v1/billing/plans`, `POST /v1/catalogs/products` |
| Create or read a subscription | `POST /v1/billing/subscriptions`, `GET /v1/billing/subscriptions/{id}` |
| Read the payments of a subscription | `GET /v1/billing/subscriptions/{id}/transactions` |
| Create, read or search an invoice | `POST /v2/invoicing/invoices`, `GET /v2/invoicing/invoices/{id}`, `POST /v2/invoicing/search-invoices` |
| Create or delete a draft with the tools for AI agents, see [SC-028](../02-scenarios/sc-028-ai-agent.md) | `POST https://mcp.sandbox.paypal.com/mcp`, with `create_invoice` or `delete_invoice` |
| Change an invoice, or get its QR code | `POST /v2/invoicing/invoices/{id}/` with `send`, `remind`, `cancel`, `payments` or `generate-qr-code` |
| Pay several people, and read the result | `POST /v1/payments/payouts`, `GET /v1/payments/payouts/{id}` |
| Take back money that nobody claimed | `POST /v1/payments/payouts-item/{id}/cancel` |
| Read all payments, refunds and fees, at most 31 days | `GET /v1/reporting/transactions` |
| Ask to save a PayPal account | `POST /v3/vault/setup-tokens` |
| Get the token of the saved account | `POST /v3/vault/payment-tokens` |
| Ask if a method is still saved, or remove it | `GET` and `DELETE /v3/vault/payment-tokens/{id}` |
| Change a subscription | `POST /v1/billing/subscriptions/{id}/` with `suspend`, `activate`, `cancel` or `revise` |
| Connect a shop to the marketplace, or ask if it can sell | `POST /v2/customer/partner-referrals`, `GET /v1/customer/partners/{platform}/merchant-integrations/{shop}` |
| Pay a shop the money that was held | `POST /v1/payments/referenced-payouts-items` |
| Create, change or stop a payment link | `POST`, `PUT` and `DELETE /v1/checkout/payment-resources` |
| Save the look of the PayPal window as a profile | `POST /v1/payment-experience/web-profiles` |
| Read the name and the email address after "Log in with PayPal" | `GET /v1/identity/oauth2/userinfo` |
| Play PayPal, only in the sandbox | `POST /v1/customer/disputes/{id}/` with `adjudicate` or `require-evidence` |

**Next page:** [Sandbox setup](03-sandbox-setup.md).
