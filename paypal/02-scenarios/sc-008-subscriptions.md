# SC-008: Subscriptions

Version 1.0 | January 2027 | Status: first version.

A buyer subscribes to an online coffee course. PayPal takes the money again and again, until the buyer stops it.

## The use case

> An online coffee course calls Noah: "Take the money every month, without a click."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal keeps the calendar and takes the money | my own program that charges every month | PayPal also tries again after a failed payment, and the buyer can stop it there |
| A new price is a new plan | changing the old plan | The old subscribers agreed to the old price |
| Learn about each payment from a webhook | waiting for the buyer | Nobody is on the page when the money moves |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The check of each webhook is left out here. It is on the page [Webhooks](sc-006-webhooks.md).

![UML sequence diagram, Money every month. Choose a plan: 1, Sam to Website: chooses a plan; 2, Website to API: this plan; 3, API to API database: saves the wish; 4, API to PayPal: find or create the plan; 5, PayPal to API: plan number; 6, API to PayPal: create subscription; 7, PayPal to API: link to agree; 8, API to Website: link to agree. Agree at PayPal: 9, Sam to PayPal: agrees; 10, PayPal to Website: back to the shop; 11, Website to API: Sam is back; 12, API to PayPal: read the subscription; 13, PayPal to API: ACTIVE, and payments; 14, API to Website: it is active. Every month: 15, PayPal to API: webhook: paid again; 16, API to PayPal: read the subscription; 17, PayPal to API: the new payment; 18, API to API database: saves it.](../story/images/seq-subs.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The plans, and the buttons to pause, go on, change and cancel |
| API | `Shop.SubscribeAsync` and `ChangeSubscriptionAsync` |
| PayPal part | `ISellSubscriptions` finds the product and the plans at PayPal, and creates what is missing |
| Database | The subscription of each buyer. The plans stay at PayPal |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The page shows payments that happen without the buyer and without the shop. That changes who starts a payment, and how the shop learns about it.

## 2. The plans

| Plan | Price | Start |
| --- | --- | --- |
| Coffee course | $5.00 every month | The first 7 days are free |
| Daily lesson | $1.00 every day | Paid from the first day |

The second plan is there for the demo: the next payment comes tomorrow, and not after a month.

PayPal keeps the product and the plans. The shop looks for them by name, and creates what is missing. The price is part of the name, because a new price needs a new plan: the old subscribers agreed to the old price.

## 3. The steps

1. The buyer chooses a plan.
2. The backend looks for the plan at PayPal, and creates a subscription. PayPal answers `APPROVAL_PENDING`, with a link.
3. The browser leaves the shop and opens this link. The buyer agrees there.
4. PayPal starts the subscription, and sends the buyer back.
5. The backend asks PayPal for the subscription and its payments. As with a [bank payment](sc-023-local-payment-methods.md#4-coming-back-is-no-proof), the address that the buyer comes back to proves nothing.
6. PayPal takes the money by itself at every date. The shop learns about it from a [webhook](sc-006-webhooks.md).

| Step | Call |
| --- | --- |
| Find the plans | `GET /v1/billing/plans?product_id=…` |
| Create what is missing | `POST /v1/catalogs/products`, `POST /v1/billing/plans` |
| Create the subscription | `POST /v1/billing/subscriptions` |
| Read it, and its payments | `GET /v1/billing/subscriptions/{id}`, and the same with `/transactions` |

## 4. What the buyer can change

| Change | Call | What happens |
| --- | --- | --- |
| Pause | `/suspend` | No payment, until the buyer goes on |
| Go on | `/activate` | The payments start again |
| Cancel | `/cancel` | It ends for good. A new start needs a new subscription |
| Another plan | `/revise` | The buyer must agree at PayPal again, because the price is another one. Until then, the old plan stays. The next payment kept its old date in the sandbox |

## 5. The webhooks

An event is only a hint, as for an order. The shop reads the subscription at PayPal again.

| Event | How it names the subscription |
| --- | --- |
| `BILLING.SUBSCRIPTION.*` | `resource.id` |
| `PAYMENT.SALE.COMPLETED` and the others about a payment | `resource.billing_agreement_id` |
| `PAYMENT.SALE.REFUNDED` | `resource.sale_id`, the number of the payment |

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-008-01 | PayPal has no plan yet | Two buyers subscribe | The product and the plans are created once |
| TC-008-02 | A subscription was created | The buyer agrees and comes back | It is active, with its payments |
| TC-008-03 | A subscription was created | The buyer cancels at PayPal | Nothing is charged, and the link is offered again |
| TC-008-04 | An active subscription | The buyer pauses it, goes on, and cancels it | PayPal does each of them, and the page shows the new state |
| TC-008-05 | An active subscription | The buyer chooses another plan | The plan changes only after they agree at PayPal |
| TC-008-06 | An active subscription, and the browser is closed | PayPal takes the next payment and sends its event | The payment is on the page |
| TC-008-07 | Two visitors, and a staff member | One opens or changes the subscription of the other | It does not exist for them |
| TC-008-08 | The answer of PayPal got lost | The buyer clicks again | There is only one subscription |

## 7. What it does not do

- Staff cannot see or refund a subscription.
- The shop sends no email about it. PayPal sends its own ones.
- When a payment fails, PayPal tries again by itself. The page only shows how often it failed.

**Next page:** [SC-009 Saved payment methods](sc-009-saved-payment-methods.md).
