# SC-023: Local payment methods

Version 1.0 | January 2027 | Status: first version.

A buyer in Belgium or Austria wants a coffee mug. They pay on the page of their own bank, as they do in every other shop there.

## The use case

> Maya gets an email from Belgium: "I always pay with Bancontact. You do not have it."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Ask PayPal if the order is paid | believing the address that the buyer comes back to | Anybody can type this address |
| Keep asking for three hours | waiting for the buyer to come back | Many buyers pay, and then close the browser |
| A link from the server | the buttons of the SDK | It needs less code, and shows the same page of the bank |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Pay at the bank. Create the order: 1, Sam to Website: Bancontact, name; 2, Website to API: one mug; 3, API to PayPal: create order in euros; 4, PayPal to API: link to the bank; 5, API to Website: link to the bank. At the bank: 6, Website to The bank: leaves the shop; 7, Sam to The bank: agrees; 8, The bank to PayPal: money for PayPal; 9, The bank to Website: back to the shop. Is it paid?: 10, Website to API: Sam is back; 11, API to PayPal: read the order; 12, PayPal to API: COMPLETED; 13, API to Website: paid.](../story/images/seq-bank.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The choice of the method and the name, and the page for coming back |
| API | Creates the order in euros, with the two addresses to come back to |
| PayPal part | The order says that PayPal takes the money when the buyer agrees, so there is no capture |
| In the background | `UnfinishedPayments` asks PayPal about once a minute |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The page shows a payment where the buyer leaves the shop. That changes who takes the money, and how the shop learns about it.

## 2. Which methods

| Method | Country | In the demo |
| --- | --- | --- |
| Bancontact | Belgium | Yes |
| eps | Austria | Yes |
| iDEAL | Netherlands | No. PayPal answers `NOT_ENABLED_FOR_PAYMENT_SOURCE` for our seller |
| MyBank | Italy | No. PayPal answers `PERMISSION_DENIED` |
| Przelewy24, BLIK, Multibanco, Trustly | Poland, Portugal and others | No, but the sandbox accepted a test order for each of them |

The seller is the test seller in the Philippines. PayPal changes the euros into pesos for them. PayPal has a page for each method, such as [Bancontact](https://developer.paypal.com/docs/checkout/apm/bancontact/). A real shop must check there if its own country is allowed.

## 3. The steps

1. The buyer chooses a method, and types the name on the bank account.
2. The backend creates an order in euros. PayPal answers `PAYER_ACTION_REQUIRED`, with a link to the bank.
3. The browser leaves the shop and opens this link.
4. The buyer agrees at the bank. **PayPal takes the money at once.** The backend sends no capture.
5. The bank sends the buyer back to the shop, and the backend asks PayPal if the order is paid.

The important fields of the order:

| Field | Value | Why |
| --- | --- | --- |
| `processing_instruction` | `ORDER_COMPLETE_ON_PAYMENT_APPROVAL` | PayPal takes the money when the buyer agrees |
| `payment_source.bancontact` or `payment_source.eps` | `name`, `country_code` | The method, and who pays |
| `experience_context.return_url` and `cancel_url` | Two addresses of the shop | Where the buyer comes back to |
| `amount.currency_code` | `EUR` | These methods do not work in US dollars |

## 4. Coming back is no proof

Anybody can type the address that the bank sends the buyer to. So the shop never believes the address. Only PayPal's answer counts.

The opposite happens too: a buyer pays, and closes the browser. So the backend asks PayPal by itself, about once a minute for three hours. With a [webhook](sc-006-webhooks.md), PayPal also tells the shop, and much sooner.

| What happens at the bank | What the shop shows |
| --- | --- |
| The payment works | Paid |
| It fails, or the buyer cancels | Nothing was charged, and a button for a new order |
| The buyer leaves without a choice | Not paid yet, and the same link again |
| The buyer pays, but never comes back | Paid, when the backend has asked PayPal |

After a failed or canceled payment, the link does not work again: PayPal sends the buyer straight back. For a failed payment, PayPal's answer about the order has `most_recent_errors`. For a canceled one, it says nothing, and only the address of the return shows it. In both cases, the shop asks for a new order.

## 5. Refunds

A refund is in euros, and works like every other one. But in the sandbox, PayPal refused some refunds in the first minutes with `REFUND_NOT_ALLOWED`. The same refund worked a few minutes later.

So this refusal does not end the refund. It stays open, and an administrator can send it again. A buyer who cancels at once reads that the money comes back soon.

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-023-01 | An order with Bancontact or eps | The buyer pays at the bank | It is paid in euros, without a capture call |
| TC-023-02 | The buyer pays, and does not come back | The backend asks PayPal | The order is paid |
| TC-023-03 | PayPal refuses a refund because it is too early | An administrator sends it again | The euros go back once |
| TC-023-04 | No name, or "charge later" | The order is sent | The shop refuses it, and does not ask PayPal |
| TC-023-05 | An order that is not paid | Staff open it | They do not get the link to the bank |
| TC-023-06 | The prototype | The buyer pays with eps | The same steps, with pretended answers |
| TC-023-07 | The payment failed or was canceled | The buyer comes back | Nothing was charged, and the old link is not offered |
| TC-023-08 | The buyer left the bank page without a choice | They open the order | The link is offered again, and works |
| TC-023-09 | The bank agreed, and PayPal says `APPROVED` because it has not taken the money yet | The buyer comes back | The page asks them to wait and has no pay button. The shop looks again every minute until it is paid |

## 7. What it does not do

- The number of the price is the same in euros and in US dollars. A real shop has a price for each currency.
- It does not send a refused refund again by itself.
- It does not show the buttons of PayPal's JavaScript SDK for these methods. The link from the server needs less code, and shows the same page of the bank.

**Next page:** [SC-006 Webhooks](sc-006-webhooks.md).
