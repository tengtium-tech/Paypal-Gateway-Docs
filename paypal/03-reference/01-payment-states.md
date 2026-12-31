# Payment states

Version 1.0 | January 2027 | Status: first version.

An order, a capture and a refund are three different things at PayPal, and each has its own state. The most common mistake is to look only at the order.

**An order that is `COMPLETED` is not proof of the money.** The capture inside it can still be waiting. The demo says "paid" only when the capture is `COMPLETED`.

## Order

![An order starts as CREATED. When the buyer approves it, it is APPROVED. Sometimes the buyer must do something first, and it is PAYER_ACTION_REQUIRED before. When the API captures it, it is COMPLETED, and then the state of the capture counts.](../story/images/order-states.png)

| State | Meaning | What the demo shows |
| --- | --- | --- |
| `CREATED` | The order exists, and nobody has approved it | Not paid |
| `PAYER_ACTION_REQUIRED` | The buyer must do something, such as approve or confirm with the bank | Not paid |
| `APPROVED` | The buyer agreed. The money has not moved | Ready to capture |
| `COMPLETED` | The order was captured | The state of the capture |
| `VOIDED` | The order can no longer be used | Closed |

There is no call to cancel an order. An order that nobody approves is simply never captured. The differences to the old version are in PayPal's [migration guide](https://developer.paypal.com/api/rest/integration/orders-api/v1-v2-migration).

## Authorization

Only an order with the intent `AUTHORIZE` has one, as in [SC-002](../02-scenarios/sc-002-charge-later.md). Such an order is `COMPLETED` as soon as the money is reserved, so it is again no proof of the money. As long as some of the money is reserved, the demo shows "Reserved". After that, the captures decide.

| State | Meaning | What the demo shows |
| --- | --- | --- |
| `CREATED` | The money is reserved, and nothing is charged | Reserved |
| `PARTIALLY_CAPTURED` | A part was taken, and the rest is still reserved | Reserved |
| `CAPTURED` | The money was taken | The state of the capture |
| `VOIDED` | The reserved money is free again. This is also the state when a part was taken and only the rest was freed | Closed, or the state of the captures |
| `DENIED` | PayPal did not reserve the money | Declined |
| `PENDING` | Not finished | Waiting |

## Capture

![A capture is COMPLETED, PENDING or DECLINED. PENDING becomes COMPLETED when PayPal releases the money, or DECLINED. COMPLETED becomes PENDING when the buyer opens a dispute. When a part goes back, COMPLETED becomes PARTIALLY_REFUNDED, and with the rest REFUNDED. When everything goes back at once, it becomes REFUNDED directly.](../story/images/capture-states.png)

| State | Meaning | What the demo shows |
| --- | --- | --- |
| `COMPLETED` | The seller has the money | Paid |
| `PENDING` | PayPal holds the payment for a reason that it names in the answer | Waiting |
| `DECLINED` | The money was not taken | Declined |
| `FAILED` | An error stopped the payment | Failed |
| `PARTIALLY_REFUNDED` | A part went back to the buyer | Partly refunded |
| `REFUNDED` | Everything went back | Refunded |

A payment in a currency that the seller account does not hold is a known reason for `PENDING`. This matters here, because the seller test account is in the Philippines and the prices are in US dollars (VERIFY-001).

There is one exception. When the reason is `BUYER_COMPLAINT`, PayPal holds money that had already arrived, because of a [dispute](../02-scenarios/sc-007-disputes.md). The demo still says "paid" (BR-036).

## Refund

| State | Meaning | What the demo shows |
| --- | --- | --- |
| `COMPLETED` | The money went back | Refunded |
| `PENDING` | The refund is on its way, for example from a bank account | Refund waiting |
| `FAILED` | The refund did not work | Refund failed |
| `CANCELLED` | The refund was stopped | Refund canceled |

A state that the demo does not know is shown as PayPal wrote it. It is never treated as paid.

**Next page:** [API calls and webhooks](02-api-calls-and-webhooks.md).
