# PayPal Features Demo

Version 1.0 | January 2027 | Status: first version.

Maya makes coffee mugs, and wants to sell them online. Maya asks Noah, a programmer: "Can you add a pay button?" Noah says yes, and has never used a payment gateway before.

This demo is for everybody who is like Maya or Noah. It shows 26 PayPal features, from one simple payment to a marketplace with many shops. You can try each one, and read what was sent to PayPal and what came back.

**[Open the demo](https://payment-gateways-demo.tengtiumsoftware.workers.dev)** or follow the [15-minute demo script](paypal/story/demo-script.md).

It uses the PayPal sandbox, which is PayPal's own test system. No real money moves. **Please never enter a real card or a real PayPal account.**

## How to pay in the demo

You need no PayPal account, no card and no bank account of your own. Sign in first, with your email address or with Google, Apple or Microsoft. Then each page shows what to use:

| Page | What to use |
| --- | --- |
| Pages where you sign in at PayPal, such as "Online store", "Pay Later" and "Marketplace" | The test buyer. The page shows the email address and the password |
| "Cards", "Fastlane" | The test cards on the page, each with a "Copy" button |
| "Google Pay" | Your personal Gmail account, and the made-up card "Success US: Mastercard", ending in 9504 |
| "Local methods", "Crypto" | An invented name. A pretend page asks if the payment works or fails |

All visitors share the test buyer, but nobody sees your orders in the demo.

## What is a payment gateway?

A **payment gateway** is a company between your shop and the bank of your customer. Your shop says "please take $12.50". The gateway asks the customer, moves the money, and tells your shop if it worked. For this, it keeps a small fee. PayPal is one of these companies.

## Where to start

| You are | Start with |
| --- | --- |
| Somebody who wants to sell online, and does not know how payments work | [The story of Maya and Noah](paypal/story/README.md), in 12 short chapters |
| A programmer who has to add payments to a website | [Sam pays for a mug](paypal/story/04-sam-pays.md), then the scenario that you need below |
| Somebody with a client who asks for payments | The list below. Find the sentence of your client |

## From a simple payment to a marketplace

Every business needs something else, so the demo has many scenarios. They start simple, and each step adds something. Each link opens a page with the use case, how I designed it, and how I built it, with every call to PayPal.

### Step 1: one simple payment

Maya sells coffee mugs, and wants to be paid online.

| What they need | PayPal feature | PayPal API |
| --- | --- | --- |
| "I want a pay button" | [PayPal button](paypal/02-scenarios/sc-001-online-store.md) | Orders v2 |
| "The mug is broken. Give the money back" | [Refunds and tracking](paypal/02-scenarios/sc-001-online-store.md) | Payments v2, Orders v2 |
| "What does the customer see when a payment fails?" | [Declines and errors](paypal/02-scenarios/sc-005-declines-and-errors.md) | Orders v2, with test errors |
| "I want my shop name in the PayPal window" | [Checkout branding](paypal/02-scenarios/sc-018-checkout-branding.md) | Orders v2, Payment Experience v1 |

### Step 2: more ways to pay

Some customers leave, because they have no PayPal account.

| What they need | PayPal feature | PayPal API |
| --- | --- | --- |
| "They want to pay with a card" | [Cards](paypal/02-scenarios/sc-004-cards.md) | Orders v2 |
| "They want to pay in parts" | [Pay Later](paypal/02-scenarios/sc-003-pay-later.md) | Orders v2 |
| "They do not want to type everything" | [Fastlane](paypal/02-scenarios/sc-014-fastlane.md) | Orders v2, JavaScript SDK |
| "They pay with their phone" | [Google Pay](paypal/02-scenarios/sc-015-google-pay.md) | Orders v2, JavaScript SDK |
| "My buyers in the United States ask for Venmo" | [Venmo](paypal/02-scenarios/sc-022-venmo.md) | Orders v2 |
| "I also sell to Belgium and Austria" | [Bancontact and eps](paypal/02-scenarios/sc-023-local-payment-methods.md) | Orders v2 |
| "Somebody wants to pay with Bitcoin" | [Crypto](paypal/02-scenarios/sc-027-crypto.md) | Orders v2 |

### Step 3: a shop that runs every day

Maya has many orders now, and a few helpers.

| What they need | PayPal feature | PayPal API |
| --- | --- | --- |
| "Take the money only when I ship" | [Charge later](paypal/02-scenarios/sc-002-charge-later.md) | Orders v2, Payments v2 |
| "The customer paid, and closed the browser" | [Webhooks](paypal/02-scenarios/sc-006-webhooks.md) | Webhooks v1 |
| "A customer says that the parcel never came" | [Disputes](paypal/02-scenarios/sc-007-disputes.md) | Disputes v1 |
| "My customers come back. Make it faster" | [Saved payment methods](paypal/02-scenarios/sc-009-saved-payment-methods.md) | Payment Method Tokens v3 |
| "Nobody wants a new password" | [Log in with PayPal](paypal/02-scenarios/sc-016-log-in-with-paypal.md) | Identity v1 |
| "Does my list match the money at PayPal?" | [Reports](paypal/02-scenarios/sc-012-reports.md) | Transaction Search v1 |

### Step 4: other kinds of business

Noah gets new clients, and none of them sells mugs.

| What they need | PayPal feature | PayPal API |
| --- | --- | --- |
| A coffee course: "Take the money every month" | [Subscriptions](paypal/02-scenarios/sc-008-subscriptions.md) | Subscriptions v1 |
| A freelancer: "I send bills" | [Invoices](paypal/02-scenarios/sc-010-invoices.md) | Invoicing v2 |
| The same freelancer: "Write the bill for me" | [AI agent](paypal/02-scenarios/sc-028-ai-agent.md) | PayPal agent server (MCP), Invoicing v2 |
| A seller on social media: "I have no website" | [Payment links](paypal/02-scenarios/sc-025-payment-links.md) | Payment Links and Buttons |
| A coffee bar: "My customers stand at the counter" | [In-store payment with a QR code](paypal/02-scenarios/sc-026-pay-in-the-store.md) | Orders v2 |
| An animal shelter: "People want to give any amount" | [Donations](paypal/02-scenarios/sc-024-donations.md) | Orders v2 |
| A company: "I must pay many helpers at once" | [Payouts](paypal/02-scenarios/sc-011-payouts.md) | Payouts v1 |

### Step 5: a marketplace

The biggest client lets other shops sell on its website.

| What they need | PayPal feature | PayPal API |
| --- | --- | --- |
| "One payment, several shops, and a fee for us" | [Marketplace](paypal/02-scenarios/sc-013-marketplace.md) | Partner Referrals v2, Orders v2 |
| "Pay each shop only after its parcel arrived" | [Referenced payouts](paypal/02-scenarios/sc-017-referenced-payouts.md) | Referenced Payouts v1 |

Apple Pay and real card readers are not in the demo. The [feature catalog](paypal/01-project/02-feature-catalog.md) says why, and lists the limits of each feature, such as the countries.

## See what PayPal gets and answers

A panel beside each feature shows every call to PayPal: the address, what we sent, and the full answer. Keys, access tokens and card numbers are never shown. Each visitor sees only their own calls.

The page [API calls and webhooks](paypal/03-reference/02-api-calls-and-webhooks.md) explains the calls, and [Payment states](paypal/03-reference/01-payment-states.md) explains the words in the answers.

## How it works with PayPal

![The browser opens the website, and the website sends every request to the API. The API calls the PayPal sandbox, and PayPal sends webhooks back. The API has its own database. It gives work to the message broker, which brings it to the worker, and the answer comes back the same way. The worker has its own database. It asks Clerk for the email address, and Brevo delivers the email.](paypal/story/images/parts.png)

- Only the API calls PayPal with the secret key. The browser never gets it.
- An order is paid only when PayPal says so, and not when the browser says so.
- When an answer of PayPal gets lost, the shop asks PayPal again. It does not charge twice.

The API is written in C# with .NET 10, and the website in React with TypeScript. The [architecture page](paypal/dotnet-react/architecture.md) has the details. The source code is in a separate private repository.

## Read more

| You want to | Read |
| --- | --- |
| Set up your own PayPal sandbox | [Sandbox setup](paypal/03-reference/03-sandbox-setup.md) |
| See what was tried, and if it worked | [Test results](paypal/04-delivery/02-test-results.md) |
| Know what was decided, and why | [Scope and decisions](paypal/01-project/01-scope-and-decisions.md) |
| Look up a word | [Glossary](paypal/01-project/03-glossary.md) |

**Next page:** [SC-001 Online store](paypal/02-scenarios/sc-001-online-store.md), the PayPal button from start to finish.
