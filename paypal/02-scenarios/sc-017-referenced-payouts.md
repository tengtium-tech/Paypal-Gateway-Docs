# SC-017: referenced payouts

Version 1.0 | January 2027 | Status: first version.

A marketplace takes the payment, and each shop gets its money only when its parcel has arrived. PayPal also calls this delayed disbursement.

## The use case

> The marketplace calls again: "Pay each shop only after its parcel has arrived."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal holds the money | holding it myself | It never touches the account of the marketplace |
| Release the money for each shop alone | waiting for all parcels | A quick shop should not wait for a slow one |
| No release while a refund is prepared | allowing both | The money must not go two ways |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

Before step 3, the API asks PayPal if both shops can sell, as on the page [Marketplace](sc-013-marketplace.md).

![UML sequence diagram, Hold the money until the parcel arrives. Pay: 1, Buyer to Website: candle + tea; 2, Website to API: the cart, hold it; 3, API to PayPal: one order, DELAYED; 4, PayPal to API: link to PayPal; 5, API to Website: link to PayPal; 6, Buyer to PayPal: agrees; 7, PayPal to Website: back to the shop; 8, Website to API: the buyer is back; 9, API to PayPal: capture; 10, PayPal to API: two charges, held; 11, API to Website: paid. The tea arrives: 12, Buyer to Website: "It arrived"; 13, Website to API: pay this shop; 14, API to API database: open refund? No; 15, API to PayPal: release the money; 16, PayPal to API: done; 17, PayPal to Leo's Tea: $10.32; 18, API to API database: this shop is paid.](../story/images/seq-held.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | One button for each shop: "The parcel arrived" |
| API | `Shop.PayMarketSellerAsync` checks that no refund is open |
| PayPal part | The same `PayPalMarket`, with the money set to "delayed", and one more call to release it |
| Database | Which shops were paid, because the payment at PayPal looks the same before and after |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The buyer is safer, because a shop is paid after the delivery. The marketplace keeps its fee from the same payment. It is the [marketplace](sc-013-marketplace.md) again, with one difference: PayPal holds the money.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Buyer | Pays the full price, and says when a parcel has arrived |
| Corner Market | Runs the website, and keeps 10% |
| Hana Candles and Leo's Tea | Send their parcels, and get their money afterwards |

## 3. What must be true before

- The marketplace has an app of the type "Platform", and both shops are connected, as in [SC-013](sc-013-marketplace.md). In the sandbox, this works without an approval by PayPal (VERIFY-011).
- For real money, PayPal must approve the platform.

## 4. The steps

1. The backend creates the payment as in SC-013, but with `disbursement_mode` set to `DELAYED` for each shop.
2. The buyer agrees, and the backend takes the money. PayPal holds it.
3. A parcel arrives, and the buyer clicks "The parcel from Leo's Tea arrived".
4. The backend releases the money of this shop: `POST /v1/payments/referenced-payouts-items`, with the number of its charge.
5. The other shop waits for its own parcel.

| In the example | The buyer paid | The marketplace keeps | PayPal keeps | The shop gets |
| --- | --- | --- | --- | --- |
| Hana Candles | $24.00 | $2.40 | $1.33 | $20.27 |
| Leo's Tea | $12.50 | $1.25 | $0.93 | $10.32 |

PayPal takes its fee before the release. So the answer to the release names the last amount.

## 5. What the shop must remember

The payment looks the same at PayPal before and after the release. It is `COMPLETED` in both cases, also while the money is held. So the backend saves which shops were paid. If it forgets, nothing bad happens, because PayPal refuses a second release.

## 6. When something goes wrong

| When | What happens |
| --- | --- |
| The answer to the release gets lost | The buyer clicks again. The request has the same key, so the shop is not paid twice |
| Somebody releases it again with another key | PayPal says `PAYOUT_ALREADY_COMPLETED_FOR_REFERENCE`. The backend takes this as "done" |
| The payment is still checked by PayPal | There is nothing to release yet |
| PayPal has not finished the release | The page says so, and the money still counts as held |
| The parcel never arrives | Staff give the money back, as in [SC-013](sc-013-marketplace.md#6-giving-money-back). It works also while the money is held |
| Somebody prepared a refund | The shop refuses the release, so the money does not go two ways |
| The money already went back | PayPal would refuse the release with `TRANSACTION_ALREADY_REVERSED`. The backend does not ask |

## 7. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-017-01 | Held money of two shops | The buyer says that one parcel arrived, and clicks twice | Only this shop is paid, and only once |
| TC-017-02 | A sale without held money, not paid yet, or still checked | A release is tried | It is refused, and PayPal is not asked |
| TC-017-03 | Held money | The answer gets lost, or PayPal has not finished | The shop is not paid twice, and the page does not say "paid" too early |
| TC-017-04 | Held money, and a prepared refund | A release is tried | It is refused, also after the refund. The other shop can still be paid |
| TC-017-05 | The sale of another visitor, or a person of the staff | A release is tried | It is refused |

## 8. What it does not do

- The demo has no parcel here. The buyer only says that it arrived. A real marketplace would also look at the tracking.
- When the buyer never says anything, the money stays held. A real marketplace needs a last day, and somebody who decides.
- It does not connect new shops. That belongs to SC-013.

**Next page:** [SC-018 Checkout branding](sc-018-checkout-branding.md).
