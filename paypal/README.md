# PayPal documentation

Version 1.0 | January 2027 | Status: first version.

These pages describe the PayPal demo: what it shows, how PayPal behaves and which rules the demo follows. They are true for every variant. How one variant is built is described in its own folder.

## Start here

If you have only a few minutes, read these in order:

1. [The story of Maya and Noah](story/README.md): a shop owner and a programmer who are new to payments.
2. [Online store](02-scenarios/sc-001-online-store.md): one purchase from the button to the refund.
3. [Marketplace](02-scenarios/sc-013-marketplace.md): one payment for several shops.

## All pages

| Section | Page | The question it answers |
| --- | --- | --- |
| Story | [Maya wants to sell online](story/README.md) | How does it all work, told in 12 short chapters? |
| | [Demo script](story/demo-script.md) | What can I click in 15 minutes? |
| 01 Project | [Scope and decisions](01-project/01-scope-and-decisions.md) | What is the demo, and what was decided? |
| | [Feature catalog](01-project/02-feature-catalog.md) | What can PayPal do, and which parts are shown? |
| | [Glossary](01-project/03-glossary.md) | What do the words mean? |
| 02 Scenarios | [Scenario list](02-scenarios/README.md) | Which business situations are shown? |
| | [SC-001 Online store](02-scenarios/sc-001-online-store.md) | How does a buyer pay and get money back? |
| | [SC-002 Hold the money and charge later](02-scenarios/sc-002-charge-later.md) | How does a shop charge only when the parcel leaves? |
| | [SC-003 Pay Later](02-scenarios/sc-003-pay-later.md) | How does a buyer pay in parts, while the shop is paid at once? |
| | [SC-004 Pay with a card](02-scenarios/sc-004-cards.md) | How does a buyer pay without a PayPal account, and who checks the card? |
| | [SC-005 Declines and errors](02-scenarios/sc-005-declines-and-errors.md) | What does the buyer read when a payment fails, and what does the shop do? |
| | [SC-022 Venmo](02-scenarios/sc-022-venmo.md) | How does a buyer in the United States pay with Venmo, and what can we test? |
| | [SC-023 Local payment methods](02-scenarios/sc-023-local-payment-methods.md) | How does a buyer pay at their own bank, and how does the shop learn about it? |
| | [SC-006 Webhooks](02-scenarios/sc-006-webhooks.md) | How does the shop hear what happens at PayPal? |
| | [SC-007 Disputes](02-scenarios/sc-007-disputes.md) | What happens when a buyer asks PayPal for the money back? |
| | [SC-008 Subscriptions](02-scenarios/sc-008-subscriptions.md) | How does a buyer pay again and again without a click? |
| | [SC-009 Saved payment methods](02-scenarios/sc-009-saved-payment-methods.md) | How does a buyer pay with one click? |
| | [SC-010 Invoices](02-scenarios/sc-010-invoices.md) | How does a freelancer send a bill and get paid? |
| | [SC-011 Payouts](02-scenarios/sc-011-payouts.md) | How does a company pay several people at once? |
| | [SC-012 Reports](02-scenarios/sc-012-reports.md) | Do the shop and PayPal agree about the money, and what are the fees? |
| | [SC-013 Marketplace](02-scenarios/sc-013-marketplace.md) | How does one payment go to several sellers, and who pays which fee? |
| | [SC-024 Donations](02-scenarios/sc-024-donations.md) | How does a visitor give an amount of their choice? |
| | [SC-025 Payment links and buttons](02-scenarios/sc-025-payment-links.md) | How does a seller without a shop sell with a link, and how do they learn about a sale? |
| | [SC-026 Pay in the store](02-scenarios/sc-026-pay-in-the-store.md) | How does a customer pay at the counter with their phone, and how does the counter know? |
| | [SC-014 Fastlane](02-scenarios/sc-014-fastlane.md) | How does a guest pay with only an email address and a code? |
| | [SC-015 Google Pay](02-scenarios/sc-015-google-pay.md) | How does a buyer pay with a card from their Google account? |
| | [SC-027 Crypto](02-scenarios/sc-027-crypto.md) | How does a buyer pay with digital money, and what does the shop get? |
| | [SC-028 AI agent](02-scenarios/sc-028-ai-agent.md) | How does an assistant prepare an invoice, and why can it not send one? |
| | [SC-016 Log in with PayPal](02-scenarios/sc-016-log-in-with-paypal.md) | How does a shopper sign in without a new password? |
| | [SC-017 Referenced payouts](02-scenarios/sc-017-referenced-payouts.md) | How does a marketplace pay a seller only after delivery? |
| | [SC-018 Checkout branding](02-scenarios/sc-018-checkout-branding.md) | What can a shop change in the PayPal window? |
| | [SC-019 Account and emails](02-scenarios/sc-019-account-and-emails.md) | Who is using the demo, and which emails do they get? |
| | [SC-020 When a step fails](02-scenarios/sc-020-when-a-step-fails.md) | What happens when the email or the shipping is down? |
| | [SC-021 Roles and order work](02-scenarios/sc-021-roles-and-order-work.md) | Who packs, ships and refunds? |
| 03 Reference | [Payment states](03-reference/01-payment-states.md) | Which states can an order, a payment and a refund have? |
| | [API calls and webhooks](03-reference/02-api-calls-and-webhooks.md) | What do we ask PayPal, and what does PayPal tell us? |
| | [Sandbox setup](03-reference/03-sandbox-setup.md) | What do I need before I can run the demo? |
| | [Rules](03-reference/04-rules.md) | What does the demo always do, to stay correct and safe? |
| 04 Delivery | [Roadmap](04-delivery/01-roadmap.md) | What comes when? |
| | [Test results](04-delivery/02-test-results.md) | What has been tried, and did it work? |

## Variants

| Variant | Architecture |
| --- | --- |
| dotnet-react | [ASP.NET Core and React](dotnet-react/architecture.md) |

**Next page:** [Scope and decisions](01-project/01-scope-and-decisions.md).
