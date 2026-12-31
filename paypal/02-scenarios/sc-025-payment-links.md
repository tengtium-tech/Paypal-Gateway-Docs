# SC-025: Payment links and buttons

Version 1.0 | January 2027 | Status: first version.

A seller on social media has no shop. They make a link, share it, and everybody who has it can buy.

## The use case

> A seller on social media calls Noah: "I have no website. I only have followers."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal has the page to pay | building a small shop | The seller needs only a link |
| Read each sale at PayPal | believing the message about it | A message could name the wrong link |
| Change the price of the same link | making a new link | The old one is already shared |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The check of each webhook is left out here. It is on the page [Webhooks](sc-006-webhooks.md).

![UML sequence diagram, Sell with a link. Make the link: 1, Maya to Website: product and price; 2, Website to API: new link; 3, API to API database: saves it; 4, API to PayPal: create the link; 5, PayPal to API: address of the link; 6, API to API database: saves the address; 7, API to Website: the link. Somebody buys: 8, Maya to Customer: shares the link; 9, Customer to PayPal: opens it and pays; 10, PayPal to API: webhook: a sale; 11, API to PayPal: read the payment; 12, PayPal to API: the payment; 13, API to PayPal: read the order; 14, PayPal to API: how many; 15, API to API database: saves the sale.](../story/images/seq-links.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | Makes the link, copies it, and shows its sales |
| API | `Shop.CreateLinkAsync`, `ChangePriceAsync` and `StopLinkAsync` |
| PayPal part | `ISellByLink`. The webhook also asks for the events about links |
| Database | The link and its sales. An old sale keeps its price |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

In all other scenarios, the buyer comes to a website of the seller. Here, PayPal has the page: with the product, the quantity, the size, the address and the payment. The seller only shares a link.

## 2. The steps

1. The seller opens the tab "Payment links", chooses a product, and sets a price from $1.00 to $500.00.
2. The shop creates the link at PayPal. The seller copies it, or copies a button for a website.
3. Buyers open the page of PayPal, choose how many, and pay. One link can be paid many times.
4. PayPal tells the shop about each sale, and the sale appears under the link.
5. The seller can change the price. The link stays the same, and earlier sales keep their price.
6. The seller can stop the link for ever. The sales stay in the list.

| Step | Call |
| --- | --- |
| Create the link | `POST /v1/checkout/payment-resources` |
| Change the price | `PUT /v1/checkout/payment-resources/{id}`, with the whole link again |
| Stop the link | `DELETE /v1/checkout/payment-resources/{id}` |
| Read a sale | `GET /v2/payments/captures/{id}`, then `GET /v2/checkout/orders/{id}` |

## 3. How the shop learns about a sale

Nobody calls our backend when a link is paid. The only sign is a message of PayPal:

| Event | When |
| --- | --- |
| `CHECKOUT.PAYMENT-RESOURCE.PAYMENT-COMPLETED` | Somebody paid |
| `CHECKOUT.PAYMENT-RESOURCE.PAYMENT-ON-HOLD` | Somebody paid, and PayPal still checks it |

The shop takes only the number of the payment from the message. It reads the amount, the quantity, the size and the state at PayPal. The order there also names the link (`item_id`), so a message cannot give a link the money of something else.

Two things to know:

- **The webhook must ask for these events.** In the sandbox, in December 2026, a sale with a link did not send the normal `PAYMENT.CAPTURE.COMPLETED`. Without the events above, the shop hears nothing.
- **PayPal sends no message when it lets a held payment go.** So a waiting sale has the button "Ask PayPal again".

A developer computer cannot receive messages. There, the button "Look for new sales" fetches them. They can be some minutes late.

## 4. What PayPal refuses

These are answers of the sandbox, in December 2026. Both sellers of the demo may use payment links.

| What we sent | Answer |
| --- | --- |
| `Content-Type: application/json; charset=utf-8` | `INVALID_PARAMETER_SYNTAX`. It must be `application/json` alone |
| A return address with `http`, such as `localhost` | `INVALID_URL_FORMAT`. So the demo sends none, and the buyer sees the page of thanks of PayPal |
| The same request key twice | The same link, not a second one |
| A deleted link | `RESOURCE_NOT_FOUND`, so stopping it twice does no harm |

## 5. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-025-01 | A seller | They create a link | They get an address at PayPal. The page has the sizes, and asks for an address only for a parcel |
| TC-025-02 | A link | Two people pay, and one message comes twice | There are two sales, with the amounts from PayPal |
| TC-025-03 | Two sellers | A message names the link of one and the payment of the other | Nothing is added |
| TC-025-04 | A link with a sale | The seller changes the price | The address stays, and the sale keeps its price |
| TC-025-05 | A link with a sale | The seller stops it, and the answer gets lost | The second click works. The sale stays |
| TC-025-06 | One click that arrives several times | The shop gets it | There is one link |
| TC-025-07 | A sale that PayPal checks | PayPal lets it go, and later the money goes back | The sale shows each state |
| TC-025-08 | Another visitor, or staff | They look at the link, or change it | The shop refuses it |
| TC-025-09 | A sale | A cashier opens the reports | The sale is there, with its fee |
| TC-025-10 | The webhook of the shop | It connects | It asks for the events of payment links |

## 6. What it does not do

- It has no packing or shipping. The seller works alone, and finds the address in the order at PayPal.
- It cannot give money back. The seller does this on the website of PayPal, and the shop then shows it.
- It makes no QR code, because this part of PayPal has none. [Invoices](sc-010-invoices.md) have one.
- It has no tax, no shipping price and no price for each size. PayPal can do these.

**Next page:** [SC-026 Pay in the store](sc-026-pay-in-the-store.md).
