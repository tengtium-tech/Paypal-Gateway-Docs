# SC-024: Donations

Version 1.0 | January 2027 | Status: first version.

A visitor gives money to an animal shelter, and chooses the amount.

## The use case

> An animal shelter calls Noah: "People want to give any amount."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| A donation is an order without a parcel | a separate system | Refunds, disputes and reports work at once |
| A normal order with the category "donation" | the Donate SDK of PayPal | The API takes the money itself, and does not have to believe the browser |
| Limits of $1 and $500 | any number | A typing mistake should not become a large gift |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Give to the animals. Create the donation: 1, Visitor to Website: $25, for food; 2, Website to API: the donation; 3, API to PayPal: create order, DONATION; 4, PayPal to API: order number; 5, API to Website: order number. Agree: 6, Visitor to PayPal: agrees; 7, PayPal to Website: the visitor agreed. Take the money: 8, Website to API: take the money; 9, API to PayPal: capture; 10, PayPal to API: COMPLETED; 11, API to Website: paid; 12, Website to Visitor: "Thank you". Say thank you: 13, API to Broker + worker: payment received; 14, Broker + worker to Visitor: email.](../story/images/seq-donation.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | Three amounts, a free field, and the button "Donate" |
| API | `Shop.DonateAsync` checks the amount. This is the only page where the buyer sets the price of an order |
| PayPal part | The same order, with the category `DONATION` |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

In a shop, the shop knows the price. Here, the visitor decides it. Nothing is sent, so there is no address and no parcel.

## 2. The steps

1. The visitor opens the tab "Donations", and chooses what the gift is for: food, the animal doctor, or new homes.
2. They choose $10, $25 or $50, or type an amount from $1.00 to $500.00.
3. They click PayPal's button "Donate", and agree in the window of PayPal.
4. The shop takes the money, and thanks the giver on the page and by email.

| Step | Call |
| --- | --- |
| Create the donation | `POST /v2/checkout/orders`, with the category `DONATION` for the item |
| Take the money | `POST /v2/checkout/orders/{id}/capture` |

## 3. A donation is an order without a parcel

The shop saves a donation as an order. So everything that works for the money of an order works here too: [refunds with two people](sc-021-roles-and-order-work.md), [webhooks](sc-006-webhooks.md), [disputes](sc-007-disputes.md) and [reports](sc-012-reports.md).

The difference is the parcel. There is no packing task and no shipping, and staff cannot add a tracking number. The buyer cannot cancel a donation. Staff can give the money back.

## 4. Why we do not use the Donate SDK

PayPal also has a separate [Donate SDK](https://developer.paypal.com/sdk/donate/). There, the seller first makes a button on the website of PayPal. The result comes back to the browser, and the page does not say how a server can check it.

A browser can be changed, so the shop would not know if the money is real. With an order, the backend takes the money itself, and it knows the result.

## 5. Not every seller may do this

PayPal must allow a seller to take donations. In the sandbox, in December 2026:

| Seller | Answer of PayPal |
| --- | --- |
| Philippines | Refused: `PERMISSION_DENIED_FOR_DONATION_ITEMS` |
| United States | Accepted |

So the donations of the demo go to the seller in the United States. A live account must ask PayPal first.

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-024-01 | A visitor | They give $7.35 | PayPal gets this amount as a donation, without an address, for the seller in the United States |
| TC-024-02 | A visitor | They send less than $1.00, more than $500.00, or an unknown cause | The shop refuses it, and does not ask PayPal |
| TC-024-03 | A donation | Staff try to pack or ship it, or the giver cancels it | The shop refuses it. Only the email is made |
| TC-024-04 | A donation | Two people give a part back | The money goes back from the right seller |
| TC-024-05 | One click that arrives four times | The shop gets it | There is one donation |
| TC-024-06 | Two visitors, and staff | One looks at the donation of the other, or staff give | The shop refuses it. A product cannot be sold as a donation |
| TC-024-07 | A paid donation | The worker runs | The giver gets a thank-you by email |

## 7. What it does not do

- It has no monthly gift. [Subscriptions](sc-008-subscriptions.md) show how this works.
- It gives no paper for the tax office.
- It shows no total of all gifts, because each visitor sees only their own data.

**Next page:** [SC-025 Payment links and buttons](sc-025-payment-links.md).
