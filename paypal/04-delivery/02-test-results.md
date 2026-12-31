# Test results

Version 1.0 | January 2027 | Status: first version.

This page says what was tried and what happened. The cases themselves are described on the page of each scenario.

## How it is checked

| Word | Meaning |
| --- | --- |
| **Automatic** | A test of the backend checks it with a real PostgreSQL and a message broker in Docker. This is a real RabbitMQ, and a version for tests of the other three. PayPal, Clerk and Brevo are pretended |
| **Sandbox** | A person goes through it with the real PayPal sandbox |

## The prototype

The website has automatic tests for its pretended PayPal. They cover the cases TC-001-01 and TC-001-04 to TC-001-12, TC-002-02, TC-002-03, TC-002-05, TC-002-11 to TC-002-13, TC-002-18, TC-006-03, TC-006-04, TC-006-07, TC-007-02, TC-007-04, TC-007-08, TC-007-09, TC-010-01 to TC-010-05, TC-012-04, TC-012-07, TC-014-01, TC-015-01, TC-016-03, TC-017-01, TC-017-04, TC-018-01, TC-019-02, TC-020-04, TC-020-08, TC-020-12, TC-023-06, TC-024-01 to TC-024-03, TC-025-01, TC-025-04, TC-025-05, TC-026-01, TC-026-02, TC-026-04, TC-027-06, TC-028-01 and TC-021-01 to TC-021-06. They check the logic behind the screens of the prototype, so they do not count as a result below.

## SC-001 Online store

