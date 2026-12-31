# SC-026: Pay in the store

Version 1.0 | January 2027 | Status: first version.

A coffee bar takes PayPal at the counter. The customer scans a QR code with their phone, and pays there.

## The use case

> A coffee bar calls Noah: "My customers stand at the counter."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Only the counter says "Paid" | the phone of the customer | Agreed is not paid, and a phone can show any picture |
| The counter asks PayPal every few seconds | waiting for a webhook | A webhook needed 9 to 18 seconds, which is long at a counter |
| Draw the QR code myself | a service on the internet | Nobody else sees the address of the payment |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, A QR code at the counter. Show the code: 1, Maya to Website: one coffee; 2, Website to API: new sale; 3, API to PayPal: create order; 4, PayPal to API: link to pay; 5, API to Website: link to pay; 6, Website to Customer: QR code on the screen. The customer agrees: 7, Customer to PayPal: scans it, and agrees. Every 3 seconds: 8, Website to API: did they agree?; 9, API to PayPal: read the order; 10, PayPal to API: APPROVED; 11, API to Website: yes. Take the money: 12, Website to API: take the money; 13, API to PayPal: capture; 14, PayPal to API: COMPLETED; 15, API to Website: paid.](../story/images/seq-counter.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The counter with the QR code, and a page of thanks for the phone |
| API | `Shop.SellAtCounterAsync` creates the order, and takes the money when the customer has agreed |
| PayPal part | The same order, with an address to come back to |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The buyer and the seller stand in front of each other, but they use two devices. The screen on the counter shows the code, and the phone of the customer pays. The customer has no account in the shop, and the shop has no card reader.

## 2. The steps

1. The seller opens the tab "In store", chooses from the menu, and clicks "Show the code".
2. The shop creates an order at PayPal, and shows its payment page as a QR code.
3. The customer scans the code. The page of PayPal opens on their phone, and they agree.
4. The counter asks PayPal every 3 seconds. When the customer has agreed, it takes the money.
5. The counter says "Paid", and the seller hands over the coffee.

| Step | Call |
| --- | --- |
| Create the order | `POST /v2/checkout/orders`, with a return address |
| Get the code | The link `payer-action` in the answer. Our website draws the QR code, so no other service sees it |
| Look if the customer agreed | `GET /v2/checkout/orders/{id}` |
| Take the money | `POST /v2/checkout/orders/{id}/capture` |

## 3. Decisions

- **Agreed is not paid.** PayPal takes no money until we capture. So the phone says "Thank you, look at the counter", and only the counter says "Paid".
- **The counter asks, and does not wait for a webhook.** In the sandbox, a message needed from 9 to 18 seconds. That is long for a customer who waits. The page stops asking after 10 minutes, and has the button "Look again".
- **The log shows equal answers once.** Otherwise, one waiting customer would fill it.
- **No money is taken when nobody looks.** When the seller goes on to the next customer, an old code can still be agreed to, but it is not charged. "Show the code again" goes on with that sale.
- **It is an order without a parcel.** So refunds by two people, disputes, webhooks and reports work without new code.
- **The shop sends no email.** It does not know the customer.

## 4. The card reader

PayPal has a card reader for stores. We found no test reader for the sandbox, so the page only plays its steps. It sends nothing to PayPal, and saves no sale.

## 5. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-026-01 | The menu | The seller asks for a code | It opens the payment page of PayPal, with the right price and no address |
| TC-026-02 | A quantity or a product that is not allowed | The seller asks for a code | The shop refuses it, and asks PayPal nothing |
| TC-026-03 | A code | The customer agrees, and two screens see it | The money is taken once |
| TC-026-04 | A paid sale | Staff look at it | Nothing can be packed, shipped or canceled, and no email is sent |
| TC-026-05 | A paid sale | Two people of the staff give money back | The customer gets it |
| TC-026-06 | One click that arrives several times | The shop gets it | There is one code |
| TC-026-07 | Another visitor, or staff | They look at the sale, or make one | The shop refuses it |
| TC-026-08 | A code that waits | The counter asks many times | The log has one line for each different answer |

## 6. On this computer

A phone can scan and pay, because the page belongs to PayPal. After the payment, the phone cannot open our page of thanks: its address is `localhost`, which is the phone itself. The counter still says "Paid". Online, both work.

## 7. What it does not do

- It sells one kind of product at a time, without a tip.
- A code belongs to one sale. A printed code for every customer is a [payment link](sc-025-payment-links.md), but then the customer types the quantity.

**Next page:** [SC-014 Fastlane](sc-014-fastlane.md).
