# SC-013: Marketplace

Version 1.0 | January 2027 | Status: first version.

Two shops sell on one website. The buyer pays once, and PayPal sends each shop its own money.

## The use case

> The biggest client calls Noah: "Other shops sell on my website. One payment, several shops, and a fee for us."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal splits the money | taking all of it, and paying the shops later | The marketplace never holds the money of the shops |
| Ask if each shop can sell before the buyer pays | waiting for the error | PayPal refuses only at the end, when the buyer has already agreed |
| Look at each charge | looking only at the order | One shop can be paid while the other one failed |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, One payment, two shops. Create the order: 1, Buyer to Website: candle + tea; 2, Website to API: the cart; 3, API to PayPal: can both shops sell?; 4, PayPal to API: yes; 5, API to PayPal: one order, two parts; 6, PayPal to API: link to PayPal; 7, API to Website: link to PayPal. Pay and split: 8, Buyer to PayPal: agrees; 9, PayPal to Website: back to the shop; 10, Website to API: the buyer is back; 11, API to PayPal: capture; 12, PayPal to API: two charges; 13, PayPal to Hana and Leo: $20.27 and $10.32; 14, API to Website: paid.](../story/images/seq-market.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | One cart for two shops, and a table that shows who gets what |
| API | `Shop.BuyAtMarketAsync` and `FinishMarketSaleAsync`. A refund needs two people |
| PayPal part | `PayPalMarket` has its own keys, because a marketplace needs an app of the type "Platform" |
| Database | The sale with a part for each shop. Each shop can have only one open refund |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

In the other scenarios, all the money goes to one seller. A marketplace sells for others, and keeps a fee. The page shows how one payment is split, and who pays which fee.

## 2. Who takes part

| Who | What they do | Account at PayPal |
| --- | --- | --- |
| Buyer | Fills one cart, and pays once | The test buyer |
| Hana Candles | Sells candles | The test seller in the United States |
| Leo's Tea | Sells tea | A second test seller in the United States |
| Corner Market | Runs the website, and keeps 10% | The platform app, with the account "Test Store" |

The shops are made up.

## 3. What must be true before

- The marketplace has an app of the type "Platform". An app of the type "Merchant" may not take a fee for itself.
- Each shop has connected its account. Its owner opens an invitation, signs in at PayPal, and clicks "Allow". Nobody can do this for them.
- The keys of the app are in the settings `PayPal:Platform:ClientId` and `PayPal:Platform:ClientSecret`. The numbers of the accounts are not secret, so they are in `appsettings.json`.

## 4. The steps

1. The buyer chooses things from one or both shops.
2. The backend asks PayPal if each of these shops can sell. If one cannot, the sale stops here.
3. The backend creates one payment with a part for each shop. Each part names the shop and the fee of the marketplace.
4. The buyer goes to the page of PayPal, and agrees.
5. The backend takes the money. Each shop gets its own charge.

| Step | Call |
| --- | --- |
| Invite a shop | `POST /v2/customer/partner-referrals` |
| Ask if a shop can sell | `GET /v1/customer/partners/{platform}/merchant-integrations/{shop}` |
| Create the payment | `POST /v2/checkout/orders`, with one `purchase_unit` for each shop |
| Take the money | `POST /v2/checkout/orders/{id}/capture` |
| Give money back | `POST /v2/payments/captures/{id}/refund`, in the name of the shop |

Step 2 is needed because PayPal creates the payment also for a shop that is not connected. It refuses only when the money is taken, and then the buyer has already agreed (`PAYEE_NOT_CONSENTED`).

## 5. Who gets what

One candle and one tea, paid with a PayPal account in the sandbox:

| Shop | The buyer paid | The marketplace keeps | PayPal keeps | The shop gets |
| --- | --- | --- | --- | --- |
| Hana Candles | $24.00 | $2.40 | $1.33 | $20.27 |
| Leo's Tea | $12.50 | $1.25 | $0.93 | $10.32 |

With a card, PayPal kept less: $1.11 and $0.81. The shop pays the fee of PayPal, not the marketplace. PayPal counts it for each shop alone, so two small parts cost more than one large payment.

### When only one shop is paid

PayPal takes the money for each shop alone. So one part can fail, while the other is paid. This happened in the sandbox: PayPal answered 207 with `PARTIALLY_COMPLETED`, and the part of Hana Candles had the status `FAILED` with `INTERNAL_SERVICE_ERROR`.

- The buyer paid only the other part. The page shows "Partly paid", and the smaller amount.
- PayPal gives no link to try the failed part again. The buyer buys these things again.
- So a program must look at each charge, and not only at the HTTP status or at the order.

## 6. Giving money back

The money is at the shop, so it comes back from there. The marketplace may do it, because the shop allowed it. The request says for whom it acts, in the header `PayPal-Auth-Assertion`. Without it, PayPal refuses with `PERMISSION_DENIED`.

The header is a token without a signature. It has only two numbers that are not secret, and does nothing without the access token of the marketplace. So the page shows it.

- All the money of one shop goes back. The other shop keeps its part.
- The marketplace gives its fee back too. PayPal keeps its own fee.
- One person prepares it, and another administrator approves it, as with every [refund](sc-021-roles-and-order-work.md).
- For each shop, there is only one open refund at a time. The database makes sure of it.

## 7. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-013-01 | A cart with things from both shops | The buyer pays | One payment, two charges, and 10% of each for the marketplace |
| TC-013-02 | A shop that is not connected, or has not confirmed its email address | Somebody buys there | The shop refuses it before the buyer goes to PayPal. The other shop can still sell |
| TC-013-03 | Nothing | The cart is empty, or has an unknown product or a wrong number | The shop refuses it |
| TC-013-04 | A cart | An answer gets lost, or the buyer clicks twice | The buyer is charged once |
| TC-013-05 | The buyer did not agree | They come back | Nothing is charged |
| TC-013-06 | A paid sale | One shop gives the money back | Two people are needed, and the other shop keeps its money |
| TC-013-07 | A prepared refund | It is refused, or the answer gets lost | It can be prepared again, or sent again, and the money goes back once |
| TC-013-08 | Two visitors | One looks at or changes the sale of the other | It does not exist for them |
| TC-013-09 | Staff | They ask who can sell, or invite a shop | The page shows the answer of PayPal. Only an administrator can invite |
| TC-013-10 | An agreed cart with two shops | PayPal fails for one of them | Only the other shop is paid, and can give money back. Nothing is charged a second time, and the page shows "Partly paid" |

## 8. What it does not do

- It does not listen to webhooks. The page asks PayPal when the buyer comes back, or with "Ask PayPal again". When a buyer agrees and closes the browser, nothing is charged until somebody asks.
- A new shop can connect with the invitation, but the demo keeps its two shops.
- It gives back all the money of a shop, not a part of it.
- It has no parcel and no email.
- The [reports](sc-012-reports.md) do not show these sales, because the money is not in the accounts of the online store.
- It does not hold the money until the parcel arrives. That belongs to [SC-017](sc-017-referenced-payouts.md).

**Next page:** [SC-024 Donations](sc-024-donations.md).
