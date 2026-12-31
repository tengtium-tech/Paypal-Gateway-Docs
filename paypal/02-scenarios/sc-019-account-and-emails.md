# SC-019: account and emails

Version 1.0 | January 2027 | Status: first version.

A visitor signs in with a real email address, and gets the emails that a real store would send: payment received, refund sent, parcel on its way. Every other scenario uses this account.

## The use case

> Maya asks: "Does my customer get a receipt?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Clerk for the sign-in | my own passwords | The shop never sees a password, and the email address is checked |
| Another program sends the emails | sending them while the buyer waits | A slow email must not slow down a payment |
| Messages without an email address | putting it into every message | Only the step that writes the email asks for the address |

## How I built it

| Part | What it does |
| --- | --- |
| Website | Opens the window of Clerk, and shows the pass with each request |
| API | Checks the pass, and takes the person only from there |
| Worker | Asks Clerk for the address, and gives the email to Brevo |
| Database | The list of emails that were sent, so the same message does not send a second one |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

- **Sign-in:** the demo knows who is using it, and shows each buyer only their own orders.
- **Emails:** the demo user sees the result of a payment in a real inbox. PayPal's sandbox does not do this, because its test accounts have made-up addresses such as `sb-…@personal.example.com`.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Demo user | Signs in as a buyer. Staff have [their own sign-in](sc-021-roles-and-order-work.md#3-how-staff-sign-in) |
| Clerk | Keeps the accounts, checks the email address and sends the sign-in emails |
| Backend | Checks who is asking, and sends the payment emails |
| Brevo | Delivers the payment emails |

The demo user has two different logins. The **Clerk account** opens the demo, with a real email address. The **PayPal sandbox account** pays in the PayPal window, with test money.

### The test buyer

A visitor has no account in the sandbox of PayPal, so the demo lends one. After the sign-in with Clerk, the pages where the buyer signs in at PayPal show its email address and password. It lives in the United States, because [Pay Later](sc-003-pay-later.md) and [Venmo](sc-022-venmo.md) need a buyer from there. The other pages work with it too.

- It is only for the PayPal window. It never opens the demo.
- **Everybody shares it, and the shop still stays private.** The backend looks at the Clerk user, and never at the PayPal account. So a visitor sees only their own orders, refunds and log lines in the demo.
- Somebody who signs in on the website of the PayPal sandbox with this account sees all of its test payments. The demo cannot change that. There is only test money.
- The password is the setting `TestBuyer:Password` of the API. It is in no file of the project. Without it, the box does not appear.
- No seller account is lent. A seller could refund payments, or change the shop for everybody.

## 3. What must be true before

