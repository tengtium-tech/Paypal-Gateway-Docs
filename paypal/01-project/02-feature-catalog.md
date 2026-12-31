# Feature catalog

Version 1.0 | January 2027 | Status: first version.

This page lists the PayPal features in the demo, and the scenario that shows each one. It is based on PayPal's list of [current APIs](https://developer.paypal.com/api/rest/current-resources/) and on the features of an app in the developer dashboard, read in December 2026. PayPal changes its products, so the list can get old.

## Shown in the demo

| Feature | What it does | PayPal API | Scenario | Phase |
| --- | --- | --- | --- | --- |
| PayPal button | The buyer pays with a PayPal account | Orders v2, JavaScript SDK v6 | [SC-001](../02-scenarios/sc-001-online-store.md) | 1 |
| Refund | Gives all or part of a payment back | Payments v2 | [SC-001](../02-scenarios/sc-001-online-store.md) | 1 |
| Shipment tracking | Adds a tracking number to a paid order | Orders v2 | [SC-001](../02-scenarios/sc-001-online-store.md) | 1 |
| Authorize and capture | Holds the money first and takes it later, or releases it | Orders v2, Payments v2 | [SC-002](../02-scenarios/sc-002-charge-later.md) | 2 |
| Pay Later | The buyer pays in parts, and the seller is paid at once | Orders v2, JavaScript SDK v6 | [SC-003](../02-scenarios/sc-003-pay-later.md) | 2 |
| Cards | The buyer pays with a card, without a PayPal account | Orders v2, JavaScript SDK v6 | [SC-004](../02-scenarios/sc-004-cards.md) | 2 |
| Simulated errors | Makes PayPal answer with a chosen error | `PayPal-Mock-Response` header, card test names | [SC-005](../02-scenarios/sc-005-declines-and-errors.md) | 2 |
| Webhooks | PayPal tells the backend that something changed | Webhooks v1 | [SC-006](../02-scenarios/sc-006-webhooks.md) | 3 |
| Disputes | Answers a complaint: evidence, message, offer, accept | Disputes v1 | [SC-007](../02-scenarios/sc-007-disputes.md) | 3 |
| Subscriptions | Takes a payment again every month, with trials | Catalog Products v1, Subscriptions v1 | [SC-008](../02-scenarios/sc-008-subscriptions.md) | 4 |
| Saved payment methods | The buyer pays again without typing details | Payment Method Tokens v3 | [SC-009](../02-scenarios/sc-009-saved-payment-methods.md) | 4 |
| Invoices | Sends a bill that can be paid online | Invoicing v2 | [SC-010](../02-scenarios/sc-010-invoices.md) | 5 |
| Payouts | Sends money to many people at once | Payouts v1 | [SC-011](../02-scenarios/sc-011-payouts.md) | 5 |
| Reports | Lists payments, refunds and fees, to compare with our own records | Transaction Search v1 | [SC-012](../02-scenarios/sc-012-reports.md) | 5 |
| Marketplace | Takes payments for other sellers and keeps a fee | Partner Referrals v2, Orders v2 | [SC-013](../02-scenarios/sc-013-marketplace.md) | 6 |
| Fastlane | A guest pays quickly with details saved under an email address | JavaScript SDK, Orders v2 | [SC-014](../02-scenarios/sc-014-fastlane.md) | 6 |
| Google Pay | The buyer pays with the wallet of the phone or browser. Apple Pay is left out, see DEC-041 | JavaScript SDK, Orders v2 | [SC-015](../02-scenarios/sc-015-google-pay.md) | 6 |
| Log in with PayPal | The visitor signs in with a PayPal account and shares name and email | Identity v1 | [SC-016](../02-scenarios/sc-016-log-in-with-paypal.md) | 4 |
| Referenced payouts | Holds the money of a marketplace seller, and pays it out later. PayPal also calls this delayed disbursement | Orders v2, Referenced Payouts v1 | [SC-017](../02-scenarios/sc-017-referenced-payouts.md) | 6 |
| Checkout branding | Changes the name, the address question and the button in the PayPal window. Shows web experience profiles beside the newer way | Payment Experience v1, Orders v2 | [SC-018](../02-scenarios/sc-018-checkout-branding.md) | 2 |
| Cancel or extend a hold | Gives the held money free, or makes it sure for three more days | Payments v2 | [SC-002](../02-scenarios/sc-002-charge-later.md) | 2 |
| Extra card check (3D Secure) | The bank asks the buyer to confirm the card payment | Orders v2, JavaScript SDK v6 | [SC-004](../02-scenarios/sc-004-cards.md) | 2 |
| Shipping cost in the PayPal window | The backend changes the total when the buyer chooses another address | Orders v2, JavaScript SDK v6 | [SC-001](../02-scenarios/sc-001-online-store.md) | 2 |
| Split shipments | One order is sent in several parcels, each with its own tracking number. Built for orders that are charged later | Orders v2, Add Tracking v1 | [SC-001](../02-scenarios/sc-001-online-store.md), [SC-002](../02-scenarios/sc-002-charge-later.md) | 2 |
| Venmo | The buyer pays with the Venmo app | Orders v2, JavaScript SDK v6 | [SC-022](../02-scenarios/sc-022-venmo.md) | 2 |
| Local payment methods | The buyer pays the way that is usual in their country, such as Bancontact in Belgium or eps in Austria | Orders v2, JavaScript SDK | [SC-023](../02-scenarios/sc-023-local-payment-methods.md) | 2 |
| Donations | A visitor gives an amount of their choice | Orders v2, with the category `DONATION` | [SC-024](../02-scenarios/sc-024-donations.md) | 5 |
| Payment links and buttons | A link or a button that sells without a shop. The API makes no QR code | Payment Links and Buttons API | [SC-025](../02-scenarios/sc-025-payment-links.md) | 5 |
| In-store payment | A buyer pays at the counter with a QR code. The card reader is only pretended | Orders v2 | [SC-026](../02-scenarios/sc-026-pay-in-the-store.md) | 5 |
| Cryptocurrency | The buyer pays with crypto, and the shop gets dollars | Orders v2, only for sellers in the United States (VERIFY-019) | [SC-027](../02-scenarios/sc-027-crypto.md) | 6 |
| Tools for AI agents | An assistant prepares an invoice, and a person approves it | PayPal agent server (MCP), Invoicing v2 | [SC-028](../02-scenarios/sc-028-ai-agent.md) | 6 |