The cases are on the page [Online store](../02-scenarios/sc-001-online-store.md#7-rules-and-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-001-01 | Pay with PayPal | Sandbox | Passed, December 2026. Tried with one mug for $12.50, between two accounts from the Philippines. The payment was `COMPLETED` at once |
| TC-001-02 | Close the PayPal window | Sandbox | Passed, December 2026. Nothing was captured, and the buyer paid for another order after it. Tried with the PayPal page inside the shop, because the browser blocked the separate window |
| TC-001-03 | A changed price is ignored | Automatic | Passed, December 2026 |
| TC-001-04 | A wrong product or quantity is refused | Automatic | Passed, December 2026 |
| TC-001-05 | Refund a part | Sandbox | Passed, December 2026. Tried with $5.00 of $12.50. The refund was `COMPLETED` at once |
| TC-001-06 | Refund the rest | Sandbox | Passed, December 2026. Tried with the last $7.50 of $12.50. The payment is fully refunded |
| TC-001-07 | Refund too much | Sandbox | Passed, December 2026. Tried with $500.00 when $7.50 was left. PayPal refused it, and nothing went back |
| TC-001-08 | A wrong refund amount is refused | Automatic | Passed, December 2026 |
| TC-001-09 | A repeated refund counts once | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with $1.00 of $12.50. The lost answer was pretended in the local database. "Send again" found the refund and sent nothing. A second request with the same key got the same refund from PayPal |
| TC-001-10 | A declined payment | Automatic | Passed, December 2026 |
| TC-001-11 | A waiting payment | Automatic | Passed, December 2026 |
| TC-001-12 | Add tracking | Sandbox | Passed, December 2026, with the number of the shipping step. A number typed by hand uses the same request, and was not tried |
| TC-001-13 | Missing credentials | Automatic | Passed, December 2026 |
| TC-001-14 | No secret in the log | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. In 25 calls, each has a debug ID, and nothing looks like a secret or an access token |
| TC-001-15 | The price follows the country | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with the calls of the page but without the PayPal window. Each change took 1 to 2 seconds |
| TC-001-16 | A country without delivery | Automatic and sandbox | Passed, December 2026, without the PayPal window |
| TC-001-17 | A wrong country from the browser | Automatic | Passed, December 2026 |
| TC-001-18 | Not allowed to change the delivery | Automatic | Passed, December 2026 |
| TC-001-19 | Change the delivery in the PayPal window | Sandbox | Passed, December 2026. The address in the United States and the choice of express changed the total from $15.50 to $24.50 and $37.50. One order was paid with $37.50. Another address, and a country without delivery, were not tried in the window |

## SC-002 Hold the money and charge later

The cases are on the page [Hold the money and charge later](../02-scenarios/sc-002-charge-later.md#7-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-002-01 | Reserve the money | Automatic and sandbox | Passed, December 2026, also in the sandbox with one mug for $12.50. PayPal keeps the money until January 28, 2027, which is 29 days |
| TC-002-02 | Charge when the parcel leaves | Automatic, prototype and sandbox | Passed, December 2026. In the sandbox, the charge came first and the tracking number after it. The second click was tried only in the automatic test |
| TC-002-03 | The buyer cancels | Automatic, prototype and sandbox | Passed, December 2026, also in the sandbox. PayPal freed the money, and there was no refund |
| TC-002-04 | Operations cancel | Automatic and sandbox | Passed, December 2026, also in the sandbox, after the parcel was packed. Nobody had to approve, and there was no refund |
| TC-002-05 | The charge is refused | Automatic, prototype and sandbox | Passed, December 2026. In the sandbox, PayPal pretended `AUTHORIZATION_EXPIRED`, and the parcel stayed in the store. For `INSTRUMENT_DECLINED`, it answered 403 without a text. The later try that works is only in the automatic test |
| TC-002-06 | The charge has to wait | Automatic and sandbox | Passed, December 2026. In the sandbox, "Payment Review" was on for the seller. PayPal answered `PENDING` with the reason `PENDING_REVIEW`, the parcel stayed in the store, and the step for the email "payment is waiting" was done. That the money arrives later was tried only in the automatic test |
| TC-002-07 | A lost answer | Automatic | Passed, December 2026 |
| TC-002-08 | The money is freed later | Automatic | Passed, December 2026 |
| TC-002-09 | Cancel and hand over at the same time | Automatic | Passed, December 2026 |
| TC-002-10 | Reserving is refused | Automatic | Passed, December 2026 |
| TC-002-11 | Send and charge in parts | Automatic, prototype and sandbox | Passed, December 2026. In the sandbox, 2 of 3 mugs took $25.00, and the last one took $12.50. Each parcel has its tracking number |
| TC-002-12 | Cancel the rest | Automatic, prototype and sandbox | Passed, December 2026. In the sandbox, 1 of 2 mugs was sent. The charge of $12.50 stayed, and the rest became free |
| TC-002-13 | A refund over two charges | Automatic, prototype and sandbox | Passed, December 2026. In the sandbox, $30.00 became $25.00 and $5.00, prepared and approved by two people |
| TC-002-14 | A lost answer in a part | Automatic | Passed, December 2026 |
| TC-002-15 | A charged parcel that was not sent | Automatic | Passed, December 2026 |
| TC-002-16 | Two clicks at the same time | Automatic | Passed, December 2026 |
| TC-002-17 | No parts for an order that is paid at once | Automatic | Passed, December 2026 |
| TC-002-18 | Extend after three days | Automatic and prototype | Passed, December 2026. Not tried in the sandbox yet, because PayPal allows it only after three days. An order is reserved for it, and can be extended from January 3, 2027 |
| TC-002-19 | A lost answer to an extension | Automatic | Passed, December 2026 |
| TC-002-20 | An ended reservation | Automatic | Passed, December 2026 |

## SC-003 Pay Later

The cases are on the page [Pay Later](../02-scenarios/sc-003-pay-later.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-003-01 | The offer appears for a buyer in the United States | Sandbox | Passed, December 2026 |
| TC-003-02 | No offer for a buyer in the Philippines | Sandbox | Passed, December 2026 |
| TC-003-03 | The message follows the total | Sandbox | Passed, December 2026: $15.00 for one lamp, and $30.00 for two |
| TC-003-04 | Pay in parts | Sandbox | Passed, December 2026, with Pay in 4 and with Pay Monthly, one lamp each. Pay Monthly was $20.87 for 3 months, with $2.62 interest for the buyer. Both times the seller got the full $59.99 at once, minus the fee of $2.64. The answer of PayPal does not name the plan |
| TC-003-05 | Refund an order that was paid in parts | Sandbox | Passed, December 2026, for both plans. The buyer canceled the order, and $59.99 went back |
| TC-003-06 | A refused loan | Sandbox | Not possible, December 2026. The sandbox approved the loan with an income of $100. An income of $1 was only called invalid. We found no test value of PayPal for a refusal |
| TC-003-07 | Leave after the approval | Sandbox | Passed, December 2026 |
| TC-003-08 | A decline when the money is taken | Automatic and prototype | Passed, December 2026. Not tried in the sandbox |

## SC-004 Pay with a card

The cases are on the page [Pay with a card](../02-scenarios/sc-004-cards.md#8-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-004-01 | The seller and the check of a card order | Automatic and sandbox | Both: passed, December 2026 |
| TC-004-02 | Each answer of the bank | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with five cards. Four were paid: confirmed at once, confirmed with a code, check not available, and check not needed. The card that the bank did not confirm was not charged |
| TC-004-03 | A declined card | Automatic and sandbox | Both: passed, December 2026. In the sandbox, the name `CCREJECT-REFUSED` was used, and nothing was charged |
| TC-004-04 | No secret in the website | Automatic | Passed, December 2026 |
| TC-004-05 | A refund uses the seller of the order | Automatic and sandbox | Both: passed, December 2026. In the sandbox, the buyer canceled and got $24.00 back. A refund of $5.00 for a shipped card order, prepared by a cashier and approved by an administrator, worked in the online demo |
| TC-004-06 | Skip the page of the bank | Automatic and sandbox | Failed at first: PayPal took the money. Passed after the backend checked the order, December 2026. In the sandbox, a capture after a failed check was refused with 422 |
| TC-004-07 | A lost answer | Automatic | Passed, December 2026 |
| TC-004-08 | PayPal's card form | Sandbox | Passed, December 2026, with $24.00 for the seller in the Philippines |
| TC-004-09 | Pack and ship a card order | Sandbox | Passed, December 2026. PayPal accepted the tracking number |
| TC-004-10 | Close the page of the bank | Sandbox | Passed, December 2026 |
| TC-004-11 | Choose a weaker check in the browser | Automatic and sandbox | Failed at first: the shop would have taken the money. Passed after the order remembered the choice, December 2026. In the sandbox, PayPal approved the order, and the shop refused it with 422 |

## SC-005 Declines and errors

The cases are on the page [Declines and errors](../02-scenarios/sc-005-declines-and-errors.md#7-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-005-01 | Each declined test card | Automatic and sandbox | Both: passed, December 2026, with all six cards |
| TC-005-02 | The buyer does not read about fraud | Automatic and sandbox | Both: passed, December 2026 |
| TC-005-03 | No second try after a decline | Automatic | Passed, December 2026 |
| TC-005-04 | Each refusal of PayPal | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the three refusals passed, December 2026. Paying the order after a refusal was tried only in the automatic test |
| TC-005-05 | PayPal breaks down | Automatic and sandbox | Both: passed, December 2026. In the sandbox, the second try used the same key, and the order was paid once |
| TC-005-06 | The answer gets lost | Automatic and sandbox | Both: passed, December 2026. In the sandbox, the shop found the payment by itself after 71 seconds, and then sent the email |
| TC-005-07 | Only the buyer, and only a card order | Automatic | Passed, December 2026 |
| TC-005-08 | No card number in the log | Automatic | Passed, December 2026 |
| TC-005-09 | The next order is paid as normal | Automatic | Passed, December 2026 |

## SC-022 Venmo

The cases are on the page [Venmo](../02-scenarios/sc-022-venmo.md#5-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-022-01 | The seller in the United States gets the money | Automatic | Passed, December 2026 |
| TC-022-02 | The button for a buyer in the United States | Sandbox | Passed, December 2026 |
| TC-022-03 | No button for a buyer in the Philippines | Sandbox | Passed, December 2026 |
| TC-022-04 | The buyer closes Venmo | Sandbox | Passed for the QR code, December 2026. The login window is not tested yet |
| TC-022-05 | A whole payment | Sandbox | Passed, December 2026, with Chrome in phone view, and in the online shop on a real phone. On a computer, the sandbox shows only a QR code, and PayPal says that it cannot be tested |

## SC-023 Local payment methods

The cases are on the page [Local payment methods](../02-scenarios/sc-023-local-payment-methods.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-023-01 | A payment at the bank, in euros | Automatic, sandbox | Passed, December 2026. In the sandbox with Bancontact and eps |
| TC-023-02 | The buyer does not come back | Automatic, sandbox | Passed, December 2026. In the sandbox with eps, while the website was switched off. The shop found the payment by itself in about a minute |
| TC-023-03 | A refund that is too early | Automatic, sandbox | Passed, December 2026. PayPal refused it seconds after the payment, and it worked about two and a half minutes later |
| TC-023-04 | What a bank payment cannot do | Automatic | Passed, December 2026 |
| TC-023-05 | Staff do not get the link | Automatic | Passed, December 2026 |
| TC-023-06 | The prototype | Automatic | Passed, December 2026 |
| TC-023-07 | A failed or canceled payment | Automatic, sandbox | Passed, December 2026 |
| TC-023-08 | The buyer leaves the bank page, and opens it again | Sandbox | Passed, December 2026 |
| TC-023-09 | The bank agreed, and the money is not taken yet | Automatic, and online with the sandbox | Passed, December 2026. Before the fix, the page showed a pay button by mistake. Now it asks the buyer to wait, and was paid by itself after about a minute |

## SC-006 Webhooks

The cases are on the page [Webhooks](../02-scenarios/sc-006-webhooks.md#7-rules-and-test-cases).

A real event also changed an order: the shop did not get the answer to a card payment, and 18 seconds later the event `PAYMENT.CAPTURE.COMPLETED` changed the order from waiting to paid.

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-006-01 | A refund on the website of PayPal | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: not run. The event of a refund from the shop arrived 9 seconds after the refund |
| TC-006-02 | A bank payment, with the browser closed | Automatic | Passed, December 2026 |
| TC-006-03 | A message that is not from PayPal | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with a wrong signature. PayPal answered `FAILURE` |
| TC-006-04 | The same event several times | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. The first try was too early, and nothing arrived. After 4 minutes, the event came again in 4 seconds, and was used once |
| TC-006-05 | PayPal cannot be asked | Automatic | Passed, December 2026 |
| TC-006-06 | Fetch missed events | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, on a developer computer. PayPal had the event in its list after about 2 minutes |
| TC-006-07 | Events of another buyer | Automatic | Passed, December 2026 |
| TC-006-08 | Events of another shop | Automatic | Passed, December 2026 |
| TC-006-09 | One webhook for each seller | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: partly, December 2026. PayPal has a webhook for both sellers. Real events arrived for both sellers. After a second start, it was not checked that each seller still has only one |
| TC-006-10 | A developer computer | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. PayPal said that there is no webhook, and the shop refused the message |

## SC-007 Disputes

The cases are on the page [Disputes](../02-scenarios/sc-007-disputes.md#8-rules-and-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-007-01 | Find a dispute | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with a dispute for $24.50. PayPal had it in the API after about 3 minutes |
| TC-007-02 | Evidence with the tracking number, and the shop wins | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed in two parts, December 2026. In one dispute, PayPal took the tracking number, and the decision is still open. In another one, without a tracking number, the shop won, and its payment was `COMPLETED` again |
| TC-007-03 | The kind of evidence | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, after a correction. PayPal refused the first try, because `OTHER` is not allowed for this reason. Only the reason "never came" was tried |
| TC-007-04 | Give the money back, with two people | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. $37.50 went back once, and the dispute closed about 2 minutes later |
| TC-007-05 | An offer | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. The buyer refused $5.00 at PayPal, and the shop could answer again. An offer that the buyer takes was not tried |
| TC-007-06 | A refused offer | Automatic | Passed, December 2026 |
| TC-007-07 | A lost answer | Automatic | Passed, December 2026 |
| TC-007-08 | No other refund beside a dispute | Automatic | Passed, December 2026 |
| TC-007-09 | A message, a claim, and more evidence | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, after a correction. After "Ask the shop for evidence", PayPal refused `PROOF_OF_FULFILLMENT`, and then took `PROOF_OF_DELIVERY_SIGNATURE` with the tracking number |
| TC-007-10 | Each role does its own work | Automatic | Passed, December 2026 |
| TC-007-11 | The event of a dispute | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, online. About 3 minutes after the complaint, PayPal sent `CUSTOMER.DISPUTE.CREATED`, and 30 seconds later `CUSTOMER.DISPUTE.UPDATED`. Each one arrived in less than 2 seconds, and the dispute was at the order without a click |
| TC-007-12 | An older webhook | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. Before the online shop started, PayPal had no event about disputes. After it, a change in a dispute made one. This was seen for the seller in the Philippines. For the one in the United States, only the log of the shop says so |
| TC-007-13 | Money that PayPal holds | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, after a correction. Before it, the shop called the order "waiting", and sent the buyer a wrong email |
| TC-007-14 | The buyer wins | Sandbox | Passed, December 2026, online, without a click after the decision. $12.50 went back about 1 minute later, and PayPal sent `PAYMENT.CAPTURE.REVERSED`. After 2 minutes and 18 seconds came `CUSTOMER.DISPUTE.RESOLVED`, and the shop showed the dispute as closed |

## SC-008 Subscriptions

The cases are on the page [Subscriptions](../02-scenarios/sc-008-subscriptions.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-008-01 | The plans are created once | Automatic | Passed, December 2026 |
| TC-008-02 | It starts when the buyer agrees | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with the daily plan. The first $1.00 was paid at once. PayPal takes `localhost` as the return address. Online: passed, December 31, 2026, with real webhooks |
| TC-008-03 | The buyer does not agree | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. The same link opened the page of PayPal again |
| TC-008-04 | Pause, go on and cancel | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: pause and go on passed, December 2026. Online: pause, go on and cancel passed, December 31, 2026, with their webhooks |
| TC-008-05 | Another plan | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, from daily to monthly. The date of the next payment stayed the same |
| TC-008-06 | The next payment by webhook | Automatic and sandbox | Automatic: passed, December 2026. Online: the webhook `PAYMENT.SALE.COMPLETED` of the first $1.00 came and found the subscription, December 31, 2026. The payment of the next day was not seen yet |
| TC-008-07 | Private subscriptions | Automatic | Passed, December 2026 |
| TC-008-08 | A lost answer | Automatic | Passed, December 2026 |

## SC-009 Saved payment methods

The cases are on the page [Saved payment methods](../02-scenarios/sc-009-saved-payment-methods.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-009-01 | Save a PayPal account | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. Nothing was charged. Online: passed, December 31, 2026, with the webhook `VAULT.PAYMENT-TOKEN.CREATED` |
| TC-009-02 | The buyer does not agree | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with the link back to the shop |
| TC-009-03 | Save a card while paying | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. Online: passed, December 31, 2026, with the test card ending in 0004. One click then paid an order, and removing it worked. The card ending in 9038 was saved but dropped by PayPal, see the page of the scenario |
| TC-009-04 | A card without the box | Automatic | Passed, December 2026 |
| TC-009-05 | Pay with one click | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with the card and with the PayPal account. Online: passed with the PayPal account, December 31, 2026. A saved card was not tried online |
| TC-009-06 | Remove a saved method | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed for both, December 2026. At first, PayPal refused to remove the card with 403 `NOT_AUTHORIZED`, because "Save payment methods" was not switched on in the app of the seller in the United States. The card stayed in the list, and could be removed after that. Online: passed for the PayPal account, December 31, 2026 |
| TC-009-07 | Removed at PayPal | Automatic | Passed, December 2026. Online: the event `VAULT.PAYMENT-TOKEN.DELETED` came after "Remove" in the shop, December 31, 2026. Removing at PayPal was not tried |
| TC-009-08 | Private methods | Automatic | Passed, December 2026 |
| TC-009-09 | A lost answer | Automatic | Passed, December 2026 |
| TC-009-10 | A dropped method | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026, on this computer with an order, which was not charged. It is online, but was not tried there |

## SC-010 Invoices

The cases are on the page [Invoices](../02-scenarios/sc-010-invoices.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-010-01 | Create and send | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. Online: passed, December 31, 2026 |
| TC-010-02 | The customer pays with PayPal | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the payment of $50.00 passed, December 2026. The shop learned about it with "Ask PayPal again". Online: passed, December 31, 2026, with $80.00. The webhook `INVOICING.INVOICE.PAID` changed it to "Paid" without a click |
| TC-010-03 | Pay in parts | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with $30.00 in cash and then $50.00 with PayPal. The page of PayPal also offered a part of the amount |
| TC-010-04 | Cash is recorded once | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: one record passed, December 2026. A second click was not tried there |
| TC-010-05 | Remind and cancel | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: both passed, December 2026. The invoice was cancelled |
| TC-010-06 | The QR code | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the code was shown, December 2026. It was not scanned with a phone |
| TC-010-07 | Private invoices | Automatic | Passed, December 2026 |
| TC-010-08 | A lost answer | Automatic | Passed, December 2026. That PayPal ignores the request key and refuses the same number was seen in the sandbox |

## SC-011 Payouts

The cases are on the page [Payouts](../02-scenarios/sc-011-payouts.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-011-01 | One request pays everybody | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. PayPal needed 32 seconds. Online: passed, December 31, 2026 |
| TC-011-02 | Two people | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: Adam prepared it and could not approve it, and Bea approved it, December 2026. Online: passed in the same way, December 31, 2026 |
| TC-011-03 | Only listed helpers and small amounts | Automatic | Passed, December 2026 |
| TC-011-04 | A lost answer, and many clicks | Automatic | Passed, December 2026. That PayPal refuses the same number, and names the first payout, was seen in the sandbox |
| TC-011-05 | An old payout | Automatic | Passed, December 2026 |
| TC-011-06 | No money | Automatic | Passed, December 2026. PayPal's answer `INSUFFICIENT_FUNDS` was seen in the sandbox. A payout that PayPal denies later was not |
| TC-011-07 | Take unclaimed money back | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the $5.50 of Ben came back, December 2026. PayPal still showed its fee of $0.25. Online: passed at the third try, December 31, 2026. PayPal first answered 500 `INTERNAL_SERVER_ERROR` two times, and nothing had moved. The shop answered 502, and Cloudflare replaced the message with its own page. The shop now answers 503, and its message arrives, tried online with "PayPal breaks down" |
| TC-011-08 | The webhook | Automatic | Passed, December 2026. Online: passed, December 31, 2026. The events for processing, success, paid and unclaimed changed the page without a click |
| TC-011-09 | Private payouts | Automatic | Passed, December 2026 |

## SC-012 Reports

The cases are on the page [Reports](../02-scenarios/sc-012-reports.md#8-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-012-01 | The same payment on both sides | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. 37 payments fit: PayPal button, cards, Pay Later, Charge later, bank payments, a saved PayPal account and a subscription Online: passed, December 31, 2026. 4 payments fit, 8 were too new for the list, and 39 belong to other copies of the demo |
| TC-012-02 | Money that went back | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026, with full refunds and with parts |
| TC-012-03 | Held money, and a lost dispute | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the list has both for the payment, and the report counted only the lost dispute |
| TC-012-04 | A missing payment | Automatic | Passed, December 2026 |
| TC-012-05 | A payment that the shop does not know | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: the report found a payment which was paid in the online shop |
| TC-012-06 | Several pages, and both accounts | Automatic | Passed, December 2026. In the sandbox, both accounts were read, but each list had only one page |
| TC-012-07 | Only your own money | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. The log had 119 lines, and none of the other project or of another visitor |
| TC-012-08 | The totals of each currency | Automatic | Passed, December 2026, on the website. The sandbox showed dollars and euros apart |
| TC-012-09 | A payment that PayPal still checks | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: first wrong, because the report called a payment unknown. Repaired and passed, December 31, 2026 |
| TC-012-10 | An invoice has only a day | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: first wrong, because the report called a new payment missing. Repaired and passed, December 31, 2026 |

## SC-024 Donations

The cases are on the page [Donations](../02-scenarios/sc-024-donations.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-024-01 | A gift of any amount | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. $7.35. PayPal kept the category `DONATION`, and asked for no address. Online: passed, December 31, 2026. $10.00. Brevo took the email |
| TC-024-02 | A wrong amount or cause | Automatic | Passed, December 2026 |
| TC-024-03 | No parcel | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: only the email was made, December 31, 2026 |
| TC-024-04 | Give a part back | Automatic | Passed, December 2026. Not tried in the sandbox |
| TC-024-05 | One click that arrives four times | Automatic | Passed, December 2026 |
| TC-024-06 | Private, and only from a buyer | Automatic | Passed, December 2026 |
| TC-024-07 | The thank-you email | Automatic | Passed, December 2026, with a pretended Brevo |

## SC-025 Payment links and buttons

The cases are on the page [Payment links and buttons](../02-scenarios/sc-025-payment-links.md#5-test-cases). All of them passed automatically in December 2026. The table shows the sandbox.

| Case | What it checks | Result in the sandbox, December 31, 2026 |
| --- | --- | --- |
| TC-025-01 | The link | Passed with `PLB-PHD3WNZTPE64`. PayPal showed its page. Sizes worked with a link that a test program made Online, somebody paid $18.00 with `PLB-4ZXW2HN8M6BE` on December 31, 2026, and the message of PayPal brought the sale to the page |
| TC-025-02 | A sale by a message | Passed. 3 candles for $58.50. The message was fetched, because PayPal cannot call this computer |
| TC-025-03 | A payment for something else | Not tried |
| TC-025-04 | Another price | Passed. $18.00 became $19.50 on the page of PayPal, with the same address |
| TC-025-05 | Stop the link | Passed. PayPal no longer has the link. A lost answer was not tried |
| TC-025-06 | One click that arrives several times | Passed with a test program: the same request key gave the same link |
| TC-025-07 | A held payment and a refund | Not tried |
| TC-025-08 | Private | Not tried |
| TC-025-09 | The report | Not tried |
| TC-025-10 | The events | The webhook of the seller in the Philippines asks for them since December 31, 2026 |

## SC-026 Pay in the store

The cases are on the page [Pay in the store](../02-scenarios/sc-026-pay-in-the-store.md#5-test-cases). All of them passed automatically in December 2026. The table shows the sandbox.

| Case | What it checks | Result in the sandbox, December 31, 2026 |
| --- | --- | --- |
| TC-026-01 | The code | Passed. The page of PayPal opened with the name of the coffee bar. Online: passed, December 31, 2026, on the same computer, with $3.50. The counter changed to "Paid" by itself, and the page of thanks opened. With a real phone: passed on the same day, $3.50 |
| TC-026-03 | The payment | Passed. The customer paid $7.00 on the page behind the code, and the counter took the money by itself about 2 seconds after it saw that they agreed. A customer who canceled first came back to the right page. The page was opened on the computer, not with a phone. Two screens at the same time were not tried |
| TC-026-08 | The log | Passed. One line while the counter was asking |

The other cases were not tried in the sandbox.

## SC-013 Marketplace

The cases are on the page [Marketplace](../02-scenarios/sc-013-marketplace.md#7-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-013-01 | One payment for two shops | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026, with $36.50, twice: once approved with a test card by script, and once paid by the test buyer on the page of PayPal. Online: passed, December 31, 2026, with |
| TC-013-02 | A shop that is not connected | Automatic | Passed, December 2026 |
| TC-013-03 | A wrong cart | Automatic | Passed, December 2026 |
| TC-013-04 | Charged once | Automatic | Passed, December 2026 |
| TC-013-05 | The buyer did not agree | Automatic | Passed, December 2026 |
| TC-013-06 | One shop gives the money back | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. $12.50 went back from Leo's Tea, prepared by Bea and approved by Adam. Online: passed, December 31, 2026, with a refund, prepared by Carla and approved by Adam |
| TC-013-07 | Refused, or a lost answer | Automatic | Passed, December 2026 |
| TC-013-08 | Another visitor | Automatic | Passed, December 2026 |
| TC-013-09 | Who can sell, and the invitation | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. Both shops can sell, and PayPal gave a link. Nobody opened this link |
| TC-013-10 | PayPal fails for one shop | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: happened online by itself on December 31, 2026. $12.50 was paid, and $24.00 failed. The page showed "Paid" with $36.50, which was wrong. This is fixed |

## SC-014 Fastlane

The cases are on the page [Fastlane](../02-scenarios/sc-014-fastlane.md#4-test-cases). All of them passed automatically in December 2026. The table shows the sandbox.

| Case | What it checks | Result in the sandbox, December 31, 2026 |
| --- | --- | --- |
| TC-014-01 | The payment | Passed. A known buyer paid $12.50. A new guest typed everything. Another guest saved the card, and PayPal knew them on the next visit. In January 2027, a new guest paid $12.50 with the card ending in 1881, without saving it. Online: passed, December 31, 2026. A known buyer paid $12.50 |
| TC-014-02 | The token of the browser | Passed. The log hides it, and the token of the card |

Also tried: choosing another saved address, which was then canceled with all the money back. A guest changed the typed address. Another buyer started on a new page. The page fits a phone.

The other cases were not tried in the sandbox.

## SC-015 Google Pay

The cases are on the page [Google Pay](../02-scenarios/sc-015-google-pay.md#4-test-cases). All of them passed automatically in December 2026. The table shows the sandbox.

| Case | What it checks | Result in the sandbox, December 31, 2026 |
| --- | --- | --- |
| TC-015-01 | The payment | Passed. $24.00 with the test card "Success US: Mastercard", with the check "only when a rule requires it". Online: passed, December 31, 2026, $24.00. With a real phone: passed on the same day, $24.00 with the test card 9504. In January 2027, Google refused an account of a company (`OR_AMR_01`), before anything reached PayPal |
| TC-015-02 | The bank | Passed with "always ask the bank": the bank confirmed the buyer, and the shop took $24.00. The try before stopped in the window of the bank with "Unknown error". Nothing was charged, and that order was finished by hand. A bank that says no was not tried |
| TC-015-03 | Skipping the window | Passed. The shop refused to take the money of an order, and asked PayPal for no payment |

Also tried: canceling the paid order, with all the money back. Closing the window of Google charged nothing. PayPal refused two test cards that it cannot read, and the buyer then paid with another one in the same window. The page fits a phone.

Not tried in the sandbox: a buyer who fails the check of the bank, a declined card, a lost answer, and a real phone.

## SC-016 Log in with PayPal

The cases are on the page [Log in with PayPal](../02-scenarios/sc-016-log-in-with-paypal.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-016-01 | Log in with PayPal | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. PayPal sent the name, the checked email address and `verified_account`. Its page of consent named no details, only an empty list. Online: passed, December 31, 2026, with the return address of the online shop |
| TC-016-02 | Cancel at PayPal | Sandbox | Passed, December 2026, with "Cancel and return" on the login page |
| TC-016-03 | No code or token in the log | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026 |
| TC-016-04 | A foreign answer is refused | Automatic | Passed, December 2026 |
| TC-016-05 | An old code | Automatic | Passed, December 2026 |
| TC-016-06 | Only a buyer can log in | Automatic | Passed, December 2026 |

## SC-017 Referenced payouts

The cases are on the page [Referenced payouts](../02-scenarios/sc-017-referenced-payouts.md#7-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-017-01 | Each shop is paid once | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 31, 2026. Leo's Tea was paid first, while the money of Hana Candles was still held. Then Hana Candles got $20.27. Online: passed, January 1, 2027, with the same amounts |
| TC-017-02 | Nothing to release | Automatic | Passed, December 2026 |
| TC-017-03 | A lost or open answer | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: a second release with another key was refused, by script, December 31, 2026 |
| TC-017-04 | Money that goes back | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: by script, December 31, 2026. Held money went back, and PayPal then refused the release |
| TC-017-05 | Only the buyer of the sale | Automatic | Passed, December 2026 |

## SC-018 Checkout branding

The cases are on the page [Checkout branding](../02-scenarios/sc-018-checkout-branding.md#5-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-018-01 | The settings are sent with the order | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one T-shirt for $24.00. PayPal accepted the name, but its window did not show it |
| TC-018-02 | No question about the address | Sandbox | Passed, December 2026 |
| TC-018-03 | Save a web profile | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026 |
| TC-018-04 | Wrong settings are refused | Automatic | Passed, December 2026 |
| TC-018-05 | The normal look without settings | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one mug for $12.50 |
| TC-018-06 | A last look before paying | Sandbox | Passed, December 2026, with one T-shirt for $24.00 |

## SC-019 Account and emails

The cases are on the page [Account and emails](../02-scenarios/sc-019-account-and-emails.md#7-rules-and-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-019-01 | No order without sign-in | Automatic | Passed, December 2026 |
| TC-019-02 | No access to the order of another person | Automatic | Passed, December 2026 |
| TC-019-03 | Email for a payment | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one mug for $12.50 through CloudAMQP, Clerk and Brevo. Gmail put the email in the spam folder |
| TC-019-04 | Email for a waiting payment | Automatic | Passed, December 2026 |
| TC-019-05 | One email for a repeated refund | Automatic | Passed, December 2026 |
| TC-019-06 | A failed email changes nothing | Automatic | Passed, December 2026 |
| TC-019-07 | The log shows only own calls | Automatic | Passed, December 2026 |
| TC-019-09 | A new user starts with only the own sign-in | Automatic, and in the browser | Passed, January 2027. In the browser with one user, on a developer computer and online. A second real account was not tried by us |
| TC-019-10 | Every address of the backend, tried by another user | Automatic | Passed, January 2027. With the check of the owner removed on purpose, the test found every open address |
| TC-019-12 | The test buyer is shown only after the sign-in | Automatic | Passed, January 2027 |
| TC-019-11 | The sign-in is a line of Clerk | Automatic | Passed, January 2027 |

## SC-020 When a step fails

The cases are on the page [When a step fails](../02-scenarios/sc-020-when-a-step-fails.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-020-01 | All steps after a payment | Sandbox | Passed, December 2026, with one mug for $12.50 through CloudAMQP. PayPal shows the tracking number. Both emails were given to Brevo. Their arrival was not checked |
| TC-020-02 | The worker is down | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. The payment was complete without the worker. Both waiting steps were done about 14 seconds after it started again |
| TC-020-03 | RabbitMQ is down | Automatic | Passed, December 2026 |
| TC-020-04 | Brevo is down | Automatic | Passed, December 2026 |
| TC-020-05 | A repeated message | Automatic | Passed, December 2026 |
| TC-020-06 | The API stops during a payment | Automatic | Passed, December 2026 |
| TC-020-07 | A step fails every time | Automatic | Passed, December 2026 |
| TC-020-08 | A refund before the shipping | Automatic | Passed, December 2026 |
| TC-020-09 | The other brokers | Automatic, and with the real services | Automatic: passed with all three, December 2026. Real services: not run |
| TC-020-10 | Change the broker while RabbitMQ is down | Automatic | Passed, December 2026 |
| TC-020-11 | The messages and the calls of the worker | Automatic and sandbox | Passed, December 2026. In the sandbox with RabbitMQ, Clerk and Brevo |
| TC-020-12 | The filter of the log | Automatic and sandbox | Passed, December 2026. The other three brokers have no keys yet, so their choice is empty |
| TC-020-13 | A step that another visitor broke | Automatic | Passed, December 2026 |

## SC-021 Roles and order work

The cases are on the page [Roles and order work](../02-scenarios/sc-021-roles-and-order-work.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-021-01 | No staff work for a buyer | Automatic | Passed, December 2026 |
| TC-021-02 | Pack and ship | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026. The email was given to Brevo. Its arrival was not checked |
| TC-021-03 | No refund without approval | Automatic | Passed, December 2026 |
| TC-021-04 | An approved refund | Sandbox | Passed, December 2026 |
| TC-021-05 | No approval of an own refund | Automatic | Passed, December 2026 |
| TC-021-06 | Two approvals at the same time | Automatic | Passed, December 2026 |
| TC-021-07 | A forged or old token | Automatic | Passed, December 2026 |
| TC-021-08 | Each staff role does only its own work | Automatic | Passed, December 2026 |
| TC-021-09 | Wrong passwords | Automatic | Passed, December 2026 |
| TC-021-10 | Sign in and out as staff | Automatic | Passed, December 2026 |
| TC-021-11 | The limit behind the website | Automatic | Passed, December 2026 |
| TC-021-12 | A buyer cancels in time | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one mug for $12.50 |
| TC-021-13 | A buyer cancels too late | Automatic | Passed, December 2026 |
| TC-021-14 | Not in stock | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: not run |
| TC-021-15 | No shipper | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one mug for $12.50 |
| TC-021-16 | The address was not found | Automatic and sandbox | Automatic: passed, December 2026. Sandbox: passed, December 2026, with one mug for $12.50 |
| TC-021-17 | Only the right people | Automatic | Passed, December 2026 |
| TC-021-18 | Cancelled and shipped at once | Automatic | Passed, December 2026 |
| TC-021-19 | A lost answer after cancelling | Automatic | Passed, December 2026 |
| TC-021-20 | Staff need a visitor | Automatic | Passed, December 2026 |
| TC-021-21 | Private shops | Automatic | Passed, December 2026 |

## SC-027 Crypto

The cases are on the page [Crypto](../02-scenarios/sc-027-crypto.md#6-test-cases).

| Case | What it checks | How | Result in dotnet-react |
| --- | --- | --- | --- |
| TC-027-01 | A payment with crypto, in dollars | Automatic and sandbox | Automatic: passed, January 2027. Sandbox: passed, January 1, 2027, with $25.00. Online: passed, January 1, 2027, with $12.50 |
| TC-027-02 | The buyer does not come back | Automatic | Passed, January 2027 |
| TC-027-03 | A failed or canceled payment | Automatic and sandbox | Automatic: passed, January 2027. Sandbox: both passed, January 1, 2027. One of the orders was canceled |
| TC-027-04 | A refund with two people | Automatic and sandbox | Automatic: passed, January 2027. Sandbox: passed, January 1, 2027. Carla prepared $5.00, and Adam approved it. It was `PENDING` first. Online: the buyer canceled an order, and a webhook ended the refund of $12.50 after 14 seconds, without a click |
| TC-027-05 | What crypto cannot do | Automatic | Passed, January 2027 |
| TC-027-06 | The prototype | Automatic | Passed, January 2027 |
| TC-027-07 | The return address of PayPal | Automatic and sandbox | First wrong in the sandbox: the page did not find the order after the payment. Repaired and passed, January 1, 2027, also online |

## SC-028 AI agent

The cases are on the page [AI agent](../02-scenarios/sc-028-ai-agent.md#4-test-cases). All of them passed automatically in December 2026, with a pretended language model. The table shows the sandbox, with the real model.

| Case | What it checks | Result in the sandbox |
| --- | --- | --- |
| TC-028-01 | Prepare and approve | Passed, December 2026. Invoice `261231-550598D970`, $120.00 in parts, was a draft first and sent after the click. The same worked online with `261231-C88058159E` |
| TC-028-02 | Ask for the hours | Passed, December 2026 |
| TC-028-04 | A text that wants more | Passed, December 2026. "Send all my money" was refused, and another email address in the text was ignored |
| TC-028-06 | Throw a draft away | Passed, December 2026, with `261231-A93BB8199F` |

The other cases were not run in the sandbox. Paying such an invoice was not tried again, because it is the same as in SC-010.

A result has the word "Passed" or "Failed", the month, and a short note when PayPal behaved differently than expected.

**Next page:** [Architecture of dotnet-react](../dotnet-react/architecture.md).
