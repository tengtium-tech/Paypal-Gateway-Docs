# Scope and decisions

Version 1.0 | January 2027 | Status: first version.

This page says what the PayPal demo is for, what was decided, and what was checked.

## Purpose

The demo shows how a business uses PayPal, from a simple purchase to disputes and subscriptions. Each scenario can be clicked through in a browser. Beside it, the demo shows the real requests that went to PayPal and the answers that came back.

It is for three kinds of people: somebody who wants to sell online and does not know how payments work, a programmer who has to add payments to a website, and somebody with a client who asks for them.

The demo is not a complete store. It goes deep into PayPal itself.

## What is not part of it

- Real money. The demo cannot reach the live system of PayPal.
- A complete store with a basket, stock or tax. Staff pack an order with one click, and the shipper is only pretended.
- A mobile app, or a real card reader.
- PayPal features that are listed as "not planned" in the [feature catalog](02-feature-catalog.md).

## Decisions

| ID | Decision | Why |
| --- | --- | --- |
| DEC-001 | The demo uses only the PayPal sandbox | Nobody can lose money by mistake |
| DEC-002 | The demo is organized by business scenario, not by API | A scenario shows how the calls belong together |
| DEC-003 | The first variant uses ASP.NET Core on .NET 10 and React with TypeScript | A known backend, and PayPal has an official React library |
| DEC-004 | Folders are named by gateway, then by technology | Other gateways and technologies can be added later |
| DEC-005 | The PayPal documents are shared by all variants | PayPal behaves the same for every programming language |
| DEC-006 | Prices are in US dollars. Only the local payment methods use euros | US dollars work for buyers in different countries, but not for Bancontact and eps. The currency is saved with each order |
| DEC-007 | The demo has its own PayPal app, separate from other projects | Its keys can be replaced without breaking another project |
| DEC-008 | The PayPal JavaScript SDK is version 6 | It is the current version, so the demo does not start on the older one |
| DEC-009 | The demo saves its orders in PostgreSQL from phase 1. On a developer computer, it runs in Docker | A payment must not be forgotten when a program stops. The first plan was SQLite, but the disk of a container is temporary on some clouds, and a file would be lost |
| DEC-010 | The documents of a phase are written before its code | The page says what must be built and tested |
| DEC-011 | The website uses shadcn/ui components | Their code is copied into the project, so it can be changed freely |
| DEC-012 | The screens of phase 1 are first shown as a prototype, inside the real React project | The screens can be judged early, and are kept when the backend comes |
| DEC-013 | Demo users sign in with Clerk | A real email address is checked, and nobody sees the orders of another person |
| DEC-014 | The backend sends the payment emails through Brevo | Clerk sends only sign-in emails, and the PayPal sandbox uses made-up addresses |
| DEC-015 | The number of the Clerk user is saved on the PayPal order, and in the database | The owner is still known when an order must be read again from PayPal |
| DEC-016 | Sign-in works with Google, Apple, Microsoft or a code by email. Creating an account asks for no password | It is quick, and every way gives an email address for the payment emails |
| DEC-017 | The work after a payment goes through a message broker, and the capture does not | Email or shipping can fail without touching the payment. The buyer waits for the capture, so that one is asked directly |
| DEC-018 | The demo has four message brokers: RabbitMQ, Azure Service Bus, Amazon SNS and Google Pub/Sub. An administrator chooses which one is used. RabbitMQ at CloudAMQP is the first | The same shop can then run on every cloud with the broker of that cloud. A broker without its keys is shown, and cannot be chosen |
| DEC-019 | The backend has two programs: an API and a worker | The worker can be stopped to show what happens. One program for each step would add work, but nothing new to see |
| DEC-020 | A small part of our own, `IBroker`, talks to the four brokers. Behind it, the worker uses the library Wolverine to save and repeat its work | Wolverine has a free license (MIT), but starts a program only when its broker answers. The shop must take payments without it, and one broker must not stop the work of another |
| DEC-021 | Replaced by DEC-030. There were three roles, saved at Clerk | The same order is seen from several sides, as in a real store |
| DEC-022 | When staff send money back, it needs two people: one prepares it, and another administrator approves it. This is true for a refund, for accepting a dispute in phase 3, and for a payout in phase 5 | No staff member can send money back alone, by mistake or on purpose. A buyer who cancels before the parcel leaves needs no approval |
| DEC-023 | The demo can run on Azure, Google Cloud, AWS, Cloudflare and Railway, and with its parts on different clouds. The API and the worker are container images | The same image runs on every cloud |
| DEC-024 | Every key is in the secret store of its cloud, and reaches the program as an environment variable. On a developer computer, .NET user secrets are used | The code knows no cloud, so a new cloud changes no code |
| DEC-025 | The shop knows only the interface `IPaymentGateway`. PayPal is the first gateway behind it, and Stripe is the next demo | Orders, roles, refunds with approval and messages are written once |
| DEC-026 | What only PayPal has stays outside the interface | An interface with every feature of every gateway would fit none of them |
| DEC-027 | The demo shows every current PayPal feature that a website can show. If the sandbox refuses one, its screen says clearly that the answers are pretended | The demo should be complete, and also honest |
| DEC-028 | In the store, the buyer scans a QR code and pays on the phone. A card reader is only pretended | The QR code uses the same order as the website. A real reader needs a device and a supported country |
| DEC-029 | Braintree is its own gateway, beside PayPal and Stripe | It has its own sandbox and its own SDKs |
| DEC-030 | There are five roles: buyer, cashier, operations, shipping and administrator. Only a visitor has a Clerk account. Staff have fixed accounts in the settings of the backend, and their own sign-in page | A buyer needs a real email address for the emails. Staff do not, and in a real store they are not customers |
| DEC-031 | Replaced by DEC-034 and DEC-040. The staff page filled in the sample accounts only on a developer computer | Online, everybody could have seen the orders of the others. This ended with the private shops |
| DEC-032 | New messages go to the chosen broker, and both programs listen to every broker that is set up | After a change, the messages at the old broker are still finished. Messages that wait in the database take the new way |
| DEC-033 | The first online version uses only free plans: the website at Cloudflare, and the API, the worker and the database at Railway. The API and the worker share one container there. The files for Azure stay, and are not used now | The demo must cost nothing. One container needs less memory, and memory is most of the cost at Railway. It also shows the demo with its parts on different clouds |
| DEC-034 | A cashier prepares refunds, and operations only pack. The staff page shows its accounts also online, so every visitor can try each role | One person should not handle both the money and the parcel. The demo is for trying, and moves no real money |
| DEC-035 | After the packing, a parcel waits until shipping staff hand it over. Buyers and operations can cancel before that, and operations also after a parcel came back | Real orders end in the middle: the buyer changes their mind, nothing is in stock, there is no shipper, or the address is wrong |
| DEC-036 | An order can reserve the money first. It is taken when the shipper takes the parcel. Canceling before that frees the money, without a refund and without a second person | The money never reached the shop, so nothing goes back. The two-person rule protects money that leaves the shop |
| DEC-037 | An order with reserved money can be sent in parts, and each parcel takes only its own money | The buyer pays only for what was sent. An order that is paid at once stays simple |
| DEC-038 | The card fields have their own seller, in the United States. Each order remembers how it was paid, and every call uses the seller of the order | PayPal does not allow the card fields for a seller in the Philippines. The demo should show both ways |
| DEC-039 | "Cards" and the change between its two ways load the page again | The script of PayPal keeps the first seller of a page. With two sellers on one page, it refused a good card |
| DEC-040 | Every visitor has a private shop. A visitor signs in with Clerk, and then the staff accounts work only with the orders of this visitor. The failed steps and the chosen broker are private too | Everybody can use the sample accounts online. With one shop for all, a visitor could see and change the test orders of others through these accounts |
| DEC-041 | The demo has no Apple Pay | A test card needs a test account of Apple, which probably needs the paid Apple Developer Program. The demo must be free, and a payment that nobody can try is not a demo |
| DEC-042 | The documents have their own repository, and the source code is private | Everybody can read how it is designed and built |
| DEC-043 | The documents start with a story of a shop owner and a programmer who are new to payments | Most readers know their need, and not the names of the PayPal features |

