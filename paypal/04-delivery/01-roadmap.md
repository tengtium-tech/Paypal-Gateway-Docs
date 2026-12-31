# Roadmap

Version 1.0 | January 2027 | Status: first version.

The demo was built in six phases. Each phase ended with something that can be clicked through and tested. All six are finished. The [test results](02-test-results.md) say what was tried, and what was not.

| Phase | Scenarios | What it needs first | Status |
| --- | --- | --- | --- |
| 1. Online store | SC-001, SC-019, SC-020, SC-021 | The app, a seller and a buyer in the sandbox, a Clerk application, a Brevo account, a RabbitMQ instance at CloudAMQP, and Docker for the database and the tests | Done, and online since December 2026 |
| 2. Other ways to pay | SC-002 to SC-005, SC-018, SC-022, SC-023, and the extra shipping options of SC-001 | Test accounts in the United States and in a country with local payment methods. | Done, and online since December 2026 |
| 3. Webhooks and disputes | SC-006, SC-007 | The demo online, because PayPal calls only a public address | Done, and online since December 2026 |
| 4. Recurring payments | SC-008, SC-009, SC-016 | Subscriptions, saved payment methods and Log in with PayPal switched on | Done, and online since December 2026 |
| 5. Business tools | SC-010 to SC-012, SC-024 to SC-026 | Payouts and transaction search switched on, and a seller account that no other project uses. A website that a phone can open, for the QR code | Done, and online since December 2026 |
| 6. Advanced | SC-013 to SC-015, SC-017, SC-027, SC-028 | A check of what is possible in the sandbox | Done, and online since January 1, 2027. Apple Pay is left out |

## What the sandbox allows in phase 6

Checked on December 31, 2026, with both sellers. Except for SC-014, Google Pay and SC-028, only the first call was tried, so "open" means that PayPal did not refuse the start.

| Scenario | Seller in the United States | Seller in the Philippines | What is still needed |
| --- | --- | --- | --- |
| [SC-014 Fastlane](../02-scenarios/sc-014-fastlane.md) | Built, and paid in the sandbox | The script starts, but did not find the buyer | Nothing |
| [SC-015 Google Pay](../02-scenarios/sc-015-google-pay.md) | Built, and paid in the sandbox | Refused | Nothing |
| SC-015 Apple Pay | Switched on in the app, but not offered in our browser | Refused (`NOT_ENABLED_FOR_APPLE_PAY`) | Left out, see [DEC-041](../01-project/01-scope-and-decisions.md) |
| [SC-028 AI agent](../02-scenarios/sc-028-ai-agent.md) | Not tried. The agent server takes its keys | Built, and invoices were prepared in the sandbox | Nothing |
| [SC-013 Marketplace](../02-scenarios/sc-013-marketplace.md) | Built with the new app "Platform" and two connected sellers, and paid in the sandbox | Not tried as a seller of the marketplace | Nothing |
| [SC-017 Referenced payouts](../02-scenarios/sc-017-referenced-payouts.md) | Built with the same app, and tried in the sandbox | Not tried | Nothing |
| [SC-027 Crypto](../02-scenarios/sc-027-crypto.md) | Built, and tried in the sandbox on January 1, 2027 | Not possible | Nothing |

**The Platform app**, tried on December 31, 2026: PayPal made it with its own test account, "Test Store". Without a connection, a payment for the seller was refused with `PAYEE_NOT_CONSENTED`. After the seller clicked "Allow" on the page of PayPal, two card payments of $20.00 worked. Of each, the marketplace got $2.00, PayPal $1.01, and the seller $16.99. One was held and then released. Asking a second time with the same key did not pay twice.

SC-013, SC-014, SC-017, Google Pay, SC-027 and SC-028 are built. Apple Pay is left out.

## The prototype

Before the backend, a prototype showed the screens with pretended answers. It is still there for the work on the website.

## Why this order

- **The online store is first.** Refunds, tracking and disputes all need a finished payment.
- **Sign-in comes with the first phase.** Orders and emails belong to a person from the start, so it does not have to be added to every scenario later.
- **The message broker comes with the first phase.** The emails need it already, and later scenarios use the same way.
- **Webhooks come before subscriptions.** A subscription is paid again when no buyer is on the website, so PayPal must tell the backend.
- **The advanced phase is last.** Its features depend most on the country, the device or an approval by PayPal.

## The order inside phase 1

1. The API with its database: sign-in with the roles, pay, refund with approval, and track by hand (SC-001, and the refunds of SC-021).
2. RabbitMQ and the worker, with the email step (SC-019).
3. Packing and shipping by staff (SC-021), and the page that breaks a step (SC-020). The other three message brokers, and the choice between them, came right after it.
4. The first cloud, with its secret store. This is Railway, with the website at Cloudflare. It is online. Signing in and paying by card work there, the worker prepares the order, the email arrives in the inbox, and staff can pack, ship and refund it, tested in December 2026. The files for Azure are ready, and not used now. The other clouds follow one by one.

## After PayPal

Stripe is the next demo, and Braintree follows. Each one is its own gateway, with its own folder (`stripe/` and `braintree/`), scenarios and documents. The shop behind them is the same, because it knows only `IPaymentGateway`.

## How a phase is done

1. Check its open points in [what must be checked](../01-project/01-scope-and-decisions.md#what-must-be-checked).
2. Write the pages of its scenarios.
3. Build the backend with its tests, then the pages of the website.
4. Go through the test cases in the sandbox, and write down the [results](02-test-results.md).
5. Correct the documents where PayPal behaved differently.

**Next page:** [Test results](02-test-results.md).
