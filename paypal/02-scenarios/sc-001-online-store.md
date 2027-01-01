# SC-001: online store

Version 1.0 | January 2027 | Status: first version.

A buyer pays for a product with PayPal, and the seller gets the money at once. Afterwards the staff of the seller can add a tracking number, or give all or part of the money back.

## The use case

> Maya sells coffee mugs: "I want a pay button. And when a mug is broken, I want to give the money back."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| The API sets the price | taking it from the page | Anybody can change what a browser sends |
| Create the order first, and take the money in a second call | one step in the browser | The shop knows the order before money moves, so a lost answer can be checked |
| Two people for a refund | one button | No staff member can send money out alone |

## How I built it

| Part | What it does |
| --- | --- |
| Website | The PayPal button. It sends the product and the quantity, and opens the PayPal window |
| API | `Shop.CreateAsync` and `Shop.FinishAsync` check the person, set the price and save each step |
| PayPal part | `PayPalGateway` creates and captures the order, sends refunds and adds the tracking number |
| Database | The order, its refunds and its parcels. A unique key stops a second order from a double click |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

This is the most common way to use PayPal, and the other scenarios build on it. It shows three things:

- **Pay now:** one product, one PayPal button, one payment.
- **Refund:** a part of the money, or everything that is left.
- **Track:** a tracking number on the paid order.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Buyer | Chooses a product and approves the payment in the PayPal window |
| Cashier | Looks at the order and prepares refunds |
| Shipping | Adds the tracking number |
| Administrator | Approves refunds |
| Frontend | Shows the products, the button, the order and the log |
| Backend | Sets the price and sends every request to PayPal |
| PayPal | Asks the buyer to agree, moves the money and keeps the order |

Everybody signs in first, as [SC-019](sc-019-account-and-emails.md) describes. [SC-021](sc-021-roles-and-order-work.md) describes the roles.

## 3. What must be true before

- The [sandbox setup](../03-reference/03-sandbox-setup.md) is finished.
- The demo user is signed in.
- The buyer has a Personal test account with enough test money. The page lends one, the [test buyer](sc-019-account-and-emails.md#the-test-buyer).

## 4. The steps

### Pay now

1. The buyer chooses a product and a quantity from 1 to 10.
2. The buyer clicks the PayPal button. The frontend sends the product and the quantity, but no price.
3. The backend looks up the price, calculates the total and creates an order at PayPal.
4. The PayPal window opens. The buyer signs in and approves the payment.
5. The frontend tells the backend that the buyer approved.
6. The backend captures the order. Only now does the money move.
7. The page shows the order with the state that PayPal reported.

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Sam pays for a mug. Create the order: 1, Sam to Website: clicks PayPal; 2, Website to API: one mug, no price; 3, API to PayPal: create order, $12.50; 4, PayPal to API: order number; 5, API to Website: order number. Sam agrees: 6, Website to PayPal: opens the window; 7, Sam to PayPal: agrees; 8, PayPal to Website: Sam agreed. Take the money: 9, Website to API: take the money; 10, API to API database: saves "I start now"; 11, API to PayPal: capture; 12, PayPal to API: COMPLETED; 13, API to API database: order paid + messages; 14, API to Website: paid; 15, Website to Sam: "Paid".](../story/images/seq-pay.png)

### Delivery chosen in the PayPal window

The delivery is free by default. With the choice "The buyer chooses in the PayPal window", the price follows the address:

| Country | Standard | Express |
| --- | --- | --- |
| Philippines | $3.00 | $8.00 |
| United States, Canada, Britain, Belgium, Austria, Singapore, Japan | $12.00 | $25.00 |
| Every other country | Refused | Refused |

1. The backend creates the order with both ways to deliver, and the price for the Philippines.
2. The buyer signs in at PayPal. PayPal tells the page the country, or the way to deliver that the buyer chose.
3. The page asks the backend. The backend looks up the price, and changes the total at PayPal. PayPal's window waits for this.
4. For a country without delivery, the backend refuses, and the window asks for another address.
5. After the buyer agreed, the backend reads the order at PayPal again. It takes the money only when the delivery price belongs to the address that PayPal has.

Step 5 is needed because the country comes through the browser, and a browser can lie.