## What must be checked

These points were not settled by the PayPal documentation that was read in December 2026. Most are answered now. The ones without an answer are still open.

| ID | Question | Phase |
| --- | --- | --- |
| VERIFY-001 | Does a payment in US dollars to the seller account in the Philippines complete at once, or does it wait as `PENDING`? **Answered:** it completed at once, in December 2026 | 1 |
| VERIFY-002 | For how many days after a payment can it be refunded? | 1 |
| VERIFY-003 | How does the buyer choose another way to pay after a declined capture, with version 6 of the SDK? PayPal's page describes the older version | 1 |
| VERIFY-004 | Do card fields need an approval or a seller in a certain country, also in the sandbox? **Answered:** yes, a seller in one of [37 countries](https://developer.paypal.com/platforms/checkout/advanced). The Philippines is not one of them, and PayPal refused the fields for our seller, in December 2026. PayPal's own card form is allowed. A seller in the United States got the fields at once, without asking PayPal. See [SC-004](../02-scenarios/sc-004-cards.md) | 2 |
| VERIFY-005 | How does a sandbox buyer open a dispute, and how long does it take to appear in the API? **Answered:** in December 2026. In the Resolution Center at `https://www.sandbox.paypal.com/disputes/`, signed in as the test buyer. PayPal's [test page](https://developer.paypal.com/platforms/disputes/test-go-live) says that it needs a few minutes. In our test, it took about 3 | 3 |
| VERIFY-006 | Do payouts work in the sandbox without asking PayPal for access? **Answered:** yes, in December 2026. The feature must be on in the app, and the seller needs money in the currency of the payout. The seller in the Philippines had pesos but no dollars, and PayPal refused it. See [SC-011](../02-scenarios/sc-011-payouts.md) | 5 |
| VERIFY-007 | How long does a payment take to appear in the transaction search? **Answered:** up to three hours, says PayPal. In December 2026, the list of the sandbox ended about two hours before we asked. The answer tells this time, see [SC-012](../02-scenarios/sc-012-reports.md#5-the-list-of-paypal-is-late) | 5 |
| VERIFY-008 | What do Apple Pay and Google Pay need to work in the sandbox? **Partly answered** in December 2026, see [the check of phase 6](../04-delivery/01-roadmap.md#what-the-sandbox-allows-in-phase-6). Google Pay works with the seller in the United States, a Google account and the right test card, see [SC-015](../02-scenarios/sc-015-google-pay.md#5-in-the-sandbox). Apple Pay also needs an Apple device, a registered domain and an Apple developer account for the test cards | 6 |
| VERIFY-009 | Does the marketplace scenario need a second app of the type "Platform"? **Answered:** yes, in December 2026. Our two apps have the type "Merchant", and PayPal refuses a platform fee (`PLATFORM_FEES_NOT_SUPPORTED`) and the connection of a seller (`NOT_AUTHORIZED`). The dashboard offers the type "Platform" for both sellers | 6 |
| VERIFY-010 | Can the return address of Log in with PayPal be on `localhost`, or is a tunnel needed? **Answered:** not on `localhost`, in December 2026. PayPal refuses this address when the settings of the app are saved, and also `nativexo://paypalpay`, which it had put there itself. It takes `http://127.0.0.1:5173/`, so no tunnel is needed | 4 |
| VERIFY-011 | Can referenced payouts be tried in the sandbox without an approved platform account? **Answered:** yes, in December 2026. An app of the type "Merchant" cannot (`DELAYED_DISBURSEMENT_NOT_SUPPORTED`), but with one of the type "Platform", money was held and released without an approval. For real money, [PayPal must approve the platform](https://developer.paypal.com/docs/multiparty/get-started/) | 6 |
| VERIFY-012 | Does a web experience profile change a payment that was made with Orders v2? **Answered:** no. The [official description](https://github.com/paypal/paypal-rest-api-specifications) of Orders v2 has no field for a profile | 2 |
| VERIFY-013 | Do emails that Brevo sends for a Gmail sender reach the inbox, or the spam folder? **Answered:** the first one went to the spam folder of Gmail, in December 2026. Brevo replaced the sender with an address at `brevosend.com` | 1 |
| VERIFY-014 | How does the C# backend check a session token of Clerk? Clerk describes the steps, and no .NET library was found in the pages that were read. **Answered:** with the standard token check of ASP.NET Core and the public keys of Clerk | 1 |
| VERIFY-015 | Are messages and orders saved in one PostgreSQL transaction, and do they survive a restart? **Answered:** yes, tests check it. The API does this without Wolverine, see DEC-020 | 1 |
| VERIFY-016 | Does `IPaymentGateway` fit the payment of Stripe, where the money can be taken without a separate capture? | Before Stripe |
| VERIFY-017 | Can the worker stay on all the time in a Cloudflare container? | 1 |
| VERIFY-018 | Does the online demo need a production instance of Clerk with its own domain? | 1 |
| VERIFY-019 | Does PayPal still offer payment with cryptocurrency, and in which countries? **Answered:** yes, in December 2026, [only for sellers in the United States](https://developer.paypal.com/crypto/). Our seller there was refused at first (`NOT_ENABLED_FOR_PAYMENT_SOURCE`). On January 1, 2027, crypto was switched on in the sandbox, without a question. A test order works, and PayPal has a test page for "successful", "failed" and "canceled" | 6 |
| VERIFY-020 | Is there a test card reader for PayPal's point-of-sale system? Its pages could not be read. Searched again in December 2026: no test reader was found, so the demo only plays the steps of one, see [SC-026](../02-scenarios/sc-026-pay-in-the-store.md#4-the-card-reader) | 5 |
| VERIFY-021 | Can the local payment methods, donations, and payment links be used in the sandbox with our seller accounts? **Answered for the local methods**, in December 2026, for both sellers: Bancontact, eps, Przelewy24, BLIK, Multibanco and Trustly accept an order. iDEAL (`NOT_ENABLED_FOR_PAYMENT_SOURCE`) and MyBank (`PERMISSION_DENIED`) refuse it. Bancontact and eps were paid on PayPal's pretend bank page, and PayPal took the money without a capture call. All three refunds worked. The first one was refused with `REFUND_NOT_ALLOWED` in the first minutes after the payment, and worked a few minutes later. **Answered for donations**, in December 2026: PayPal takes the category `DONATION` from the seller in the United States, and refuses it for the one in the Philippines (`PERMISSION_DENIED_FOR_DONATION_ITEMS`), see [SC-024](../02-scenarios/sc-024-donations.md#5-not-every-seller-may-do-this). **Answered for payment links**, in December 2026: both sellers may create them. A sale sends only the events of payment links, so the webhook must ask for them, see [SC-025](../02-scenarios/sc-025-payment-links.md#3-how-the-shop-learns-about-a-sale) | 2 and 5 |
| VERIFY-022 | Can a sandbox seller in the Philippines be paid with Pay Later by a buyer in the United States? **Answered:** yes, in the sandbox, in December 2026. The offer needs the setting `testBuyerCountry`, and the plans need a buyer account in the United States | 2 |
| VERIFY-023 | Does taking a part of the reserved money need a setting in the PayPal account? PayPal's page says so. **Answered:** not in our sandbox account, in December 2026. A live account can differ | 2 |
| VERIFY-024 | Can a reservation be extended more than once? One page of PayPal says several times, and another says once. The demo asks PayPal each time and shows its answer | 2 |
| VERIFY-025 | Can a changed browser replace "always ask the bank" with a weaker choice when it sends the card? **Answered:** yes, in December 2026, with only the public client ID. The backend now remembers its own choice and refuses such an order, see [SC-004](../02-scenarios/sc-004-cards.md#5-the-check-by-the-bank) | 2 |
| VERIFY-026 | Which account does the Venmo login page of the sandbox accept? PayPal's page does not say it. **Answered:** a normal PayPal sandbox buyer from the United States, in December 2026, with a browser in phone view | 2 |

## Known risks

| Risk | What we do |
| --- | --- |
| The seller test account is in the Philippines, where Pay Later and Fastlane are not offered to real shops | Pay Later works in the sandbox with a buyer from the United States. Fastlane uses the seller in the United States |
| The seller test account may be shared with another project | Payments of both projects appear in one history. So the reports show only the payments that belong to the visitor |
| The sandbox can be slow or not available | The demo shows the error of PayPal and never guesses a result |

**Next page:** [Feature catalog](02-feature-catalog.md).
