# SC-015: Google Pay

Version 1.0 | January 2027 | Status: first version.

The buyer pays with a card that is already in their Google account.

## The use case

> Maya buys on the phone too: "I never type my card there. Why must my customers?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Ask PayPal and Google first, and only then show the button | always showing it | Not every seller and not every device can use it |
| The same check of the bank as for cards | trusting the wallet | The decision must be in the API, and not in the page |
| Create the order after the click on "Pay" | creating it when the window opens | A buyer who only looks leaves no order behind |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The bank can also ask the buyer, as on the page [Cards](sc-004-cards.md).

![UML sequence diagram, Google Pay. Is it offered?: 1, Website to PayPal: Google Pay here?; 2, PayPal to Website: yes, these cards. Choose a card: 3, Sam to Website: clicks the button; 4, Website to Google: opens the window; 5, Sam to Google: chooses a card; 6, Google to Website: encrypted card. Create the order: 7, Website to API: one mug; 8, API to PayPal: create order; 9, PayPal to API: order number; 10, API to Website: order number; 11, Website to PayPal: the encrypted card; 12, PayPal to Website: card is added. Take the money: 13, Website to API: take the money; 14, API to PayPal: read the order; 15, PayPal to API: answer of the bank; 16, API to PayPal: capture; 17, PayPal to API: COMPLETED; 18, API to Website: paid.](../story/images/seq-gpay.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The button of Google. The encrypted card goes from Google to PayPal |
| API | `PayBy.GooglePay` chooses the seller in the United States |
| PayPal part | The same check and the same capture as for cards |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

Typing a card number on a phone is slow, and many buyers stop there. With Google Pay, they choose a saved card and click "Pay". They need no PayPal account. The shop never sees the card number.

In the sandbox, PayPal offers this to our seller in the United States, not to the one in the Philippines.

## 2. The steps

1. The page asks PayPal if this shop can take Google Pay, and with which cards. If not, there is no button.
2. The script of Google draws the button.
3. The buyer clicks it, chooses a card in the window of Google, and clicks "Pay".
4. The shop creates the order.
5. Google gives the card as an encrypted text to the script of PayPal, which adds it to the order.
6. If the bank wants to check the buyer, PayPal opens a window for it.
7. The backend reads the order, looks at the answer of the bank, and takes the money.

| Step | Call |
| --- | --- |
| Create the order | `POST /v2/checkout/orders`, with `payment_source.google_pay` |
| Add the card to the order | The script of PayPal, directly between the browser and PayPal |
| Read the answer of the bank | `GET /v2/checkout/orders/{id}` |
| Take the money | `POST /v2/checkout/orders/{id}/capture` |

## 3. Decisions

- **The same check of the bank as for typed cards.** The buyer chooses "always" or "only when a rule requires it". The backend decides with the answer of PayPal, because a visitor can change the page. See [SC-004](sc-004-cards.md).
- **Our backend never gets the card.** The encrypted text goes from Google to PayPal. The log shows only the last four digits, the name and the billing address that PayPal sends back.
- **The order is created after the buyer clicks "Pay" at Google.** So a buyer who only opens the window and closes it leaves no order behind.
- **After the payment, it is a normal order.** So packing, shipping, refunds, webhooks and reports need no new code.

## 4. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-015-01 | A signed-in visitor | They pay with Google Pay | The order goes to the seller in the United States with the chosen check, and is paid |
| TC-015-02 | The bank did or did not confirm the buyer | The shop is asked to take the money | It takes the money only when the answer of the bank allows it |
| TC-015-03 | Somebody skips the window of Google, or the check of the bank | The shop is asked to take the money | It refuses |
| TC-015-04 | The answer of PayPal gets lost | The buyer tries again | The card is charged once |
| TC-015-05 | A card that the bank declines | The buyer pays | The order is not paid |
| TC-015-06 | A buyer pays with Google Pay | The order is paid | The shop saves no card |

## 5. In the sandbox

- The window of Google runs in test mode, and shows a long list of made-up cards. The buyer signs in to a real Google account, but no real card is charged.
- **Use a personal Gmail account.** With an account of a company or a school, Google can say "Your Google account isn't authorized to use Google Payments" (`OR_AMR_01`). Its administrator has not allowed Google payments. Nothing reaches PayPal. The page says so above the button.
- **The sandbox of PayPal cannot read all of these cards.** Google chose "Frctnls HK: Mastercard" first. PayPal refused it, and also "Frctnls JP: Mastercard". The script shows only `APPROVE_GOOGLE_PAY_VALIDATION_ERROR`. For the first card, the full answer says `INVALID_GOOGLE_PAY_TOKEN`: PayPal could not read the encrypted text.
- **"Success US: Mastercard", ending in 9504, works.** It is past the middle of the list. PayPal has a [list of test cards](https://developer.paypal.com/v5/google-pay/test-cards), and the last four digits help to find them.
- After a refused card, the window stays open, and the buyer can choose another card. Each try creates a new order. The orders of the failed tries stay unpaid.
- With "always ask the bank", the window of the bank opened after the window of Google closed, and finished by itself. The first of two payments stopped there with "Unknown error", and nothing was charged. The same order worked a moment later, and so did the next payment. The reason is not known.
- Our seller can take Visa and Mastercard here, so Google shows American Express in gray.

## 6. What a real shop needs

- Google must approve the website. The shop registers each domain in the [console of Google Pay](https://pay.google.com/business/console), and sends pictures of the checkout.
- The page then uses the environment `PRODUCTION`.
- The [guide of PayPal](https://developer.paypal.com/docs/checkout/apm/google-pay/) has the details.

## 7. What it does not do

- **Apple Pay is left out** (DEC-041). Its test cards need a test account of Apple, and probably a paid membership. See [the check of phase 6](../04-delivery/01-roadmap.md#what-the-sandbox-allows-in-phase-6).
- It does not take the delivery address from Google.
- It does not save the card for the next time.

**Next page:** [SC-027 Crypto](sc-027-crypto.md).
