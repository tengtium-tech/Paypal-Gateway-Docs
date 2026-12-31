# SC-027: crypto

Version 1.0 | January 2027 | Status: first version.

A buyer holds digital money, such as Bitcoin, and wants a coffee mug. They pay from their own wallet, and the shop gets dollars.

## The use case

> Maya reads an email: "Do you take Bitcoin?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal changes the coins into dollars | keeping coins | The shop has no wallet, and no risk when the price of the coin falls |
| Build it like a bank payment | a new way | The buyer also leaves the shop, pays, and comes back |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Pay with crypto. Create the order: 1, Sam to Website: first and last name; 2, Website to API: one mug; 3, API to PayPal: create order; 4, PayPal to API: link to the page; 5, API to Website: link to the page. On the other page: 6, Website to Crypto page: leaves the shop; 7, Sam to Crypto page: agrees; 8, Crypto page to PayPal: paid; 9, Crypto page to Website: back to the shop. Is it paid?: 10, Website to API: Sam is back; 11, API to PayPal: read the order; 12, PayPal to API: COMPLETED; 13, API to Website: paid. If Sam does not come back: 14, API to PayPal: read the order, later; 15, PayPal to API: the state now.](../story/images/seq-crypto.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The two names, and the page for coming back |
| API | `PayBy.Crypto`, with the same rules as for a bank payment |
| PayPal part | The order with `payment_source.crypto`. There is no capture |
| In the background | `UnfinishedPayments` asks PayPal when the buyer does not come back |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The shop never touches digital money. PayPal changes it into dollars. For the shop, it is a [payment on another page](sc-023-local-payment-methods.md), almost like the one at a bank.

## 2. What must be true before

- Only a seller in the United States can take crypto. The demo uses the same seller as for cards.
- Crypto must be switched on for the seller: sign in to the sandbox as the seller, and open the [request page of PayPal](https://www.sandbox.paypal.com/bizsignup/add-product?product=CRYPTO_PYMTS). In the sandbox, one click on "Next" was enough. Before it, PayPal refused every order with `NOT_ENABLED_FOR_PAYMENT_SOURCE`.
- For real money, [PayPal checks the business first](https://developer.paypal.com/docs/checkout/apm/crypto/orders-api/).

## 3. The steps

1. The buyer types a first and a last name.
2. The backend creates an order. PayPal answers `PAYER_ACTION_REQUIRED`, with a link.
3. The browser leaves the shop and opens this link. In the sandbox, it is a test page with three buttons. No wallet is needed.
4. The buyer agrees. PayPal takes the money at once, and the backend sends no capture.
5. The buyer comes back, and the backend asks PayPal if the order is paid.

The important fields of the order:

| Field | Value | Why |
| --- | --- | --- |
| `processing_instruction` | `ORDER_COMPLETE_ON_PAYMENT_APPROVAL` | PayPal takes the money when the buyer agrees |
| `payment_source.crypto.name` | `given_name` and `surname` | PayPal wants both names |
| `payment_source.crypto.country_code` | `US` | PayPal takes no other value here |
| `amount.currency_code` | `USD` | PayPal takes only dollars |

Of a payment of $12.50, PayPal kept $0.19 in the sandbox.

## 4. When something goes wrong

| When | What happens |
| --- | --- |
| The payment fails, or the buyer cancels | PayPal writes `PAYMENT_SOURCE_DECLINED_BY_PROCESSOR` into the order for both. Nothing was charged, and the shop offers a new order |
| The buyer opens the link a second time | The link works only once. PayPal sends the buyer back with an error |
| The buyer pays, and does not come back | The backend asks PayPal about once a minute for three hours, as for a bank |
| PayPal adds its token to the return address | It uses a second question mark: `…&order=01a2…?token=…`. The website reads this address correctly |

## 5. Refunds

A refund needs two people, as everywhere in the shop. [PayPal sends it](https://developer.paypal.com/docs/checkout/apm/crypto/orders-api/) in its own digital dollar, PYUSD, and not in the coin of the buyer.

PayPal first answers `PENDING`. In the sandbox, the refund was `COMPLETED` in less than a minute. The shop shows it as on its way until PayPal says so, with a [webhook](sc-006-webhooks.md) or when somebody reloads the order.

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-027-01 | An order with crypto | The buyer pays | It is paid in dollars, to the seller in the United States, without a capture call |
| TC-027-02 | The buyer pays, and does not come back | The backend asks PayPal | The order is paid |
| TC-027-03 | The payment failed or was canceled | The buyer comes back | Nothing was charged, and the old link is not offered |
| TC-027-04 | A paid order | One person prepares a refund, and another one approves it | It waits, and ends when PayPal says so. The money goes back once |
| TC-027-05 | Only one name, or "charge later" | The order is sent | The shop refuses it, and does not ask PayPal |
| TC-027-06 | The prototype | The buyer pays with crypto | The same steps, with pretended answers |
| TC-027-07 | A return address with a second question mark | The page reads it | It finds the right order |

## 7. What it does not do

- It does not show which coins a buyer can choose. The sandbox has no such page.
- It does not say how much the coin is worth. PayPal does this on its own page.

**Next page:** [SC-028 AI agent](sc-028-ai-agent.md).
