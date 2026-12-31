# SC-022: Venmo

Version 1.0 | January 2027 | Status: first version.

A buyer in the United States wants a coffee mug, and pays with Venmo. Many people there use this app to pay their friends.

## The use case

> Maya sells to the United States: "They all ask for Venmo."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Let PayPal say if Venmo is possible | deciding by the country | PayPal knows the seller, the buyer and the device |
| A normal order with another button | a new kind of payment | Refunds, parcels and webhooks work without new code |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Pay with Venmo. Is it offered?: 1, Website to PayPal: Venmo for this buyer?; 2, PayPal to Website: yes. Create the order: 3, Sam to Website: clicks Venmo; 4, Website to API: one mug; 5, API to PayPal: create order; 6, PayPal to API: order number; 7, API to Website: order number. Sam agrees: 8, PayPal to Venmo: opens Venmo; 9, Sam to Venmo: agrees; 10, Venmo to PayPal: Sam agreed; 11, PayPal to Website: Sam agreed. Take the money: 12, Website to API: take the money; 13, API to PayPal: capture; 14, PayPal to API: COMPLETED; 15, API to Website: paid.](../story/images/seq-venmo.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The Venmo button, and the question before it |
| API | `PayBy.Venmo` chooses the seller in the United States |
| PayPal part | Nothing new. The same order and the same capture |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The page shows how little a shop must change for another way to pay. The order, the capture and the refund are the same as for PayPal. Only the button, the seller and the check before it are different.

## 2. Who can use it

[PayPal's page about Venmo](https://developer.paypal.com/docs/checkout/pay-with-venmo/) allows only sellers and buyers in the United States, and only US dollars.

- **The seller.** The demo uses the same test seller in the United States as for [cards](sc-004-cards.md).
- **The buyer.** The page tells the sandbox where the test buyer lives. PayPal then says if Venmo is offered. The shop does not decide it alone.

A real shop in the Philippines cannot offer Venmo.

## 3. The steps

1. The buyer opens the page, and the website asks PayPal if Venmo is offered.
2. The buyer clicks the button. The backend creates an order with the seller in the United States.
3. The buyer agrees at Venmo. What opens depends on the device.
4. The backend captures the order, like every other one.

| Device | In the sandbox | In a live shop |
| --- | --- | --- |
| Computer | PayPal's page says a login page. We saw a QR code | A QR code for the phone |
| Phone with the Venmo app | The app | The app |
| Phone without the app | PayPal's own login and payment page, in a window | Not checked |

The row about the phone with the app is from [PayPal's page about testing](https://developer.paypal.com/docs/checkout/pay-with-venmo/test/), and we have not tried it. On a computer, we saw the QR code in PayPal's window, and also inside the shop when the browser blocked that window. The same page says that this code cannot be tested in the sandbox.

## 4. Testing without a Venmo account

**Never sign up at venmo.com for this demo, and never type a made-up phone number there.** That is the real Venmo, and the number can belong to somebody. PayPal has no way to create a Venmo test account, but a normal PayPal sandbox buyer from the United States works. The page shows [one](sc-019-account-and-emails.md#the-test-buyer):

1. Switch the browser to its phone view. In Chrome, this is the device toolbar of the developer tools. Reload the page.
2. Click the Venmo button, and log in as the test buyer.
3. The window looks like PayPal, and shows the bank and the cards of the test buyer. Click "Pay".
4. Look at `payment_source` in PayPal's answer. It says `venmo`, and not `paypal`.

So the sandbox tests our side completely, but the buyer does not see the real screens of Venmo.

[Braintree](https://developer.paypal.com/braintree/docs/guides/venmo/testing-go-live) has a pretended Venmo account for its sandbox. So the later Braintree version of this demo can show a payment without any login.

## 5. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-022-01 | A Venmo order | It is created and captured | The seller in the United States gets the money, and the order has no card settings |
| TC-022-02 | A test buyer in the United States | The page opens | The Venmo button appears |
| TC-022-03 | A test buyer in the Philippines | The page opens | There is no button, and the page says why |
| TC-022-04 | The buyer closes Venmo | The shop appears again | Nothing was charged, and the buyer can try again |
| TC-022-05 | The buyer agrees at Venmo | The order is captured | It is paid, and PayPal's answer names Venmo |

## 6. What it does not do

- It does not save the Venmo account for the next time.
- It does not use the amounts that make the sandbox decline a Venmo payment, such as $12.34. The products have fixed prices.

**Next page:** [SC-023 Local payment methods](sc-023-local-payment-methods.md).
