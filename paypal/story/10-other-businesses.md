# Other businesses

Version 1.0 | January 2027 | Status: first version.

*Chapter 10 of [the story](README.md): a course, a freelancer, a coffee bar and a marketplace.*

> Noah did well, and new clients call: a course, a freelancer, a coffee bar. Noah asks: "Is it always the same button?"

None of the new clients sells mugs. Each one needs something else from PayPal.

| Who | What they need | Page |
| --- | --- | --- |
| A coffee course | Money every month, without a click. The buyer can pause and cancel | [Subscriptions](../02-scenarios/sc-008-subscriptions.md) |
| A freelancer | Send a bill, remind the customer, and be paid in parts | [Invoices](../02-scenarios/sc-010-invoices.md) |
| The same freelancer, with little time | Write one sentence. An assistant prepares the bill, and a person sends it | [AI agent](../02-scenarios/sc-028-ai-agent.md) |
| A seller on social media | A link that sells, without a shop | [Payment links](../02-scenarios/sc-025-payment-links.md) |
| A coffee bar | A QR code at the counter | [Pay in the store](../02-scenarios/sc-026-pay-in-the-store.md) |
| An animal shelter | Gifts, of any amount | [Donations](../02-scenarios/sc-024-donations.md) |
| A company with helpers | Pay several people at once | [Payouts](../02-scenarios/sc-011-payouts.md) |
| A bookkeeper | Compare the shop with PayPal, and see the fees | [Reports](../02-scenarios/sc-012-reports.md) |
| A marketplace | One payment for several shops, and a fee | [Marketplace](../02-scenarios/sc-013-marketplace.md) |

## One payment, two shops

Corner Market sells for others. A buyer takes a candle from Hana and tea from Leo, and pays once.

![A buyer has one cart for $36.50. Corner Market, the marketplace, sends one payment with two parts to PayPal. PayPal splits it: Hana Candles gets $20.27, Leo's Tea gets $10.32, Corner Market keeps $3.65, and PayPal keeps $2.26.](images/market.png)

![UML sequence diagram, One payment, two shops. Create the order: 1, Buyer to Website: candle + tea; 2, Website to API: the cart; 3, API to PayPal: can both shops sell?; 4, PayPal to API: yes; 5, API to PayPal: one order, two parts; 6, PayPal to API: link to PayPal; 7, API to Website: link to PayPal. Pay and split: 8, Buyer to PayPal: agrees; 9, PayPal to Website: back to the shop; 10, Website to API: the buyer is back; 11, API to PayPal: capture; 12, PayPal to API: two charges; 13, PayPal to Hana and Leo: $20.27 and $10.32; 14, API to Website: paid.](images/seq-market.png)

These are the numbers of a real test in the sandbox. In a second version, PayPal [holds the money](../02-scenarios/sc-017-referenced-payouts.md) of each shop until the buyer says that its parcel arrived.

## An assistant near money

A language model can be wrong, and a clever sentence can trick it. So it gets very little power:

- It only fills in three things: the kind of work, the hours, and if the customer may pay in parts.
- It does not know PayPal. The shop adds the price and the customer.
- It creates only a draft. A person reads it and clicks "Approve and send".

## To remember

- **If it is your shop:** Look for the business that is most like yours. It shows the PayPal feature that you need.
- **If you build it:** Choose the PayPal API by the business, and not the other way round.

**Next page:** chapter 11, [Read every message](11-read-every-message.md).
