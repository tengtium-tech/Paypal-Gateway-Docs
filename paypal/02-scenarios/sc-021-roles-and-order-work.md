# SC-021: roles and order work

Version 1.0 | January 2027 | Status: first version.

A buyer pays, a cashier looks after the money, operations staff pack the parcel, shipping staff send it, and an administrator approves what a cashier prepared. Each person sees only what their work needs.

## The use case

> Maya has helpers now: "Who may do what?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Compare the persons, not only the roles | a rule such as "an administrator may approve" | An administrator could approve their own refund |
| Fixed sample accounts for staff | asking visitors to make some | Everybody can try each role at once |
| A private shop for each visitor | one shop for all | Nobody sees the orders of another visitor |

## How I built it

| Part | What it does |
| --- | --- |
| Website | One page for staff, with the lists that belong to the role |
| API | `Staff` gives a cookie that names the role and the visitor. Each method of `Shop` checks both |
| Database | Who prepared and who approved. When two people click at the same time, only one wins |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

- **Clear work:** each step after the payment belongs to one role.
- **Safe money:** no staff member can send money back alone.
- **A real picture:** the same order is seen from five sides.

## 2. The five roles

| Role | Who it is |
| --- | --- |
| Buyer | Everybody who signs in with Clerk |
| Cashier | Looks after the payments, and prepares refunds and payouts |
| Operations | Packs orders, and cancels the ones that cannot be delivered |
| Shipping | Hands the parcels to the shipper, and says which ones came back |
| Administrator | Can do the work of the other staff, and also approves refunds and payouts, and handles failed steps |

| Task | Buyer | Cashier | Operations | Shipping | Administrator |
| --- | --- | --- | --- | --- | --- |
| Buy and pay | Yes | | | | |
| See orders | Only their own | The same ones | The same ones | The same ones | The same ones |
| Pack an order | | | Yes | | Yes |
| Extend a reservation, as in [SC-002](sc-002-charge-later.md) | | | Yes | | Yes |
| Hand a parcel to the shipper | | | | Yes | Yes |
| Say that a parcel came back | | | | Yes | Yes |
| Cancel an order | Their own, until the parcel leaves | | Until the parcel leaves, and after it came back | | As operations |
| Add a tracking number | | | | Yes | Yes |
| Prepare a refund | | Yes | | | Yes |
| Approve or refuse a refund | | | | | Yes, but not one that they prepared |
| Prepare a [payout](sc-011-payouts.md), or take unclaimed money back | | Yes | | | Yes |
| Approve or refuse a payout | | | | | Yes, but not one that they prepared |
| Try a failed step again | | | | | Yes |
| Break a step on purpose | | | | | Yes |
| See the log of the calls and messages | Only for their own orders | The same one | The same one | The same one | The same one |

Staff accounts do not buy. The cashier and operations are two roles, so the person who handles the parcel cannot also prepare its refund.

## 3. How staff sign in

- A visitor signs in with Clerk first, as the buyer. On the page `/staff`, the visitor then signs in again as staff, with a user name and a password. Staff have no accounts at Clerk.
- Every visitor has a private shop. Staff see and change only the orders, refunds, disputes and calls of the visitor who opened the page. The steps that an administrator breaks and the broker that is chosen count only for this shop.
- The backend takes the number of the visitor from the checked token of Clerk, and puts it into the cookie of staff. The page cannot choose another one.
- When another visitor signs in with Clerk in the same browser, the page signs the old staff account out.
- The accounts are fixed, and are in the settings of the backend. There are two administrators, because a refund and a payout need two people.
- The page shows the accounts, and choosing one fills in the form. The setting `Staff:FillInAccounts` turns this off.
- The backend gives the browser a cookie, which the code of a page cannot read. It works for eight hours.
- After ten tries in a minute, the backend refuses more for the rest of that minute.
- Somebody who signs in with Clerk is always a buyer, whatever the session token says.

## 4. The steps

### Pack and ship

1. The payment is complete. The fulfillment step makes a packing task.
2. Operations staff open the list "To pack", choose the order and click "Packed".
3. The shipping step makes a label with a tracking number. The shipper is only pretended.
4. The parcel waits in the list "To ship". Until it leaves, the order can still be cancelled.
5. Shipping staff click "Hand to shipper". The API adds the tracking number at PayPal, and the buyer gets the email.

### Cancel an order

| Who cancels | When | Why, for example | What happens with the money |
| --- | --- | --- | --- |
| Buyer | Until the parcel leaves the store | Changed their mind | It goes back at once |
| Operations | While the order is packed | Not in stock any more | An administrator approves the refund |
| Operations | While the parcel waits for the shipper | No shipper is available | An administrator approves the refund |
| Operations | After the parcel came back | The address was not found | An administrator approves the refund |

1. The order is cancelled, and the parcel stops at once. The buyer gets an email, with the reason when staff cancelled.
2. The demo prepares one refund for everything that is left. It replaces refunds that nobody has approved yet.
3. A buyer gets the money at once, because nothing has left the store. When staff cancel, another administrator approves the refund. It cannot be refused.

When a parcel cannot be delivered, shipping staff open the order, click "Parcel came back" and write the reason. The order is then in the list "Came back" of operations.

In the picture, Sam is the buyer, Olivia is operations, and Sofia is shipping:

![A paid order goes to "to pack", where Olivia packs it. Then it goes to "to ship", where Sofia hands it over, and then it is on its way, with the tracking number at PayPal. From "to pack" and "to ship", Sam or Olivia can cancel. When the address is not found, the parcel comes back, and Olivia cancels the order. After cancelling, all the money goes back.](../story/images/parcel.png)

