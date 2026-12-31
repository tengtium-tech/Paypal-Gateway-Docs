# Rules

Version 1.0 | January 2027 | Status: first version.

These rules are true in every scenario and every variant. They keep the money correct and the keys safe.

## Money

| ID | Rule | Why |
| --- | --- | --- |
| BR-001 | The backend sets every price from its own product list. A price from the browser is ignored | Anybody can change what a browser sends |
| BR-002 | An order has one product from the list, with a quantity from 1 to 10 | A wrong request stops before it reaches PayPal |
| BR-003 | Only PayPal's answer to the backend can say that an order is paid. The approval in the browser is not a payment | A browser can be closed, or can lie |
| BR-004 | "Paid" is shown only when the capture is `COMPLETED` | A payment can also wait or be declined |
| BR-005 | A `POST` that changes something at PayPal has an idempotency key. The key is used again only when the result is not known | A double click or a lost answer must not move money twice |
| BR-006 | A refund is above zero and has at most two decimals. Without an amount, everything that is left goes back | PayPal checks that a refund is not higher than what is left |
| BR-007 | Tracking is added only to an order that was captured | There is nothing to ship before |
| BR-029 | A buyer who comes back from their bank has not proved a payment. Only PayPal's answer counts, and the backend also asks without the buyer | Anybody can open the return address, and a buyer who paid can close the browser |
| BR-028 | A declined order is not captured again. The buyer starts a new one | PayPal would try the same card again, also with the same key |
| BR-027 | A payment with the card fields is captured only after the backend checked the answer of the bank | PayPal takes the money also when the buyer skipped the page of the bank, or when a browser chose a weaker check |

## Safety

| ID | Rule | Why |
| --- | --- | --- |
| BR-008 | The address of the sandbox is fixed in the code. No setting can change it to the live system | A wrong setting must never move real money |
| BR-009 | The secret and the access token stay in the backend. They are never in the browser, the log or the project files | Whoever has them can act as the seller |
| BR-010 | The backend answers only requests for the host names in its configuration. On a developer computer, this is only `localhost`. Online, every request must come through the website | Fewer open doors are safer |
| BR-011 | Every call to PayPal is logged with its time, state, debug ID, headers and content, without the secret, the access token and the number of a card | What we sent and what PayPal answered is the most important part of the demo |
| BR-012 | Creating an order needs a signed-in buyer. A buyer can read and capture only their own orders, and sees only their own calls in the log | An order number alone must not open the order of another person |
| BR-032 | A message at the webhook address counts only after PayPal confirmed that it sent it | The address is open to everybody |
| BR-033 | An event changes an order only through a new look at PayPal, and each event is used once | Events can arrive twice, late, or in the wrong order |
| BR-024 | A key comes only from the secret store or from user secrets. It is never in the code, a container image, a deployment file or the log. A missing key is reported by its name. Only the sample passwords of staff for a developer computer are in a file, and the demo online has other ones | An image and a file are copied to many places |

## Roles

| ID | Rule | Why |
| --- | --- | --- |
| BR-020 | The backend checks the role for each request. Only the sign-in of staff gives a role, and everybody else is a buyer | A hidden button protects nothing |
| BR-037 | Staff see and change only the shop of the visitor who is signed in with Clerk. The backend adds this to every question to the database, and takes the visitor only from the checked token | The sample accounts of staff are public, so the account alone says nothing about whose order it is |
| BR-021 | Nobody can approve a refund that they prepared. The persons are compared, not the roles | One person alone must not send money back |
| BR-022 | PayPal is asked for a refund only after the approval, and an approval counts once. The only exception is BR-025 | A prepared refund is only a wish |
| BR-023 | Accepting a dispute, or offering money in it, needs two people like a refund. Sending evidence needs one | Accepting gives the money back. Evidence moves no money, and PayPal waits only a limited time for it |
| BR-034 | While a dispute is open, the shop refuses a refund and cancelling for this order | The money could go back twice: once from the shop, and once from the dispute |
| BR-035 | Before each answer in a dispute, the shop reads it at PayPal, and allows only what PayPal allows now | The buyer, PayPal or another cashier may have changed it a moment ago |
| BR-036 | Money that PayPal holds because of a dispute counts as paid, and not as returned | Only the result of the dispute decides who gets the money |
| BR-025 | A buyer can cancel until the parcel leaves the store, and gets everything back without an approval | Nothing has left the store, and the money can only go back to the person who paid |
| BR-026 | An order is either cancelled or shipped, never both. The refund of a cancelled order cannot be refused | The buyer must not end up with the parcel and the money, or with neither |

## Emails

| ID | Rule | Why |
| --- | --- | --- |
| BR-013 | An email about money is sent only after PayPal confirmed the result, and only to the address that Clerk checked | An email must never promise something that did not happen, or reach a stranger |
| BR-014 | An email that fails never changes a payment or a refund | The money is more important than the message |
| BR-015 | Every email says that it comes from a demo and that no real money moved | Nobody should take it for a real receipt |

The log can show the name and address of a **test** buyer. This is one more reason to use only test accounts.

## Messages

| ID | Rule | Why |
| --- | --- | --- |
| BR-016 | The paid order and its message are saved in one transaction | There must never be a paid order that nobody hears about |
| BR-017 | The API saves that it is about to capture before it asks PayPal. After a restart, it asks PayPal about each unfinished payment | The money can be taken while the answer gets lost. No answer never means "not paid" |
| BR-018 | Each step remembers the messages that it has finished. The same message changes nothing the second time | A broker can bring a message twice |
| BR-019 | A message has no name, no email address and no secret | Messages are copied and kept in several places |
| BR-030 | The worker reports what it asked Clerk and Brevo. It hides every email address and leaves out all other data about the person first. A report that fails does not stop the email | The demo shows every service, but nobody should read the address of a buyer |
| BR-031 | The backend sets the delivery price, and checks it with the address at PayPal before it takes the money | The country comes through the browser, and somebody could name a cheaper one |

## Not ready for real money

This is a demo. A real store also needs at least alerts, a second step when staff sign in, and a log without personal data.

**Next page:** [Roadmap](../04-delivery/01-roadmap.md).