PayPal can also [call the backend itself](https://developer.paypal.com/docs/checkout/standard/customize/shipping-module/). The demo does not use this, because PayPal cannot reach a backend on a developer computer.

### Refund

1. A cashier opens the paid order. The page shows what was paid and what was already given back.
2. They type an amount, or leave it empty for everything that is left at that moment. A note to the buyer is optional.
3. An administrator approves it. The backend checks the amount and asks PayPal for the refund.
4. The page reads the order again and shows the new state.

### Track

1. The tracking number comes from the shipping step, or shipping staff type it by hand.
2. The backend adds it to the order at PayPal.
3. The page shows the tracking number on the order.

## 5. PayPal calls

| Step | Call |
| --- | --- |
| Create the order | `POST /v2/checkout/orders` with the intent `CAPTURE` |
| Change the delivery and the total | `PATCH /v2/checkout/orders/{id}` |
| Take the money | `POST /v2/checkout/orders/{id}/capture` |
| Read the order | `GET /v2/checkout/orders/{id}` |
| Refund | `POST /v2/payments/captures/{capture_id}/refund` |
| Add tracking | `POST /v2/checkout/orders/{id}/track` |

A refund uses the number of the **capture**, not the number of the order. The [API page](../03-reference/02-api-calls-and-webhooks.md) has the details, and [payment states](../03-reference/01-payment-states.md) explains the answers.

## 6. When something goes wrong

| When | What happens |
| --- | --- |
| The buyer closes the PayPal window | Nothing is captured. The page says that the payment was canceled, and the buyer can try again |
| PayPal declines the way to pay (`INSTRUMENT_DECLINED`) | The page asks the buyer to choose another way to pay. PayPal [recommends](https://developer.paypal.com/docs/checkout/standard/customize/handle-funding-failures/) to start the approval again |
| The capture is `PENDING` | The page says that the payment is waiting. It does not say "paid" |
| The buyer approved, but the capture got no answer | The order can be opened again from the list "Your orders". If it is still `APPROVED`, the capture can be sent again. After a restart, the API asks PayPal by itself |
| A refund got no answer | The same request is sent again with the same idempotency key, so the money goes back once |
| The refund is higher than what is left | PayPal refuses it, and the page shows the reason |
| The client ID or the secret is missing | The page explains how to finish the setup |

## 7. Rules and test cases

Rules: BR-001 to BR-011, and BR-031. Their full text is on the [rules page](../03-reference/04-rules.md).

These cases say what must be true. The [test results](../04-delivery/02-test-results.md) say what was tried.

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-001-01 | A coffee mug costs $12.50 | The buyer orders 2 and approves | The payment is $25.00, and the page shows the state from PayPal |
| TC-001-02 | The PayPal window is open | The buyer closes it | Nothing is captured, and the buyer can try again |
| TC-001-03 | Somebody adds a price of $0.01 to the request | The order is created | The backend ignores it and uses its own price |
| TC-001-04 | The quantity is 0 or 11, or the product does not exist | The order is requested | It is refused, and PayPal is not called |
| TC-001-05 | A payment of $25.00 is complete | A refund of $10.00 is approved | $10.00 goes back, and the payment is partly refunded |
| TC-001-06 | $10.00 of $25.00 was refunded | A refund without an amount is approved | $15.00 goes back, and the payment is fully refunded |
| TC-001-07 | $15.00 is left on the payment | A refund of $20.00 is approved | PayPal refuses it, and nothing goes back |
| TC-001-08 | The amount is 0, negative or has three decimals | Staff prepare the refund | It is refused, and PayPal is not called |
| TC-001-09 | A refund was sent, and the answer was lost | The administrator clicks again | The same key is used, and only one refund exists |
| TC-001-10 | PayPal answers `INSTRUMENT_DECLINED` | The order is captured | The order is not shown as paid, and the buyer can choose another way to pay |
| TC-001-11 | PayPal answers that the capture is `PENDING` | The page shows the order | It says "waiting", not "paid" |
| TC-001-12 | A payment is complete | Staff add a tracking number | The number is on the order at PayPal |
| TC-001-13 | The credentials are missing | The page opens | It explains the setup, and shows no technical error |
| TC-001-14 | Several calls were made | The log is opened | Each call is there with its debug ID. The secret and the access token are not |
| TC-001-15 | The buyer chooses the delivery | They change the country and the way to deliver | The total follows, and a full refund gives the delivery back too |
| TC-001-16 | The parcel should go to France | PayPal reports the country | It is refused, and the order does not change |
| TC-001-17 | The browser says Philippines, and PayPal has another address | The order is captured | It is refused, and nothing is charged |
| TC-001-18 | Another buyer, or an order with free delivery | The delivery is changed | It is refused |
| TC-001-19 | The PayPal window is open | The buyer changes the address and the way to deliver there | The window shows the new total |

## 8. What it does not do

- There is no basket. One order has one product.
- It does not decide the size of a separate PayPal window. When a browser blocks such a window, PayPal shows a box in the page, and the demo makes this box as high as the screen allows.
- There is no stock and no tax. Only a normal PayPal payment can have a delivery price: not Pay Later, Charge later, cards, Venmo or bank payments.
- The email about the payment shows the total, but not the delivery as its own line.
- On a developer computer, the demo does not notice by itself when something changes at PayPal. Online, a [webhook](sc-006-webhooks.md) tells it.
- The email that PayPal could send about the tracking number is switched off.
- It does not show what happens after the payment. The email, the packing and the shipping belong to [SC-020](sc-020-when-a-step-fails.md). Shipping staff can still add a tracking number by hand.

**Next page:** [SC-002 Hold the money and charge later](sc-002-charge-later.md).
