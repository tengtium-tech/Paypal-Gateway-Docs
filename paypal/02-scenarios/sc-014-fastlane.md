# SC-014: Fastlane

Version 1.0 | January 2027 | Status: first version.

A guest types an email address. If PayPal knows it, they confirm a code, and the address and the card are already filled in.

## The use case

> Maya sees it in the numbers: "They leave when they must type everything."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Try Fastlane first, and have the normal form ready | only one of them | A guest whom PayPal does not know must be able to pay too |
| The card comes when the money is taken | sending it with the order | A lost answer can be checked, because the order is known |
| The API never gets the email address | sending it along | The shop does not need it, so it cannot lose it |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

This is a guest that PayPal knows. Everybody else types the address and the card.

![UML sequence diagram, A guest with Fastlane. Get ready: 1, Sam to Website: opens "Fastlane"; 2, Website to API: token for the script; 3, API to PayPal: client token; 4, PayPal to API: the token; 5, API to Website: the token. Find the guest: 6, Sam to Website: email address; 7, Website to PayPal: do you know it?; 8, PayPal to Website: yes; 9, PayPal to Sam: code to the phone; 10, Sam to PayPal: types the code; 11, PayPal to Website: address, end of card. Pay: 12, Sam to Website: clicks "Pay"; 13, Website to PayPal: use this card; 14, PayPal to Website: card token, works once; 15, Website to API: one mug, address; 16, API to PayPal: create order; 17, PayPal to API: order number; 18, API to Website: the order; 19, Website to API: take it, card token; 20, API to PayPal: capture, card token; 21, PayPal to API: COMPLETED; 22, API to Website: paid.](../story/images/seq-fastlane.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The script of PayPal finds the guest, asks for the code and shows the card |
| API | Gives the browser a short token for this script, and then works as for every order |
| PayPal part | `ITakeCardTokens` takes the money with a card token that works once |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

Many guests leave when they must type an address and a card number. With Fastlane, a guest types them once, in any shop that uses Fastlane. The next time, the email address and a code are enough. They need no password and no PayPal account.

PayPal offers this only to buyers and sellers in the United States. So the demo uses its seller there.

## 2. The steps

1. The buyer opens the tab "Fastlane". The backend gets a token for the script of PayPal.
2. The buyer types an email address, and PayPal looks for it.
3. PayPal knows the address: it asks for a code from the phone. Then the saved address and the last digits of the card appear.
4. PayPal does not know the address, or the buyer closes the window with the code: the buyer types the address and the card, as every guest. A switch lets them save both for the next time.
5. The buyer clicks "Pay". The card becomes a token that works once.
6. The shop creates the order, and takes the money with this token.

| Step | Call |
| --- | --- |
| Get the token for the script | `POST /v1/oauth2/token`, with `response_type=client_token` and the domain of the website |
| Find the buyer, ask for the code, show the card | The script of PayPal, directly between the browser and PayPal |
| Create the order | `POST /v2/checkout/orders`, with the delivery address |
| Take the money | `POST /v2/checkout/orders/{id}/capture`, with `payment_source.card.single_use_token` |

## 3. Decisions

- **The card comes with the capture, not with the order.** PayPal also takes both in one call. With two calls, the shop knows the number of the order before money moves, so a lost answer can be checked.
- **Our backend never gets the email address.** The browser sends it only to PayPal. The delivery address goes through our backend to PayPal. The database has no place for it, but the log shows it to this visitor.
- **The tokens are hidden in the log.** The token of the script is made for the browser. It is not the access token of the backend, and it ends after 15 minutes.
- **Each buyer gets a new page.** The script of PayPal remembers the buyer until the page is loaded again. In a test, the next guest saw the last digits of the card of the buyer before. Now the page is loaded again before another buyer starts.
- **After the payment, it is a normal order.** So packing, shipping, refunds, webhooks and reports need no new code.

## 4. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-014-01 | A buyer with an address and a token | They pay | The address goes with the order, the token goes with the capture, and the order is paid |
| TC-014-02 | A signed-in visitor | The page starts | The browser gets its own token, and the log shows no token |
| TC-014-03 | The answer of PayPal gets lost | The buyer tries again | The card is charged once |
| TC-014-04 | A token that does not work | The buyer pays | No money is taken, and they can try again |
| TC-014-05 | Another way to pay with a token, or Fastlane without one | The shop is asked to take the money | It refuses |
| TC-014-06 | A wrong address, or Fastlane together with "charge later" | The shop is asked for an order | It refuses, and asks PayPal nothing |
| TC-014-07 | A card that the bank declines | The buyer pays | The order is not paid |

## 5. In the sandbox

- PayPal sends no text message. The published code is 111111. In our test, the sandbox also accepted 222222, so it does not show what happens with a wrong code.
- After a code, PayPal did not ask for one again in the same browser.
- PayPal gives no token for `localhost`. On a developer computer, the backend asks for one of `example.com`, which works there.
- The switch to save the card appears only when PayPal thinks that the browser is in the United States. The page says so with `geoLocOverride`, a test setting from PayPal's own example. **A real shop must remove it.**
- Use only invented email addresses, a [test card](sc-004-cards.md), and a phone number that belongs to nobody, such as 408 555 0123. The page shows them all. The card ending in 1881 was tried by a new guest in January 2027.

## 6. What it does not do

- It takes only addresses in the United States.
- It asks the bank for no extra confirmation, as [card payments](sc-004-cards.md) do.
- The [guide of PayPal](https://developer.paypal.com/studio/checkout/fastlane) also shows how to send the phone number and to change the colors. The demo does neither.

**Next page:** [SC-015 Google Pay](sc-015-google-pay.md).
