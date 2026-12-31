# SC-006: Webhooks

Version 1.0 | January 2027 | Status: first version.

A buyer pays and closes the browser. Or the seller refunds on the website of PayPal. In both cases, nobody tells the shop. With a webhook, PayPal calls the shop by itself.

## The use case

> Maya calls: "A customer paid and closed the browser. My list says nothing!"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Ask PayPal if a message is real | believing everybody who knows the address | The address has no sign-in, so anybody can send something there |
| Read the order at PayPal again | taking the amount from the message | Messages arrive twice, late, or in the wrong order. The order is always right |
| Answer 200 only when the work is done | answering first | For every other answer, PayPal sends the message again |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, PayPal calls the shop. Is it real?: 1, PayPal to API: "payment completed"; 2, API to API database: whose order is it?; 3, API database to API: the order of Sam; 4, API to PayPal: did you send this?; 5, PayPal to API: SUCCESS. What is true now?: 6, API to API database: saves the event; 7, API to PayPal: read the order; 8, PayPal to API: the order as it is now; 9, API to API database: updates the order; 10, API to PayPal: 200, thank you.](../story/images/seq-webhook.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | Shows each message, sends a fake one, and asks PayPal to send an old one again |
| API | `Webhooks` takes the message, and `Shop.ReceiveAsync` updates the order |
| PayPal part | `PayPalWebhooks` checks if a message is real, and makes the webhook at the start |
| Database | The number of each event, so the same one is used only once |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

| Without webhooks | With webhooks |
| --- | --- |
| The shop must ask PayPal again and again | PayPal says it once, when it happens |
| A refund on the website of PayPal stays unknown until somebody opens the order | The order changes by itself |

## 2. The steps

1. Something happens at PayPal, such as a payment.
2. PayPal sends a message to `/api/webhooks/wallet`, or to `/api/webhooks/cards` for the seller in the United States.
3. The backend looks for the order. For an order that it does not know, it answers 200 and forgets the message.
4. The backend asks PayPal if it really sent this message.
5. The backend saves the message, and then reads the order at PayPal.
6. The backend answers 200. For every other answer, PayPal [tries again](https://developer.paypal.com/api/rest/webhooks/rest/), up to 25 times in 3 days.

The log shows the message with "PayPal sent" on the left and "We answered" on the right. The filter has its own entry for webhooks.

## 3. Who sent it?

The address has no sign-in, because PayPal cannot sign in. So anybody can send something there. PayPal signs each message, and five headers belong to the signature.

The backend sends the message and these headers back to PayPal, with [`verify-webhook-signature`](https://developer.paypal.com/docs/api/webhooks/v1/). Only the answer `SUCCESS` counts. The message must go back exactly as it arrived. If a program reads it and writes it again, a changed space or letter can make the check fail.

The button "Send a fake message" shows this. The page sends a message that says that your newest order was refunded. PayPal answers `FAILURE`, and the shop refuses it with 400.

A shop can also check the signature by itself, with the certificate of PayPal. This saves one call for each message, but needs more code.

## 4. An event is only a hint

The backend does not believe what the message says about the money. It reads the order at PayPal, and takes over what is true now. This solves three problems at once:

| Problem | Why it does no harm |
| --- | --- |
| The same event arrives twice | Its number is saved, so the second one is only counted |
| Events arrive in the wrong order | The order is always read as it is now |
| PayPal is away while the shop works on an event | The event stays open, and the shop answers with an error. PayPal sends it again |

"Send again" on the page lets PayPal send an old event a second time. The list then says "sent 2 times, and used once". This does not work in the first minutes, because PayPal [does not resend](https://github.com/paypal/paypal-rest-api-specifications) a notification that it still counts as pending. It answers 202 also then, and nothing arrives.

## 5. Missed events

PayPal has a [list of its events](https://developer.paypal.com/api/webhooks/v1/webhooks-events-list). The button "Ask PayPal for missed events" reads the last day, and works on what is new. This also works on a developer computer, which PayPal cannot call.

A new event is not in this list at once. In our test, it took about two minutes.

These events need no signature, because the shop asked PayPal itself. The list has the events of every visitor, so the log shows the call, and hides the list. The events of your own orders are in the log one by one.

## 6. Setup

There is nothing to type. When the shop starts with a public address, it looks for its webhook at both sellers, and creates a missing one. On a developer computer, it creates nothing.

The two shops of the demo use the same sellers, so the online shop also gets the events of the local one. It does not know these orders, and forgets them.

## 7. Rules and test cases

Rules: BR-032 and BR-033.

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-006-01 | A paid order | The seller refunds a part on the website of PayPal, and the event arrives | The order is partly refunded |
| TC-006-02 | A bank payment, and the buyer closed the browser | The event arrives | The order is paid, with its email and its packing task |
| TC-006-03 | A wrong signature, missing headers, or a text that is not one event | It is sent to the shop | It is refused, and nothing changes |
| TC-006-04 | An event | It arrives three times, two of them at the same moment | It is counted three times, and used once |
| TC-006-05 | PayPal cannot be asked about the order | The event arrives | The shop answers with an error. The next try works |
| TC-006-06 | Events that nobody received | The buyer asks for them | The own ones arrive, and those of other people do not |
| TC-006-07 | An event of another buyer | Somebody looks at it, or wants it again | It does not exist for them |
| TC-006-08 | An event of another shop | It arrives | The answer is 200, and it is not kept |
| TC-006-09 | The shop is online | It starts twice | Each seller has one webhook |
| TC-006-10 | A shop on a developer computer | It starts, or gets a message | It creates no webhook, and accepts nothing that it cannot check |

## 8. What it does not do

- It does not take the money when the buyer approved the order and then closed the page. The order says "Ready to capture", and the buyer can finish it.
- It sends no email of its own about a refund on the website of PayPal.
- It handles events about payments, reservations and refunds. [Disputes](sc-007-disputes.md) and [subscriptions](sc-008-subscriptions.md#5-the-webhooks) have their own pages.
- It keeps every event, and never deletes old ones.
- The fetch reads at most the newest 100 events of each seller.

**Next page:** [SC-007 Disputes](sc-007-disputes.md).
