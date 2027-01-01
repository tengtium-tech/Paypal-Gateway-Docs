# Demo script

Version 1.0 | January 2027 | Status: first version.

A walk through the demo in about 15 minutes. It buys one thing, breaks something on purpose, sends the parcel and gives money back. It needs no PayPal account of your own.

Open the demo: <https://payment-gateways-demo.tengtiumsoftware.workers.dev>. **Never enter a real card.**

## Before the start

- Sign in with your own email address, or with Google, Apple or Microsoft. The receipts go there. Look also in the spam folder.
- Open the staff page in a second tab of the same browser, by adding `/staff` to the address. Choose a role there, and click "Sign in". The password is already filled in. To change the role, click "Sign out", and choose another one.
- Nobody else sees what you do. Your shop is private.

## Part 1: buy something

| Step | What to do | What to look for |
| --- | --- | --- |
| 1 | Sign in, and look at the dark panel | The first line: Clerk says who you are. On your first visit, PayPal is not there yet |
| 2 | Open "Cards". "Card fields in the shop" is already chosen | The fields belong to PayPal, and not to the shop |
| 3 | Copy the first card under "Test cards", and pay with it. The [list of test cards](../02-scenarios/sc-004-cards.md#7-test-cards) has more. If the shop says that the payment did not finish, click "Pay" again: PayPal's sandbox fails now and then | The order says "Paid" only after the answer of PayPal |
| 4 | Open the lines of PayPal in the panel | What we sent on one side, and what came back on the other |

You can also use the PayPal button on the page "Online store". When PayPal asks you to sign in, use the test buyer that the page shows. Do not use it to open the demo: that is what your own account is for.

## Part 2: break something

| Step | What to do | What to look for |
| --- | --- | --- |
| 5 | As Adam, open "Failed steps", and click "Break it" under "Email" | The email step says "Broken" |
| 6 | Buy again | The order is paid, although the email is broken |
| 7 | Wait about half a minute, until the step is in the list as "Failed". Click "Repair", and then "Try again" | The email arrives. Nothing was charged twice |

## Part 3: send it

| Step | What to do | What to look for |
| --- | --- | --- |
| 8 | As Olivia, open "To pack", and click "Packed" at your order | The order leaves the list. It is now in the list "To ship", which Olivia does not have |
| 9 | As Sofia, open "To ship", and click "Hand to shipper" | The panel shows how PayPal gets the tracking number |

## Part 4: give money back

| Step | What to do | What to look for |
| --- | --- | --- |
| 10 | As Carla, open the shipped order under "All orders", and prepare a refund of $5.00 with a note | The panel shows no call to PayPal |
| 11 | As Adam, open "Refunds", and approve it | Now PayPal is asked, and you get an email |
| 12 | As Adam, prepare another refund on the same order | Adam has no button to approve it. Bea has one |

## Part 5: try to cheat

| Step | What to do | What to look for |
| --- | --- | --- |
| 13 | As the buyer, open "Declines", and pay with "Card: not enough money" | What the buyer reads. In the panel, PayPal answers `COMPLETED` for the order, but `DECLINED` for the payment |
| 14 | Open "Webhooks", and click "Send a fake message" | PayPal says `FAILURE`, and the shop refuses the message |

## More to see

| If you like | Open |
| --- | --- |
| A sentence that becomes a bill | "AI agent" |
| One payment for two shops | "Marketplace", with the test buyer that the page shows |
| A QR code at the counter | "In store", with the test buyer that the page shows |
| Paying with a phone | "Google Pay", with a personal Gmail account and the card ending in 9504 |
| Choosing the message broker | "Message broker", as Adam |

**Next page:** [Scenario list](../02-scenarios/README.md).
