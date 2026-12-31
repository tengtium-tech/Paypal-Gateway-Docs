# The money goes back

Version 1.0 | January 2027 | Status: first version.

*Chapter 7 of [the story](README.md): the money goes back, and two people must agree.*

> Maya asks: "Can my cashier just give money back?"

The mug has a scratch, and Sam should get $5.00 back. Carla can prepare this. But one person alone must not send money out of a shop, by mistake or on purpose.

![UML sequence diagram, A refund needs two people. Prepare: 1, Carla to API: give back $5.00; 2, API to API database: refund is prepared. Approve: 3, Adam to API: approve; 4, API to API database: another person? Yes; 5, API to PayPal: refund $5.00; 6, PayPal to API: COMPLETED; 7, API to API database: refunded + message. Tell Sam: 8, API to Broker + worker: refund sent; 9, Broker + worker to Sam: email.](images/seq-refund.png)

| Step | What happens |
| --- | --- |
| 1, 2 | Carla writes the amount and the reason. PayPal hears nothing yet |
| 3, 4 | Adam approves it. The API compares the **persons**, not the roles: Adam cannot approve a refund that Adam prepared, so there is Bea |
| 5 to 7 | Only now does the API ask PayPal |
| 8, 9 | Sam gets an email, after PayPal said that the money went back |

"Approved" and "refunded" are two different things. In between, PayPal can still say no, or say "later".

## Where two people are needed

- a refund, when staff give it
- a payout to several people
- an offer of money in a complaint

It is not needed when Sam cancels before the parcel leaves, and not for money that was only reserved.

## To remember

- **If it is your shop:** Let one person prepare a refund, and another one approve it.
- **If you build it:** Compare the two persons, not only their roles. Say "refunded" only when PayPal says so.

## Read more

[Refund](../02-scenarios/sc-021-roles-and-order-work.md#refund), [Payouts](../02-scenarios/sc-011-payouts.md) and [Disputes](../02-scenarios/sc-007-disputes.md#4-who-may-do-what).

**Next page:** chapter 8, [Something goes wrong](08-something-goes-wrong.md).
