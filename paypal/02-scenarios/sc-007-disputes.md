# SC-007: Disputes

Version 1.0 | January 2027 | Status: first version.

"My parcel never came." The buyer does not tell the shop. The buyer tells PayPal, and asks for the money back. Now the shop has a limited time to answer.

## The use case

> Maya is angry: "A customer says that the parcel never came. But I sent it!"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| The dispute stands beside the order | working on the website of PayPal | The proof, such as the tracking number, is already in the order |
| Show only the answers that PayPal offers now | my own rules | PayPal sends a link for each possible answer, so the shop does not guess |
| No refund while a dispute is open | leaving it to the staff | If not, the money could go back twice |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The check of each webhook is left out here. It is on the page [Webhooks](sc-006-webhooks.md).

![UML sequence diagram, Sam complains at PayPal. Complaint: 1, Sam to PayPal: "It never came"; 2, PayPal to API: webhook: new dispute; 3, API to PayPal: read the dispute; 4, PayPal to API: possible answers; 5, API to API database: saves it, no refunds now. Answer: 6, Carla to API: sends the evidence; 7, API to PayPal: tracking number; 8, PayPal to API: accepted. Decision: 9, PayPal to API: webhook: decided; 10, API to PayPal: read the dispute; 11, PayPal to API: who won; 12, API to API database: saves the result.](../story/images/seq-dispute.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The dispute with the time that is left, and one button for each possible answer |
| API | `Shop.SendEvidenceAsync` for one person, and `PrepareSettlementAsync` with `ApproveSettlementAsync` for money, with two |
| PayPal part | `IHandleDisputes`: read, write, offer, accept, and send evidence |
| Database | The dispute, and each offer with its state, also "not known yet" |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

| Without this | With this |
| --- | --- |
| Somebody must look at the website of PayPal every day | The dispute stands beside the order, with the time that is left |
| Staff search for the tracking number and copy it | The evidence takes the tracking numbers from the order |
| One person can give the money away | Money needs two people, like a refund |

## 2. The steps

1. The buyer opens a dispute in the [Resolution Center of the sandbox](https://www.sandbox.paypal.com/disputes/).
2. PayPal sends `CUSTOMER.DISPUTE.CREATED`. On a developer computer, the button "Ask PayPal about this order" looks for it.
3. The backend reads the dispute at PayPal, and saves it at the order.
4. A cashier answers. PayPal sends the next event when something changes.
5. At the end, PayPal closes the dispute, and the backend reads the order again. The money may have gone back.

## 3. First they talk, then PayPal decides

| Stage | What happens | What the shop can do |
| --- | --- | --- |
| Inquiry | The buyer and the shop look for an answer together. If nobody makes it a claim, it closes after 20 days | Write to the buyer, offer a part of the money, give everything back, or let PayPal decide |
| Claim | PayPal decides | Send evidence, or give everything back |

PayPal sends a link for each answer that is possible now. The page shows a button only for these links, so the demo does not guess the rules of PayPal.

## 4. Who may do what

| Work | Who |
| --- | --- |
| See a dispute | The buyer of the order, and staff |
| Send evidence, write to the buyer, let PayPal decide | A cashier or an administrator, alone |
| Prepare an offer, or giving everything back | A cashier or an administrator |
| Approve or refuse it | Another administrator |
| Decide as PayPal | An administrator, only in the sandbox |

The buyer answers on the website of PayPal, not in the shop. In the shop, the buyer only sees what happens.

While a dispute is open, the shop refuses a refund and cancelling the order. If not, the money could go back twice.

**PayPal holds the money.** In the sandbox, the payment went from `COMPLETED` back to `PENDING`, with the reason `BUYER_COMPLAINT`. PayPal also added a refund that is `PENDING`, for the amount without its fee. Nothing went back to the buyer at that moment. When the dispute ends, this refund becomes `FAILED`, and a real refund stands beside it if the buyer gets the money. So the shop still counts the order as paid, and sends no email about it.

**The kind of evidence depends on the reason.** When the parcel never came, PayPal wants `PROOF_OF_FULFILLMENT`, also without a tracking number. In the sandbox, it refused `OTHER` with `EVIDENCE_TYPE_IS_NOT_ALLOWED`. For the [other reasons](https://developer.paypal.com/platforms/disputes/reference/dispute-reasons), the shop sends `OTHER`, and writes the tracking numbers into the text.

**After "Ask the shop for evidence", another kind is needed.** The sandbox then asks for `PROOF_OF_FULFILLMENT`, `PROOF_OF_REFUND` and `PROOF_OF_DELIVERY_SIGNATURE`, but it refuses the first one with `EVIDENCE_TYPE_IS_NOT_ALLOWED`. The page of PayPal does not explain this. So the shop tries `PROOF_OF_FULFILLMENT` first, and after this refusal it sends `PROOF_OF_DELIVERY_SIGNATURE`. Both calls are in the log. The dispute at PayPal does not show the tracking number afterwards, so the shop also writes it into the text.

**PayPal needs time after each step.** The new dispute was in the API after about 3 minutes, and the possible answers came a little later. After a message to the buyer, it took about 20 seconds. In between, no answer is possible, and the page says so. The decision in the sandbox needs the most patience: it was possible about 29 minutes after the evidence.

**A known tracking number changes the way.** The shop sends every tracking number to PayPal when a parcel leaves. For such an order, PayPal showed the number to the buyer before the complaint. When the buyer complained anyway, the dispute became a claim at once, without the talk between the buyer and the shop.

**While PayPal decides, the shop can still add something.** PayPal then offers `provide-supporting-info`, which takes only text. The button is the same, "Send evidence", and the shop writes the tracking numbers into the text.

## 5. A lost answer

PayPal may accept an offer, and its answer gets lost. The answer then stays at "Result not known yet". "Send again" first reads the dispute. When PayPal already knows the offer, nothing is sent a second time.

## 6. Playing PayPal

In reality, the staff of PayPal decide a claim. In the sandbox, nobody does this. PayPal has [two calls](https://developer.paypal.com/api/customer-disputes/v1/) for it that exist only there: one decides, and one asks the shop for more evidence. The buttons are under "Play PayPal".

## 7. Setup

The app at PayPal needs the feature "Customer disputes". Both sellers of the demo have it: PayPal answered the question about disputes for an order of each.

A webhook from before this scenario does not get the events about disputes. When the online shop starts, it adds them to its two webhooks.

## 8. Rules and test cases

Rules: BR-023, BR-034, BR-035 and BR-036.

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-007-01 | The buyer opened a dispute at PayPal | The shop asks PayPal | The buyer and staff see it. Another buyer does not |
| TC-007-02 | A claim about a shipped order | A cashier sends evidence, and PayPal decides for the shop | PayPal got the tracking number, and the shop keeps the money |
| TC-007-03 | A claim about an order without a parcel | A cashier sends evidence | PayPal gets only the words. The kind of evidence fits the reason |
| TC-007-04 | A dispute | One person prepares giving the money back, and another administrator approves it | The money goes back once |
| TC-007-05 | A dispute | An offer is prepared and approved | PayPal hears it only after the approval, and then the buyer must answer |
| TC-007-06 | An offer is prepared | An administrator refuses it | No money moves |
| TC-007-07 | The answer of PayPal gets lost | The administrator sends it again | PayPal gets it once |
| TC-007-08 | An open dispute | Somebody wants to refund or cancel the order | The shop refuses it until the dispute is closed |
| TC-007-09 | An inquiry | The cashier writes, and makes it a claim. PayPal asks for more evidence, and the cashier sends it | Each answer is possible only at its time. When PayPal refuses the first kind of evidence, it gets the second one |
| TC-007-10 | Each role | They try the work of another one | It is refused |
| TC-007-11 | A dispute | Its event arrives | The dispute is at the order, without a click |
| TC-007-12 | A webhook from an older version | The online shop starts | The webhook also gets the events about disputes |
| TC-007-13 | PayPal holds the money for a dispute | The shop reads the order | The order is still paid, and no email is sent |
| TC-007-14 | A claim about an order that was not shipped | PayPal decides for the buyer | The money goes back once, the order is refunded and stopped, and the dispute is closed |

## 9. What it does not do

- It sends no files as evidence, such as a photo. Words and tracking numbers only.
- It has no appeal after a decision.
- It sends no email of its own. PayPal writes to the buyer and to the seller.
- It does not simulate a chargeback, where the buyer complains at the bank of the card.

**Next page:** [SC-016 Log in with PayPal](sc-016-log-in-with-paypal.md).