Packing and sending, with every call and message. The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Pack and send. Olivia packs: 1, Olivia, Sofia to Website: clicks "Packed"; 2, Website to API: order is packed; 3, API to Message broker: order packed; 4, Message broker to Worker: order packed; 5, Worker to Message broker: label + number; 6, Message broker to API: label + number. Sofia hands over: 7, Olivia, Sofia to Website: "Hand to shipper"; 8, Website to API: parcel leaves; 9, API to PayPal: tracking number; 10, PayPal to API: saved; 11, API to Message broker: parcel shipped; 12, Message broker to Worker: parcel shipped; 13, Worker to Sam: email, through Brevo.](../story/images/seq-parcel.png)

### Refund

1. A cashier opens the order, types an amount and a reason, and prepares the refund. No money moves.
2. An administrator sees it in the list "Refunds to approve".
3. The administrator approves it. Only now does the backend ask PayPal.
4. PayPal confirms the refund, and the buyer gets the email.

![A refund starts as "prepared", and no money moves. When another administrator says no, it is "refused". When another administrator approves it, it is "sent", and PayPal is asked. PayPal confirms it, and it is "completed". Or PayPal refuses it, and it is "failed". Or PayPal is not finished, and it is "pending" until PayPal says "completed" or "failed".](../story/images/refund-states.png)

The refund, with every call. The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, A refund needs two people. Prepare: 1, Carla to API: give back $5.00; 2, API to API database: refund is prepared. Approve: 3, Adam to API: approve; 4, API to API database: another person? Yes; 5, API to PayPal: refund $5.00; 6, PayPal to API: COMPLETED; 7, API to API database: refunded + message. Tell Sam: 8, API to Broker + worker: refund sent; 9, Broker + worker to Sam: email.](../story/images/seq-refund.png)

## 5. When something goes wrong

| When | What happens |
| --- | --- |
| A buyer calls a request for staff | The answer is 403, and nothing changes |
| A buyer opens the order of another person | The answer is "Order not found" |
| An administrator approves their own refund | It is refused. The demo compares the persons, not the roles |
| Two administrators approve at the same time | One approval counts, and one refund is sent |
| The order was fully refunded before it was packed | It leaves the list "To pack" |
| An order is cancelled and shipped at the same moment | Only one of the two happens |
| PayPal does not answer when a buyer cancels | The order stays cancelled. An administrator sends the refund again from the list "Refunds" |
| PayPal does not answer to a refund | It stays as "Sent". It is sent again with the same idempotency key |

## 6. Test cases

Rules: BR-012, BR-020 to BR-022, BR-025 and BR-026, on the [rules page](../03-reference/04-rules.md).

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-021-01 | A user of Clerk, also with a role in the token | They call each request for staff | Each answer is 403, and nothing changes |
| TC-021-02 | A paid order | Operations click "Packed", and shipping "Hand to shipper" | The order gets a tracking number, and the buyer gets the email |
| TC-021-03 | A cashier prepared a refund | Nobody has approved it | PayPal is not called, and no money moves |
| TC-021-04 | A cashier prepared a refund | An administrator approves it | One refund exists at PayPal |
| TC-021-05 | An administrator prepared a refund | The same person approves it | It is refused |
| TC-021-06 | A prepared refund | It is approved twice at the same time | One refund exists at PayPal |
| TC-021-07 | A session token that is forged, old or made for another website | It is used for a request | The answer is 401 |
| TC-021-08 | A cashier, operations and shipping are signed in | Each does the work of the other | The answer is 403, and nothing changes |
| TC-021-09 | The sign-in page for staff | Somebody tries wrong passwords | Each is refused, and after ten tries also the right one, for a minute |
| TC-021-10 | A staff member | They sign in, and then sign out | The cookie is protected, and does not work afterwards |
| TC-021-11 | The demo is online, behind the website | Somebody goes around the website, or two visitors try wrong passwords | The first is refused. Each visitor has an own limit |
| TC-021-12 | A paid order whose parcel is still in the store | The buyer cancels | The parcel stops, all the money goes back at once, and the buyer gets the emails |
| TC-021-13 | A parcel that left the store | The buyer cancels | It is refused |
| TC-021-14 | An order that waits to be packed | Operations cancel, because it is not in stock | The parcel stops, and the money goes back after an administrator approved it |
| TC-021-15 | A packed parcel that waits for the shipper | Operations cancel, because there is no shipper | As in TC-021-14 |
| TC-021-16 | Shipping said that the parcel came back | Operations cancel, because the address was not found | As in TC-021-14 |
| TC-021-17 | Staff of another role, or another buyer | They cancel, ship or return an order | It is refused |
| TC-021-18 | A packed parcel | It is cancelled and shipped at the same moment | Only one of the two happens |
| TC-021-19 | A buyer cancels, and the answer of PayPal gets lost | An administrator sends the refund again | One refund exists at PayPal |
| TC-021-20 | A visitor opens the staff page | They sign in as staff without Clerk, or name the shop of another visitor | Without Clerk, it is refused. The named shop is ignored, and they get their own |
| TC-021-21 | Two visitors have orders | The staff of one try to see and change the order, refund, dispute, steps and log of the other | They see nothing of it, and everything is refused as "not found" |

## 7. What it does not do

- There is no page to add staff accounts. They are in the settings of the backend.
- There is no role for couriers, who bring the parcel to the door. The demo ends when the parcel is shipped.
- After the parcel has left, a buyer cannot ask for a refund in the demo. A cashier prepares it.
- A parcel that came back cannot be sent a second time. The order can only be cancelled.
- PayPal is not told that a parcel came back. Its tracking number stays on the order at PayPal.
- An order that waits for the payment cannot be cancelled. It moves no money until the buyer pays.

**Next page:** [Payment states](../03-reference/01-payment-states.md).
