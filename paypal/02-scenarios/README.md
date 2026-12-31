# Scenarios

Version 1.0 | January 2027 | Status: first version.

A scenario is one business situation that the demo shows from start to finish. All 28 are built and online. Each page starts with the use case, then says how I designed it and how I built it.

The numbers show when a scenario was planned. To go from a simple payment to a marketplace, follow the [five steps on the front page](../../README.md#from-a-simple-payment-to-a-marketplace).

| ID | Scenario | Example of a business | Phase |
| --- | --- | --- | --- |
| SC-001 | [Online store: pay now, refund and track](sc-001-online-store.md) | A shop with goods in stock | 1 |
| SC-002 | [Hold the money and charge later](sc-002-charge-later.md) | A hotel, or a shop that charges when it ships | 2 |
| SC-003 | [Pay Later](sc-003-pay-later.md) | A shop with expensive goods | 2 |
| SC-004 | [Pay with a card](sc-004-cards.md) | A buyer without a PayPal account | 2 |
| SC-005 | [Declines and errors](sc-005-declines-and-errors.md) | Every business, on a bad day | 2 |
| SC-006 | [Webhooks](sc-006-webhooks.md) | Every business that must not miss a payment | 3 |
| SC-007 | [Disputes](sc-007-disputes.md) | A buyer says that the parcel never came | 3 |
| SC-008 | [Subscriptions](sc-008-subscriptions.md) | An online coffee course | 4 |
| SC-009 | [Saved payment methods](sc-009-saved-payment-methods.md) | A shop with one-click orders | 4 |
| SC-010 | [Invoices](sc-010-invoices.md) | A freelancer who sends a bill | 5 |
| SC-011 | [Payouts](sc-011-payouts.md) | A company that pays its helpers | 5 |
| SC-012 | [Reports](sc-012-reports.md) | A bookkeeper who compares the records | 5 |
| SC-013 | [Marketplace](sc-013-marketplace.md) | A platform with many sellers | 6 |
| SC-014 | [Fastlane](sc-014-fastlane.md) | A guest who wants to pay quickly | 6 |
| SC-015 | [Google Pay](sc-015-google-pay.md) | A buyer on a phone | 6 |
| SC-016 | [Log in with PayPal](sc-016-log-in-with-paypal.md) | A website where nobody wants a new password | 4 |
| SC-017 | [Referenced payouts](sc-017-referenced-payouts.md) | A marketplace that pays a seller only after delivery | 6 |
| SC-018 | [Checkout branding](sc-018-checkout-branding.md) | A brand that wants its own name in the PayPal window | 2 |
| SC-019 | [Account and emails](sc-019-account-and-emails.md) | Every store that sends a receipt | 1 |
| SC-020 | [When a step fails](sc-020-when-a-step-fails.md) | Every store, when the email or the shipping is down | 1 |
| SC-021 | [Roles and order work](sc-021-roles-and-order-work.md) | Every store with staff who pack, ship and refund | 1 |
| SC-022 | [Venmo](sc-022-venmo.md) | A shop with buyers in the United States | 2 |
| SC-023 | [Local payment methods](sc-023-local-payment-methods.md) | A shop that sells to Belgium and Austria | 2 |
| SC-024 | [Donations](sc-024-donations.md) | An animal shelter | 5 |
| SC-025 | [Payment links and buttons](sc-025-payment-links.md) | A seller on social media, without a shop | 5 |
| SC-026 | [Pay in the store](sc-026-pay-in-the-store.md) | A coffee bar with a QR code on the counter | 5 |
| SC-027 | [Cryptocurrency](sc-027-crypto.md) | A shop whose buyers hold crypto | 6 |
| SC-028 | [AI agent](sc-028-ai-agent.md) | An assistant that prepares an invoice for approval | 6 |

The [feature catalog](../01-project/02-feature-catalog.md) says which PayPal API each scenario uses, and the [roadmap](../04-delivery/01-roadmap.md) says what each phase needs. SC-019 is different from the others: it has no own page in the demo, because every scenario uses its account and its emails.

**Next page:** [SC-001 Online store](sc-001-online-store.md).
