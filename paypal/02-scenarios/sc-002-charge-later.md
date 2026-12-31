# SC-002: Hold the money and charge later

Version 1.0 | January 2027 | Status: first version.

A buyer orders a mug. The shop reserves the money at once, but takes it only when the parcel leaves.

## The use case

> Maya makes each mug by hand: "I do not want to take the money before I ship."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Reserve the money, and take it when the parcel leaves | charging and refunding later | When the buyer cancels, nothing was charged, and nothing has to go back |
| Handing over the parcel takes the money | a separate button "charge" | Nobody can forget it, and nobody can ship without being paid |
| Warnings in the lists of staff | a limit that only PayPal knows | After three days, the bank of the buyer can refuse |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The packing is left out here. It is on the page [Roles and order work](sc-021-roles-and-order-work.md).

![UML sequence diagram, Reserve now, charge later. Reserve: 1, Sam to Website: clicks PayPal; 2, Website to API: one mug, charge later; 3, API to PayPal: create order, AUTHORIZE; 4, PayPal to API: order number; 5, API to Website: order number; 6, Sam to PayPal: agrees; 7, PayPal to Website: Sam agreed; 8, Website to API: reserve the money; 9, API to PayPal: authorize; 10, PayPal to API: reserved; 11, API to Website: "Reserved". The parcel leaves: 12, Sofia to Website: "Hand to shipper"; 13, Website to API: parcel leaves; 14, API to PayPal: capture; 15, PayPal to API: COMPLETED; 16, API to PayPal: tracking number; 17, PayPal to API: saved; 18, API to Website: paid and sent. Or Sam cancels before: 19, Sam to Website: cancels; 20, Website to API: cancel the order; 21, API to PayPal: void; 22, PayPal to API: the money is free.](../story/images/seq-later.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The lists "To pack" and "To ship", with the warnings, and the number of pieces in each parcel |
| API | `Shop.HandOverAsync` first takes the money, and then sends the tracking number |
| PayPal part | `ReserveAsync`, `ChargeAsync`, `ExtendAsync` and `ReleaseAsync`, one for each thing that can happen to reserved money |
| Database | The reservation, and one row for each parcel with its own charge |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

- **Reserve:** PayPal holds the money for the shop. The buyer still owns it.
- **Charge:** the shop takes the money when the shipper takes the parcel.
- **Charge in parts:** when only some pieces are ready, the shop sends these and charges only them.
- **Extend:** after three days, staff can ask PayPal to make the reserved money sure again.
- **Free the money:** if the order is canceled before that, nothing was charged. So there is no refund.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Buyer | Agrees in the PayPal window, and can cancel until the parcel leaves |
| Operations | Pack the parcel, extend the reservation, or cancel the order |
| Shipping | Hand the parcel to the shipper. This click takes the money |
| Backend | Reserves, charges, extends or frees the money at PayPal |
| PayPal | Holds the money |

## 3. How long PayPal holds the money

- The money is reserved for 29 days. The answer of PayPal contains the date, and the order page shows it.
- PayPal calls the first three days the [honor period](https://developer.paypal.com/payment-methods/auth-honor). In these days, taking the money is most likely to work. After them, the bank of the buyer can refuse.
- The shop should therefore ship within three days.
- After the three days, the shop can [extend](https://developer.paypal.com/checkout/extend-authorization) the reservation. PayPal checks the money again and gives a new number for it. Three new days start, but the 29 days do not get longer.

Staff see a warning in the lists "To pack" and "To ship", and on the order:

| When | Warning | What to do |
| --- | --- | --- |
| Less than one day of the three is left | "Ship within a day" | Ship it |
| The three days are over | "Extend the reservation" | Operations or an administrator open the order and extend it |
| The 29 days are over | "Reservation ended" | Cancel the order. The buyer has to order again |

## 4. The steps

### Reserve and charge

1. The buyer opens "Charge later", chooses the quantity and clicks the PayPal button.
2. The backend creates the order with the intent `AUTHORIZE`.
3. The buyer agrees in the PayPal window.
4. The backend reserves the money. The order says "Reserved", and the buyer gets an email.
5. Operations pack the parcel, as in [SC-021](sc-021-roles-and-order-work.md).
6. Shipping staff click "Hand to shipper". The backend first takes the money, and then sends the tracking number to PayPal.
7. The order says "Paid". The buyer gets one email about the payment and one about the parcel.

### Send and charge in parts

1. Operations choose how many pieces are in the parcel, for example 2 of 3, and click "Packed".
2. Shipping staff hand the parcel over. The backend takes only the money for these 2 pieces.
3. The order says "Reserved" and "2 of 3 sent", and is again in the list "To pack".
4. The next parcel goes the same way. The last one takes the rest of the money.

Every parcel has its own charge, tracking number and emails. If the rest is canceled, the buyer keeps and pays what was sent, and only the rest of the money becomes free.

PayPal refunds a charge, and not an order. So a refund over two charges becomes two refund requests, and each one needs its approval.

### Cancel before the parcel leaves

1. The buyer or operations cancel the order. Operations also give a reason.
2. The backend frees the money at PayPal at once.
3. The buyer gets an email that nothing was charged.

A refund needs two people, because money leaves the shop. Here the shop never had the money, so no second person has to approve.

After the money was taken, the order is like every other paid order. A parcel that comes back needs a refund.

## 5. The calls to PayPal

| Call | When |
| --- | --- |
| `POST /v2/checkout/orders` with `intent: AUTHORIZE` | The buyer clicks the button |
| `POST /v2/checkout/orders/{id}/authorize` | The buyer agreed |
| `POST /v2/payments/authorizations/{id}/capture` | A parcel leaves. `final_capture` is `false` when pieces are left |
| `POST /v2/payments/authorizations/{id}/reauthorize` | Staff extend the reservation |
| `POST /v2/payments/authorizations/{id}/void` | The order is canceled |

## 6. When something goes wrong

| When | What happens |
| --- | --- |
| PayPal refuses to reserve the money | The page says that nothing was charged. The buyer can try again |
| PayPal refuses the charge | The parcel stays in the list "To ship". Staff can try again, or cancel the order |
| The charge has to wait at PayPal (`PENDING`) | The parcel is not shipped, and the order leaves the list "To ship". It is in "All orders" with "Do not ship yet". When somebody opens it after the money has arrived, it is back in "To ship" |
| The answer to a charge gets lost | Staff click again. The same key is used, so the money is taken once |
| The answer to a cancellation gets lost | The order stays canceled. The backend looks again every 30 seconds until the money is free |
| The answer to an extension gets lost | Staff click again. The same key is used, so it is extended once |
| A parcel was charged, but not sent, and the order is canceled | The money of this parcel is refunded, and the rest becomes free |
| The buyer cancels while the parcel is handed over | Only one of the two works. The order is either charged or canceled |

## 7. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-002-01 | The buyer agreed in the PayPal window | The backend reserves the money | The order says "Reserved", nothing is charged, and there is one packing task |
| TC-002-02 | A reserved order is ready to ship | It is handed to the shipper, twice | The money is taken once, and then the tracking number is sent |
| TC-002-03 | A reserved order is not shipped | The buyer cancels it | The money is free, and there is no refund |
| TC-002-04 | A reserved order is not shipped | Operations cancel it | The money is free, and nobody has to approve |
| TC-002-05 | PayPal refuses the charge | The parcel is handed over | The parcel stays in the store, and a later try works |
| TC-002-06 | The charge has to wait | The parcel is handed over, and again after the money has arrived | First it is not shipped. Then it is shipped, without a second charge |
| TC-002-07 | An answer of PayPal gets lost | The same click is done again | The money is reserved once and taken once |
| TC-002-08 | PayPal does not answer when the money should be freed | The backend looks again | The money is free |
| TC-002-09 | A reserved order is ready to ship | The buyer cancels while staff hand it over | Exactly one of the two works |
| TC-002-10 | PayPal refuses to reserve the money | The buyer tries again | The order is reserved |
| TC-002-11 | Three pieces are reserved | Two are sent, and then one | Each parcel takes only its own money |
| TC-002-12 | A part was sent | The rest is canceled | The charge stays, and only the rest becomes free |
| TC-002-13 | An order has two charges | A refund is larger than one of them | There are two refund requests, one for each charge |
| TC-002-14 | The answer to the charge of a part gets lost | The same click is done again | The money is taken once |
| TC-002-15 | A parcel was charged, but not sent | The order is canceled | The charge is refunded, and the rest becomes free |
| TC-002-16 | A part is ready to ship | It is handed over twice at the same time | One part is charged and sent |
| TC-002-17 | An order was paid at once | Staff try to pack only a part | It is refused |
| TC-002-18 | An order is reserved | Staff extend it, before and after the three days | Before, it is refused. After, three new days start |
| TC-002-19 | The answer to an extension gets lost | The same click is done again | The reservation is extended once |
| TC-002-20 | The 29 days are over | Staff extend the reservation | It is refused |

## 8. What it does not do

- An order that is paid at once cannot be sent in parts.
- When a parcel of an order with several charges comes back, "Came back" is refused. A cashier prepares the refund for it.
- The warning is only on the staff page. No email is sent to staff.
- PayPal lets a shop charge up to 115% of the reserved money, for example for a higher shipping cost. The demo never takes more than the total.

**Next page:** [SC-003 Pay Later](sc-003-pay-later.md).