## "Fast pay"

Two PayPal products fit this name, so the demo shows both:

- **The PayPal button.** A buyer with a PayPal account pays without typing a card or an address. This is SC-001.
- **[Fastlane](https://developer.paypal.com/studio/checkout/fastlane).** A guest without a PayPal login types an email address and uses saved details. PayPal offers it only in the United States for now. This is [SC-014](../02-scenarios/sc-014-fastlane.md).

## Limits to know

| Feature | Limit | Source |
| --- | --- | --- |
| Pay Later | The seller must be in Australia, Canada, France, Germany, Italy, Spain, the United Kingdom or the United States. A real shop in the Philippines cannot offer it. Our Philippine seller can show it only in the sandbox, see [SC-003](../02-scenarios/sc-003-pay-later.md) | [Pay Later](https://developer.paypal.com/docs/checkout/pay-later/) |
| Card fields | The seller must be in one of 37 countries. The Philippines is not one of them, also in the sandbox. PayPal's own card form works there, see [SC-004](../02-scenarios/sc-004-cards.md) | [Advanced checkout](https://developer.paypal.com/platforms/checkout/advanced) |
| Simulated errors | The header works for Orders v2 and Payments, and not for the other APIs in this catalog | [Request headers](https://developer.paypal.com/tools/sandbox/negative-testing/request-headers/) |
| Simulated card declines | A test name such as `CCREJECT-REFUSED` is typed as the name on the card | [Card testing](https://developer.paypal.com/tools/sandbox/card-testing/) |
| Webhook simulator | PayPal's own check of the signature does not work for simulated events. Real sandbox events are needed to show it | [Webhook simulator](https://developer.paypal.com/api/rest/webhooks/simulator/) |
| Disputes | Two calls exist only in the sandbox: one decides a dispute, the other asks for evidence. They let the demo play the part of PayPal | [Disputes v1](https://developer.paypal.com/api/customer-disputes/v1/) |
| Payouts | For real money, a seller must ask PayPal for access. In the sandbox, it worked without asking (VERIFY-006) | [Payouts](https://developer.paypal.com/docs/payouts/standard/) |
| Log in with PayPal | In the sandbox it works without a review. A live app must be approved by PayPal | [Integrate Log in with PayPal](https://developer.paypal.com/docs/log-in-with-paypal/integrate/) |
| Referenced payouts | Holding the money (`disbursement_mode`) needs an app of the type "Platform". In the sandbox, it worked without an approval (VERIFY-011). For real money, PayPal must approve it | [Migration guide](https://developer.paypal.com/api/rest/integration/orders-api/v1-v2-migration) |
| Web experience profiles | In Orders v2 the same settings are sent with each order, in `experience_context`. A profile has no effect there | [Migration guide](https://developer.paypal.com/api/rest/integration/payments-api/v1-v2-migration) |
| Venmo | Only for sellers and buyers in the United States | [Payments](https://developer.paypal.com/payments) |
| Local payment methods | Each method has its own countries and currencies. The Philippines is not in the list | [Payment methods](https://developer.paypal.com/payment-methods) |
| Shipping cost in the PayPal window | The page of the shop hears about the address and asks the backend. PayPal can also call the backend itself, but then it must be online. It does not work with card fields | [Shipping module](https://developer.paypal.com/docs/checkout/standard/customize/shipping-module/) |
| In-store payment | No test reader was found on the pages that could be read (VERIFY-020). The older documentation of Zettle, PayPal's card reader, does not list the Philippines | [Zettle, older page](https://github.com/iZettle/api-documentation) |

## Not planned

| Feature | Why |
| --- | --- |
| Real card readers | They need a device and a seller in a supported country. [SC-026](../02-scenarios/sc-026-pay-in-the-store.md) shows the same steps with a pretended reader |
| Braintree | It has its own sandbox and its own SDKs, so it becomes its own gateway in the folder `braintree/` |
| Deprecated APIs, such as Payments v1 and Billing Agreements | PayPal keeps them only for existing integrations |
| Mobile SDKs | This is a website demo. A mobile variant could use them later |

**Next page:** [Glossary](03-glossary.md).