- The demo has its own application at Clerk, as the [setup page](../03-reference/03-sandbox-setup.md#sign-in-with-clerk) describes.
- Brevo has a verified sender, as the [setup page](../03-reference/03-sandbox-setup.md#emails-with-brevo) describes.

## 4. The steps

1. The visitor looks at the products. This needs no account.
2. The visitor clicks the PayPal button and is asked to sign in or to create an account.
3. The visitor chooses Google, Apple or Microsoft, or types an email address and the code that Clerk sends to it.
4. The visitor pays, as in [SC-001](sc-001-online-store.md). The backend writes the number of the Clerk user on the PayPal order.
5. PayPal confirms the payment. The worker, a part of the backend, sends "Payment received" to the address that Clerk checked.
6. A refund or a tracking number sends the next email.

The sign-in. How the emails are sent is on the page [When a step fails](sc-020-when-a-step-fails.md).

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Sam signs in. Sign in: 1, Sam to Clerk: signs in; 2, Clerk to Website: the pass. Use the shop: 3, Sam to Website: opens "Your orders"; 4, Website to API: request + pass; 5, API to Clerk: public keys?; 6, Clerk to API: the keys; 7, API to API database: orders of Sam?; 8, API database to API: the orders; 9, API to Website: only the orders of Sam.](../story/images/seq-signin.png)

## 5. The emails

| Email | When | Sent by |
| --- | --- | --- |
| Sign-in code, security notice | Signing in or creating an account | Clerk |
| Payment received | The capture is `COMPLETED` | Backend |
| Payment is waiting | The capture is `PENDING` | Backend |
| Refund sent | PayPal confirms the refund | Backend |
| Order cancelled | The buyer or operations cancelled the order | Backend |
| Parcel on its way | A tracking number was added | Backend |

Clerk sends only the emails of the sign-in. Its [email templates](https://clerk.com/docs/guides/customizing-clerk/email-sms-templates) are for sign-in messages, so payment emails need another service. Later scenarios add their own emails, such as a renewed subscription or an opened dispute.

Brevo accepts a key with each email, and refuses a second email with the same key for [30 minutes](https://developers.brevo.com/docs/heterogenous-versions-batch-emails). The worker uses this for the case that the answer of Brevo gets lost. It also keeps its own list of the emails that were sent.

## 6. When something goes wrong

| When | What happens |
| --- | --- |
| The session has ended | The backend answers 401, and the website asks the user to sign in again |
| Somebody opens the order of another person | The answer is "Order not found" |
| The email cannot be sent | The payment stays as it is. The email is tried again later, as [SC-020](sc-020-when-a-step-fails.md) describes |
| The email limit of the day is reached | The payments keep working. The worker tries again for about seven hours, and then sets the email aside |

**The log of a user** starts with "Clerk says who you are". The browser talks to Clerk alone, so our backend makes no call here. It checks the signed session token, and shows what is in it. The first line of PayPal comes when the user does something at PayPal, such as paying. The call for the access token is only in the log of the user who caused it. Later users share this token for some hours, so they may not see the call.

## 7. Rules and test cases

Rules: BR-012 to BR-015, on the [rules page](../03-reference/04-rules.md).

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-019-01 | Nobody is signed in | An order is created through the API | The answer is 401, and PayPal is not called |
| TC-019-02 | Two buyers have an account | One opens or captures the order of the other | The answer is "Order not found", and nothing changes |
| TC-019-03 | A signed-in user pays | The capture is `COMPLETED` | One "Payment received" email arrives with the right amount |
| TC-019-04 | A signed-in user pays | The capture is `PENDING` | The email says "waiting", and not "received" |
| TC-019-05 | A refund is repeated after a lost answer | PayPal confirms it | One refund exists, and one email arrives |
| TC-019-06 | Brevo does not answer | The user pays | The payment is shown as paid |
| TC-019-07 | Two buyers use the demo | One opens the log | Only their own calls are there |
| TC-019-09 | Another buyer has paid | A new user signs in | The log has one line, their own sign-in. The token itself is hidden |
| TC-019-10 | One user has a record of every kind | Another user, and their administrator, try every address of the backend with these numbers | Everything is refused, no list shows a record, and nothing changes |
| TC-019-12 | The test buyer has a password in the settings | Somebody asks for it, without and with a sign-in | Without: 401. With: the email address and the password |
| TC-019-11 | A user has signed in | They open the log | The sign-in is a line of Clerk, and not of PayPal |

## 8. What it does not do

- It does not say what staff may do. That is [SC-021](sc-021-roles-and-order-work.md).
- The email address of the PayPal test account gets no email from us.
- Apple lets a person hide their email address. Clerk then gets a forwarding address of Apple, and our emails may not arrive there until the sender is registered at Apple.
- The buyer does not see on the website whether an email was sent. Staff see it on the order.
- Test limits of Clerk apply: a development application has at most [100 users](https://clerk.com/docs/guides/development/managing-environments) and [100 emails a month](https://clerk.com/docs/guides/development/testing/test-emails-and-phones).

**Next page:** [SC-020 When a step fails](sc-020-when-a-step-fails.md).
