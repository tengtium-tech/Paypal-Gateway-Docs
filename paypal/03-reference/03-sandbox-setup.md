# Sandbox setup

Version 1.0 | January 2027 | Status: first version.

This page says what you need at PayPal before the demo can run. How to save the keys depends on the variant, and is described in its [architecture page](../dotnet-react/architecture.md#keys).

## What you need

| What | Where in the [developer dashboard](https://developer.paypal.com/dashboard/) | Used for |
| --- | --- | --- |
| An app of the type **Merchant** | Apps & Credentials, in **Sandbox** mode | Its client ID and secret let the backend talk to PayPal |
| A **Business** test account | Testing Tools, Sandbox Accounts | The seller. The app is linked to it |
| A **Personal** test account | Testing Tools, Sandbox Accounts | The buyer. You sign in with it in the PayPal window |

The demo also needs an application at [Clerk](https://clerk.com/docs) for the sign-in, and an account at [Brevo](https://developers.brevo.com/docs/send-a-transactional-email) for the payment emails. Both have a secret key, which is kept like the secret of PayPal.

## Steps

1. Open Apps & Credentials, and check that the switch at the top says **Sandbox**.
2. Click **Create App**. Choose a name, the type Merchant and a Business test account.
3. Open Sandbox Accounts and choose a Personal account. Its details show the email address and the password for the PayPal window. Choose one from the United States, because Pay Later and Venmo need it.
4. Save the client ID and the secret as the variant describes. Never put them in a file of the project, a chat or a screenshot.

Use one app for each project. If a secret leaks, it can then be replaced without breaking another project.

## The country of the test accounts

The country decides which features work.

| Country of the seller | What works |
| --- | --- |
| Any country where PayPal can receive money | The normal PayPal button, refunds and tracking |
| One of the eight [Pay Later countries](../01-project/02-feature-catalog.md#limits-to-know) | Also Pay Later. In the sandbox, a seller in the Philippines was enough |
| United States | Also the card fields and Fastlane, and the widest choice for this demo |

The first seller account of this project is in the **Philippines**. For [Pay Later](../02-scenarios/sc-003-pay-later.md), the buyer must be a **Personal** test account in the **United States**. Fastlane needs a Business test account in the United States, with its own app.

### The second seller, for card fields

[Card fields](../02-scenarios/sc-004-cards.md) need a seller in the United States.

1. In Sandbox Accounts, create an account of the type **Business** with the country **United States**. A Personal account cannot sell.
2. In Apps & Credentials, create a second app and choose this account as its seller.
3. Save its client ID and its secret as the [variant describes](../dotnet-react/architecture.md#keys), next to the keys of the first seller.

The form speaks of the country "for live payments". This is only a text of PayPal. The account exists only in the sandbox and has only pretend money.

### The marketplace

[Marketplace](../02-scenarios/sc-013-marketplace.md) and [Referenced payouts](../02-scenarios/sc-017-referenced-payouts.md) need a third app, of the type **Platform**. PayPal makes a test account for it. Each shop of the marketplace is one more Business test account in the United States, and its owner must allow the connection on a page of PayPal.

## What a visitor needs to pay

The demo shows these on the page where they are needed.

| Page | What to use |
| --- | --- |
| Pages with a sign-in at PayPal | The [test buyer](../02-scenarios/sc-019-account-and-emails.md#the-test-buyer), who lives in the United States |
| Cards, Fastlane | A [test card](../02-scenarios/sc-004-cards.md#7-test-cards) |
| Google Pay | A personal Gmail account of the visitor, and the made-up card "Success US: Mastercard", ending in 9504 |
| Local methods | An invented name. No bank account number: the sandbox opens a pretend bank |
| Crypto | An invented name. No wallet |
| Staff | The sample accounts, which are already filled in |

## Features of the app

The page of the app in the dashboard has a switch for each feature. The phases are those of the [roadmap](../04-delivery/01-roadmap.md).

| Phase | Feature in the dashboard |
| --- | --- |
| 1 and 2 | JavaScript SDK v6 |
| 3 | Customer disputes |
| 4 | Subscriptions, Save payment methods, Log in with PayPal |
| 5 | Invoicing, Payouts, Transaction search |
| 6 | Fastlane, Google Pay and crypto, in the app of the seller in the United States |

PayPal may need some time before a change works. An access token that was made before the change may not have the new right, so restart the backend.

In the app of the seller in the Philippines, all features are switched on since December 31, 2026. The app of the seller in the United States has the same ones since that day, except "IC++ with Gross Settlement", which only changes how PayPal takes its fees.

After a new feature is switched on, PayPal can give out the old access token for up to nine hours, without the new right. A request to `/v1/oauth2/token` with `ignoreCache=true` gives a new one at once. After that, start the API again.

## Log in with PayPal

Open the app in the dashboard, tick "Log in with PayPal", and click "Manage".

| Field | Value |
| --- | --- |
| Return URL | `http://127.0.0.1:5173/` and the address of the online shop, both with the last `/` |
| Information | All boxes. The shop asks only for the name, the email address and the state of the account |
| Privacy policy and user agreement | `https://example.com`, for tests only |

- Delete `nativexo://paypalpay` from the return addresses. Otherwise, PayPal does not save the page, and only says that something went wrong.
- `localhost` is refused too. The website on this computer sends the visitor from `127.0.0.1` back to `localhost`.
- Click "Save", and then "Save Changes" on the page behind it. "Cancel" empties the form.
- PayPal says that a change can need three hours. In our test, it worked after a few minutes.
- A live app needs a review by PayPal first.

## Make a payment wait

In the PayPal developer dashboard, open "Testing Tools", "Sandbox Accounts", and then the business account that is the seller. Turn on "Payment Review" under "Settings". PayPal then answers `PENDING` with the reason `PENDING_REVIEW` when the shop takes the money. This was tried with an order that is charged later.

Turn it off after the test. As long as it is on, other payments to this seller can wait too.

## Sign-in with Clerk

The demo has its own application in the [Clerk dashboard](https://dashboard.clerk.com/), in the **Development** environment.

| Setting | Value |
| --- | --- |
| Sign-up and sign-in with email | On, with a code |
| Sign-up with password | Off |
| Add password to account | On. Switching it off also switches off Device Trust, the extra check of a new device |
| SSO connections | Google, Apple and Microsoft, each used for sign-in |

The website needs the **publishable key** of this application. Copy `.env.example` to `.env.local` in the folder `paypal-demo-web`, and put the key there. This key may be seen in the browser. The secret key must never be in this file.

In development, Clerk lends its own shared credentials for Google, Apple and Microsoft. A production environment needs your own credentials at each of the three.

### The name of the buyer

This step is optional. In the Clerk dashboard, open **Sessions**, and add the claim `"name": "{{user.full_name}}"` to the session token. Staff then see the name of the buyer. Without it, they see the end of the user number.

## Accounts for staff

The cashier, operations, shipping and the two administrators have fixed accounts, and need no setup on a developer computer. The page `/staff` fills them in. The [architecture page](../dotnet-react/architecture.md#staff-accounts) says where they are.

## Emails with Brevo

1. In Brevo, open **Senders, Domains & Dedicated IPs** and check that the sender says **Verified**.
2. Create an API key that only this demo uses. Save it like the secret of PayPal.

A sender with a Gmail address can be verified, but Brevo warns that a free email address does not meet the newer rules of Google, Yahoo and Microsoft. Brevo then sends from an address of its own at `brevosend.com`, and the first email landed in the spam folder of Gmail (VERIFY-013). An own domain, set up in Brevo, solves this.

The automatic tests use a pretended Brevo and send nothing. To try the real one without an email, add the header [`X-Sib-Sandbox: drop`](https://developers.brevo.com/docs/using-sandbox-mode). Brevo then checks the request but sends nothing.

## RabbitMQ at CloudAMQP

1. In [CloudAMQP](https://www.cloudamqp.com/docs/index.html), create an instance that only this demo uses. Choose the plan **Little Lemur**, which is free and is RabbitMQ. The form may suggest another free plan with a different broker.
2. Copy its address, which starts with `amqps://`. It contains the password, so save it like the secret of PayPal.

The free plan has [limits](https://www.cloudamqp.com/plans.html):

| Limit | Value |
| --- | --- |
| Messages in a month | 1 million |
| Connections at the same time | 20 |
| Messages that wait | 10,000 |
| A queue that nobody uses | Removed after 28 days |
| An instance that nobody uses | [Deleted after two months](https://www.cloudamqp.com/docs/faq.html), with an email before |

The automatic tests start their own RabbitMQ in Docker, because one of them must stop it.

## The other message brokers

They are optional. The demo makes the queues by itself when a broker is used for the first time. Both programs need the settings, and must be started again after a change.

| Broker | What to create | Settings |
| --- | --- | --- |
| Azure Service Bus | A namespace. The plan Basic is enough, because the demo uses only queues | `ServiceBus:ConnectionString`, with a key that has the right "Manage" |
| Amazon SNS | A user or a role that may use SNS and SQS. SNS keeps no messages, so each topic has an SQS queue where they wait | `Sns:Region`, `Sns:AccessKey` and `Sns:SecretKey`. On AWS, the identity of the program is enough, without the two keys |
| Google Pub/Sub | A project with the Pub/Sub API, and a service account with the role Pub/Sub Editor | `PubSub:ProjectId` and `PubSub:Credentials`, which is the JSON of the service account. On Google Cloud, the identity of the program is enough |

To try them without an account, the automatic tests use versions that run in Docker: the emulators of Microsoft and Google, and LocalStack for AWS.

**Next page:** [Rules](04-rules.md).
