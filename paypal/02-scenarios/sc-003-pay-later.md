# SC-003: Pay Later

Version 1.0 | January 2027 | Status: first version.

A buyer wants a desk lamp, but not pay for it at once. PayPal lends them the money, and the shop gets all of it immediately.

## The use case

> Maya sells a lamp too: "It is expensive. Can people pay in parts?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Ask PayPal if there is an offer, and only then show the button | showing it to everybody | PayPal decides by country and buyer. A button that does not work loses a customer |
| Show only the text of PayPal | writing my own | It is an offer of a loan, and PayPal allows only its own words |
| Treat it as a normal order | a special kind of order | The shop gets all the money at once, so nothing else changes |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Pay Later. Is there an offer?: 1, Sam to Website: opens "Pay Later"; 2, Website to PayPal: offer for this buyer?; 3, PayPal to Website: yes, and the message. Create the order: 4, Sam to Website: clicks Pay Later; 5, Website to API: one mug; 6, API to PayPal: create order; 7, PayPal to API: order number; 8, API to Website: order number. Sam agrees: 9, Website to PayPal: opens the window; 10, Sam to PayPal: chooses a plan, agrees; 11, PayPal to Website: Sam agreed. Take the money: 12, Website to API: take the money; 13, API to PayPal: capture; 14, PayPal to API: COMPLETED; 15, API to Website: paid, full amount.](../story/images/seq-paylater.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | Asks with `findEligibleMethods`, and shows the message and the Pay Later button |
| API | Nothing new. The same requests as for the PayPal button |
| PayPal part | Nothing new. The same order and the same capture |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

- **The offer:** the page asks PayPal if this buyer can pay later, and shows the button only then.
- **The message:** PayPal's own text says what the parts would be, for example four payments. It changes with the price.
- **The payment:** for the shop, it is a normal order. It is paid, packed, canceled and refunded like every other order.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Buyer | Chooses the quantity, and agrees to the parts in the PayPal window |
| Frontend | Asks PayPal if the offer exists, and shows its message and its button |
| Backend | Creates and captures the order, as in [SC-001](sc-001-online-store.md) |
| PayPal | Decides who gets the offer, pays the shop and collects the parts from the buyer |

## 3. What must be true before

PayPal [offers Pay Later](https://developer.paypal.com/docs/checkout/pay-later/) in eight countries. In each one, the offer is different.

| In the United States | Value |
| --- | --- |
| Pay in 4 | Four payments, one every two weeks, for $10 to $2,000 |
| Pay Monthly | 3, 6, 12 or 24 months, for $49 to $10,000 |
| Seller | Based in the United States |
| Currency | US dollar |

**This works only in the sandbox for our seller.** The seller of this demo is in the Philippines, and a real shop there cannot offer Pay Later. A real shop needs a PayPal business account in one of the eight countries.

In the sandbox, the setting `testBuyerCountry` of the JavaScript SDK pretends that the buyer is in the United States, and PayPal then makes the offer. This setting does not exist outside the sandbox.

The setting only makes the button appear. The plans appear in the PayPal window when the buyer who signs in there has an account in the United States. The [test buyer](sc-019-account-and-emails.md#the-test-buyer) that the page shows has one. The [sandbox setup](../03-reference/03-sandbox-setup.md#the-country-of-the-test-accounts) says how to make your own.

## 4. The steps

1. The buyer opens "Pay Later". The page says where the test buyer lives, and this can be changed.
2. The page asks PayPal with `findEligibleMethods` if the offer exists.
3. The page shows the message of PayPal and the Pay Later button.
4. The buyer clicks the button. The backend creates the order, and the PayPal window opens.
5. The buyer chooses a plan and agrees. For Pay Monthly, PayPal also asks for a birth date, the last four digits of the social security number, and the income. In the sandbox, invented values work. The shop never sees them.
6. The backend captures the order.
7. The page shows the order as paid, with the full amount.

## 5. When something goes wrong

| When | What happens |
| --- | --- |
| PayPal makes no offer to this buyer | There is no button. The page says that the buyer can pay at once |
| PayPal does not answer the question | The page says so, and asks to reload it |
| The buyer who signs in gets no plan from PayPal | The window shows only the other ways to pay. The order is then a normal payment |
| The buyer closes the PayPal window | Nothing is charged |
| PayPal refuses the loan while the buyer applies | This stays inside the PayPal window. The shop is not told and charges nothing. We could not make the sandbox do this |
| PayPal declines when the shop takes the money (`INSTRUMENT_DECLINED`) | The page says that nothing was charged, and asks for another way to pay, as in [SC-001](sc-001-online-store.md) |

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-003-01 | The test buyer lives in the United States | The page opens | The message and the button of Pay Later appear |
| TC-003-02 | The test buyer lives in the Philippines | The page opens | There is no button, and the page says why |
| TC-003-03 | The message is visible | The quantity changes | The message shows the parts of the new total |
| TC-003-04 | A buyer account in the United States | The buyer chooses a plan and agrees | The order is paid with the full amount |
| TC-003-05 | An order paid with Pay Later | The full amount is refunded | PayPal gives the money back, as for every order |
| TC-003-06 | A buyer with an income of $100 a year | They apply for Pay Monthly | PayPal refuses, and the shop charges nothing |
| TC-003-07 | An approved loan that is not used yet | The buyer closes the PayPal window | Nothing is charged |
| TC-003-08 | PayPal answers `INSTRUMENT_DECLINED` | The order is captured | The page asks for another way to pay, and the order is not paid |

## 7. What it does not do

- It does not show the plan on the order. The answer of PayPal to the shop does not name it.
- It does not write its own text about the parts. These are offers of a loan, and PayPal allows only its own text.
- It does not follow the parts that the buyer pays later. This is between the buyer and PayPal.

**Next page:** [SC-004 Pay with a card](sc-004-cards.md).
