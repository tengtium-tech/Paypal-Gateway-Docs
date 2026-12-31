# SC-005: Declines and errors

Version 1.0 | January 2027 | Status: first version.

A buyer wants a coffee mug, and the payment goes wrong. The page lets you choose what goes wrong, and shows what the buyer reads and what the shop does.

## The use case

> Maya asks: "What does the customer see when a payment fails?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Three kinds of problems: declined, refused, and unknown | one message "failed" | Each one needs another next step. After "unknown", a second try could charge twice |
| Tell the buyer little, and the log everything | showing the code of the bank | A thief should not learn why a card failed |
| Pretend the problems with the tools of PayPal | fake answers in my own code | So the page tests the same code as a real payment |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

This is a declined card. The other problems take the same way, with another answer.

![UML sequence diagram, A payment that fails. Create the order: 1, Sam to Website: chooses a problem; 2, Website to API: one mug; 3, API to PayPal: create order; 4, PayPal to API: order number; 5, API to Website: the order. Play the problem: 6, Website to API: play this problem; 7, API to PayPal: public test card; 8, PayPal to API: card is added; 9, API to PayPal: read the order; 10, PayPal to API: answer of the bank; 11, API to PayPal: capture; 12, PayPal to API: DECLINED and a code; 13, API to Website: not paid, and why; 14, Website to Sam: what to do next. What is true?: 15, Sam to Website: opens the order; 16, Website to API: this order; 17, API to PayPal: read the order; 18, PayPal to API: the order as it is now; 19, API to Website: the state.](../story/images/seq-decline.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | A list of eleven problems, with what the buyer reads and what the shop does |
| API | `Errors` says for each problem if nothing happened, or if the result is not known |
| PayPal part | `UseTestCardAsync` sends a public test card. A header asks PayPal for a pretended error |
| In the background | `UnfinishedPayments` asks PayPal about every payment that has no answer |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

Most payments work, so the bad days are easy to forget. There are three kinds, and each needs another answer:

| Kind | What PayPal answers | What the shop must do |
| --- | --- | --- |
| **The bank declines the card** | 201, and the order is `COMPLETED`. Only the capture inside is `DECLINED` | Look at the capture, and not only at the 201. Say what the buyer can do |
| **PayPal refuses the payment** | 422 with a reason, such as `INSTRUMENT_DECLINED` | Nothing happened, so the buyer can try again |
| **Nobody knows** | 500, or no answer at all | Never say "failed". Ask PayPal later, and never charge twice |

## 2. How the problems are made

PayPal has two tools for this in its sandbox. The rest of the payment is the same as for every other order, so the page tests our real code.

- **Names on a test card.** The card 4012 8888 8888 1881 is declined when its name is one of [PayPal's test names](https://developer.paypal.com/tools/sandbox/card-testing/).
- **A header.** With [`PayPal-Mock-Response`](https://developer.paypal.com/tools/sandbox/negative-testing/request-headers/), PayPal answers with the chosen error and does nothing.

"The answer gets lost" is made by our backend: PayPal really takes the pretend money, and the backend throws the answer away.

**The backend sends the test card here, so nobody has to type it.** This is only possible because the number is public. A real shop must never let a card number pass through its backend, and uses the fields of [SC-004](sc-004-cards.md).

## 3. The problems

| Problem | How | What the buyer reads |
| --- | --- | --- |
| Not enough money | `CCREJECT-IF`, code 5120 | There is not enough money on this card |
| The card has expired | `CCREJECT-EC`, code 5400 | This card has expired |
| Wrong security code | `CCREJECT-CVV_F`, code 00N7 | Check the security code |
| The bank gives no reason | `CCREJECT-REFUSED`, code 0500 | The payment was declined |
| The bank suspects fraud | `CCREJECT-SF`, code 9500 | Use another card |
| The card was reported stolen | `CCREJECT-LS`, code 9520 | Use another card |
| PayPal refuses the payment | `INSTRUMENT_DECLINED` | Choose another way to pay |
| The buyer must go back to PayPal | `PAYER_ACTION_REQUIRED` | PayPal needs something more from you |
| This buyer cannot pay this shop | `PAYER_CANNOT_PAY` | Choose another way to pay |
| PayPal breaks down | `INTERNAL_SERVER_ERROR` | We do not know yet if it worked. Do not order again |
| The answer gets lost | Our backend | The same |

**The buyer does not read everything.** For fraud and for a stolen card, the shop only asks for another card. A thief should not learn why it failed. The log of the demo shows the real code, because the demo is for learning.

## 4. The steps

1. The buyer chooses a problem and clicks the button.
2. The backend creates an order with the seller for cards.
3. The backend sends the test card to PayPal, and then captures the order like every other one.
4. The page shows what the buyer reads, and what the shop does now.
5. "Open the order" asks PayPal again, and shows what is true.

The log beside it shows what we sent and what PayPal answered. For a pretended error, look at the header `PayPal-Mock-Response`. For a declined card, look at `captures.status` and `response_code`.

## 5. When nobody knows

| | PayPal breaks down | The answer gets lost |
| --- | --- | --- |
| What happened at PayPal | Nothing | The money was taken |
| What the buyer reads | We do not know yet | We do not know yet |
| What the order shows after a look at PayPal | Approved, and not paid. The buyer can pay now | Paid |

At the first moment, both look the same to the shop. So the backend keeps the idempotency key, and asks PayPal about the order after a minute. It also asks when somebody opens the order. A new try uses the same key.

## 6. No second try after a decline

When the shop captures a declined card order again, the sandbox tries the card once more, also with the same key. So the key does not protect here. Our backend does not ask again: a declined order stays declined, and the buyer starts a new one. Banks do not like repeated tries with a card that was reported stolen.

## 7. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-005-01 | Each declined test card | The buyer pays | The order is declined, and has the reason in our own words |
| TC-005-02 | Fraud, or a stolen card | The buyer pays | The order only asks for another card |
| TC-005-03 | A declined order | It is captured again | PayPal is not asked |
| TC-005-04 | Each refusal of PayPal | The buyer pays | The reason arrives, and the order can still be paid |
| TC-005-05 | PayPal breaks down | The buyer pays, and then tries again | The result is not known first. After it, the money is taken once |
| TC-005-06 | The answer gets lost | The order is opened | It is paid, with one charge |
| TC-005-07 | An order of another buyer, or a member of staff | They try a problem | The backend refuses |
| TC-005-08 | Any problem | The log is read | The number of the card is not in it |
| TC-005-09 | A problem was tried | Another order is paid | It is paid as normal |

## 8. What it does not do

- It does not pretend a problem in the window of PayPal. PayPal shows and solves those itself.
- It does not show a refund or a shipment that fails. [SC-020](sc-020-when-a-step-fails.md) and [SC-021](sc-021-roles-and-order-work.md) are about these.

**Next page:** [SC-022 Venmo](sc-022-venmo.md).
