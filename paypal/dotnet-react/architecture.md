# Architecture of dotnet-react

Version 1.0 | January 2027 | Status: first version.

This variant shows the PayPal demo with a C# backend and a React website. What the demo must do is described in the [PayPal documentation](../README.md). This page says only how this variant does it.

## The parts

![People, a buyer or staff, use the website paypal-demo-web. The website calls PayPal.Demo.Api under /api, shows the button with the script of PayPal, and signs buyers in at Clerk. The script and the API talk to the PayPal API in the sandbox. The API has its own PostgreSQL database. It sends work to the message broker, and the worker does it and answers "done" the same way. The worker has its own PostgreSQL database, asks Clerk for the email address, and sends emails with Brevo.](../story/images/architecture.png)

Only the API knows the secret of PayPal. PayPal also calls the API by itself, with [webhooks](../02-scenarios/sc-006-webhooks.md), which are left out here.

| Part | Technology | What it does |
| --- | --- | --- |
| `PayPal.Demo.Api` | ASP.NET Core Web API, C#, .NET 10, EF Core, PostgreSQL | Keeps the secret, sets the prices, saves the orders and keeps the log |
| `PaymentGateways.Core` | C# library | The shop: orders, roles, refunds with approval, and the interface `IPaymentGateway` |
| `PaymentGateways.PayPal` | C# library | The only code that knows PayPal |
| `PaymentGateways.Worker` | .NET 10 worker, PostgreSQL | Does the steps after a payment: email, fulfillment and shipping |
| Message broker | RabbitMQ at CloudAMQP, Azure Service Bus, Amazon SNS or Google Pub/Sub | Brings the messages from one program to the other |
| `paypal-demo-web` | React, TypeScript, Vite, Tailwind CSS, shadcn/ui | Shows the scenarios, the PayPal button and the log |
| `PayPal.Demo.Api.Tests` | xUnit | Checks the backend with a pretended PayPal |

The website uses PayPal's own React library, `@paypal/react-paypal-js`. It opens the window itself, because the ready button of version 11.0.0 ignores a later change of `commit`. The sign-in uses `@clerk/react`.

## Folders

```text
shared/dotnet/
  PaymentGateways.Core/
  PaymentGateways.Brokers/
  PaymentGateways.Messages/
  PaymentGateways.Worker/        the steps email, fulfillment and shipping
paypal/dotnet-react/
  PayPal.Demo.slnx
  compose.yaml                   the database during development
  src/
    PaymentGateways.PayPal/
    PayPal.Demo.Api/
    paypal-demo-web/
  tests/
    PayPal.Demo.Api.Tests/
```

What the Stripe demo will use again is in `shared/`. `PaymentGateways.Messages` has only the messages that the API and the worker both know. A new project is added only when a phase needs it.

## The payment gateway

The shop asks for a payment, and does not know who does it. `PaymentGateways.Core` has no reference to PayPal, so the compiler refuses a mistake.

| In `IPaymentGateway` | PayPal | Stripe, later |
| --- | --- | --- |
| Create a payment | Create an order | Create a PaymentIntent |
| Read a payment | Read the order | Read the PaymentIntent |
| Finish a payment after the buyer agreed | Capture the order | Capture, or only read the result |
| Give money back | Refund the capture | Create a refund |

- **Amounts** are whole cents with a currency. PayPal wants text such as `12.50`, and Stripe wants `1250`. Each gateway changes it by itself.
- **States** are our own: waiting for the buyer, approved, pending, paid, declined, partly refunded, refunded and closed. Each gateway translates its own words.
- **More than one seller** is possible. `IPaymentGateways` gives the gateway for the way an order is paid: for example `Wallet`, `Card` or `Venmo`. The order saves this way, and the shop does not know that there are two sellers.
- **A lost answer** is a result of its own, "not known". It is never the same as "declined".
- **The idempotency key** comes from the shop. Each gateway sends it in its own way.
- **Test mode only:** the PayPal code has a fixed sandbox address. The Stripe code will refuse a key that is not a test key.
- **The buttons are not shared.** Each gateway has its own part in the browser.

Not every gateway can do everything. So each extra ability has its own small interface, and a gateway takes only the ones that it can do:

| Interface | Ability | Scenario |
| --- | --- | --- |
| `ITrackParcels` | Knows where the parcel is | SC-001 |
| `IPriceDelivery` | Changes the delivery price while the window is open | SC-001 |
| `IHandleDisputes` | Answers complaints | SC-007 |
| `ISellSubscriptions` | Takes money again and again | SC-008 |
| `ISaveMethods` | Keeps a card or an account | SC-009 |
| `ISendInvoices`, `IAgentTools` | Sends bills, and prepares them with the tools for AI agents | SC-010, SC-028 |
| `IPayPeople` | Pays several people | SC-011 |
| `IListMoney` | Lists payments and fees | SC-012 |
| `ISellForOthers` | Splits a payment between shops, and holds it | SC-013, SC-017 |
| `ITakeCardTokens` | Takes a card token that works once | SC-014 |
| `ISellByLink` | Sells with a link | SC-025 |

`IAssistant` is the language model of SC-028, and no part of a gateway.

What only PayPal has does not go through the shop: Log in with PayPal, the web profiles and the token for the script of Fastlane. The API uses `PaymentGateways.PayPal` directly for these.

The interface gets a method only when a scenario uses it. Stripe is the real test of it (VERIFY-016), so small changes are expected then.

## Messages

- Each program has its own PostgreSQL database. The worker never reads the orders of the API: it knows only what the messages say.
- The API saves a message in the table `OutgoingMessages`, in the same transaction as the order. This is the outbox. The class `SendMessages` sends it, and marks it after the broker has accepted it. The message stays, with the answer of the worker beside it, so the demo can show both. It looks for new messages every second.
- `PaymentGateways.Brokers` has the interface `IBroker` with one class for each broker. A program uses every broker that has its settings. The table `ChosenBrokers` says which one gets the next messages of a private shop. `SendMessages` has one loop for each broker, so one that is away stops only the shops that use it. In any case, both programs listen to all of them.
- Wolverine does not talk to the brokers, because it starts a program only when they answer. Both programs start without a broker, and connect again by themselves.
- In the worker, the class `ReceiveWork` gives each message to Wolverine. Wolverine saves each message before it is handled, and tries again after 5 seconds, 30 seconds, 2 minutes, 10 minutes, 1 hour and 6 hours. Then the message goes to the table `wolverine_dead_letters`.
- The email step has a list of the emails that were sent, so the same message twice sends one email.
- The worker answers through the broker that brought the work. When that one is down, it uses another one that is set up.
- Wolverine is version 6. Version 7 needs a newer PostgreSQL driver than Entity Framework for .NET 10 can use.
- Each step has its own queue, so a broken email step does not stop the shipping. One message is work for one step.
- For each message to a step, the API also saves a job. It shows if the work is waiting, done, failed or stopped. The worker answers in the queue `answers`, and the class `ReceiveAnswers` reads it.
- The worker only says that a step is done. The API decides what happens with the order, so a full refund stops a parcel until the last moment.
- Only the API talks to PayPal. When the label is made, the worker sends the tracking number in its answer, and the API keeps it. It adds it at PayPal when shipping staff hand the parcel over.
- Cancelling and shipping each change the order in one conditional statement of the database, so only one of the two can win.
- A new broker is one more class behind `IBroker`, and changes none of the steps.
- The start of a program must never clear saved messages. Some setup examples of Wolverine do this, so tests check it (VERIFY-015).

[When a step fails](../02-scenarios/sc-020-when-a-step-fails.md) describes what the messages are and how the demo recovers.

## The website

| Folder in `paypal-demo-web/src` | What is in it |
| --- | --- |
| `components/ui/` | The components of shadcn/ui. A new one is added with `npx shadcn@latest add <name>` |
| `components/` | The screens: one for each scenario, the order, the log, the scenario list and the sign-in button |
| `lib/` | The requests to the backend, the types, the meaning of the states, and the idempotency keys |
| `prototype/` | Everything that is only pretended. It is used only by `npm run prototype` |

The website shows all 28 scenarios. SC-019, SC-020 and SC-021 have no page of their own there, because all the others use them.

### The prototype

`npm run prototype` starts the website without a backend, and with every screen that exists. In `lib/api.ts`, the interface `ShopApi` is what the backend can do today, and `PrototypeApi` adds what only the prototype can do. A method moves from the second to the first when its backend is built.

- `prototype/mock-api.ts` answers instead of the backend. It keeps orders in the form of PayPal inside, and translates them as the real backend does.
- `prototype/paypal-window.tsx` is a pretended PayPal window without a login.
- `prototype/prototype-bar.tsx` is the list at the top of the page. It chooses what happens, such as a declined payment, and who is using the page.

The sign-in is real also here, but the pretended backend does not check it. Orders and the log start empty again when a user signs out.

## Requests to the backend

| Request | What it does | Who may | PayPal is called |
| --- | --- | --- | --- |
| `GET /api/config` | Gives the client ID to the website, or says that the setup is missing | Everybody | No |
| `GET /api/products` | Lists the products with their prices | Everybody | No |
| `POST /api/staff/sign-in` and `sign-out` | Gives or removes the cookie of staff. The sign-in needs the token of Clerk too, and the cookie then belongs to this visitor | Signed in with Clerk | No |
| `GET /api/staff/accounts` | Gives the sample accounts, or an empty list when `Staff:FillInAccounts` is off | Everybody | No |
| `GET /api/me` | Says who is signed in, and with which role | Everybody who is signed in | No |
| `POST /api/orders` | Creates an order from a product and a quantity, and if wanted with the settings of [SC-018](../02-scenarios/sc-018-checkout-branding.md) | Buyer | Yes |
| `POST /api/paypal/web-profiles` | Saves these settings as a web profile at PayPal, for three hours | Everybody who is signed in | Yes |
| `GET /api/orders` | Lists the saved orders | Own shop | No |
| `GET /api/orders/{id}` | Reads an order | Own shop | Yes |
| `POST /api/orders/{id}/capture` | Takes the money | Buyer: own | Yes |
| `POST /api/orders/{id}/tracking` | Adds a tracking number | Shipping, administrator | Yes |
| `POST /api/orders/{id}/packed` | Says that the order is packed. A quantity packs only a part | Operations, administrator | No |
| `POST /api/orders/{id}/extended` | Extends the reservation of the money | Operations, administrator | Yes |
| `POST /api/orders/{id}/shipped` | Says that the shipper took the parcel | Shipping, administrator | Yes |
| `POST /api/orders/{id}/returned` | Says that the parcel came back, and why | Shipping, administrator | No |
| `POST /api/orders/{id}/cancel` | Cancels the order, and gives the money back | Buyer: own. Operations, administrator | Yes |
| `POST /api/orders/{id}/jobs/{jobId}/retry` | Sends a failed step again | Administrator | No |
| `GET /api/steps/broken` | Lists the steps that are broken on purpose | Everybody who is signed in | No |
| `POST /api/steps/{step}` | Breaks or repairs a step | Administrator | No |
| `POST /api/orders/{id}/refunds` | Prepares a refund | Cashier, administrator | No |
| `POST /api/refunds/{id}/approve` | Approves a refund and sends it | Another administrator | Yes |
| `POST /api/refunds/{id}/refuse` | Refuses a refund | Another administrator | No |
| `POST /api/orders/{id}/paypal-problem` | Pays with a problem that the visitor chose | Buyer: own | Yes |
| `POST /api/donations`, `POST /api/counter-sales` | Creates a donation, or a sale at the counter | Buyer | Yes |
| `/api/subscriptions` | Subscribes, reads, pauses, changes and cancels | Buyer: own | Yes |
| `/api/saved-methods` | Saves, lists and removes a card or an account | Buyer: own | Yes |
| `/api/links` | Makes a payment link, changes its price and stops it | Buyer: own | Yes |
| `/api/invoices`, `POST /api/assistant` | Makes, sends and changes invoices, also from one sentence | Buyer: own | Yes |
| `/api/market/sales` | Buys from several shops, and pays or refunds one of them. A refund needs two people | Own shop | Yes |
| `/api/payouts` | Prepares, approves and sends a payout | Cashier, administrator | Yes |
| `GET /api/report` | Compares the shop with PayPal | Cashier, administrator | Yes |
| `GET` and `POST /api/broker` | Shows the message broker, or chooses another one | Everybody who is signed in. Choosing: administrator | No |
| `/api/paypal/login` | Starts and finishes "Log in with PayPal" | Everybody who is signed in | Yes |
| `POST /api/paypal/browser-token` | Gives the token for the script of Fastlane | Everybody who is signed in | Yes |
| `GET /api/events` | Shows the sign-in, and the calls to PayPal | Own shop | No |
| `GET /api/messages` | Shows the messages of the broker, the calls of the worker to Clerk and Brevo, and the events of PayPal | Own shop | No |
| `POST /api/webhooks/{seller}` | Takes a message of PayPal | Everybody, but only PayPal can sign it | No |
| `POST /api/webhooks/events/fetch` | Asks PayPal for missed events | Own shop | No |
| `POST /api/webhooks/events/{id}/resend` | Lets PayPal send an event again | Own shop | No |
| `GET /api/disputes` | Lists the disputes | Own shop | No |
| `POST /api/orders/{id}/disputes/find` | Asks PayPal about the disputes of an order | Own shop | No |
| `POST /api/disputes/{id}/evidence`, `/message` or `/escalate` | Answers without money | Cashier | No |
| `POST /api/disputes/{id}/settlements` | Prepares an offer, or giving everything back | Cashier | No |
| `POST /api/settlements/{id}/approve` or `/refuse` | Decides about it | Another administrator | No |
| `POST /api/disputes/{id}/paypal-verdict` | Decides as PayPal, only in the sandbox | Administrator | No |
| `POST /api/orders/{id}/delivery` | Changes the delivery and the total, while the PayPal window is open | Buyer: own | No |

"Own shop" means the orders of the visitor who is signed in, for the buyer and for the staff of this visitor. "Staff" means cashier, operations, shipping or administrator. A request with an `Authorization` header is from a buyer, and is checked as a token of Clerk. Every other request needs the cookie of staff, and only this cookie can hold a role.

- Every request about an order, and the log, needs a sign-in. Buyers send a session token of Clerk in the `Authorization` header. The backend checks its signature with the [public keys of Clerk](https://clerk.com/docs/guides/sessions/manual-jwt-verification), its time and the website it was made for.
- The backend writes the number of the Clerk user in the field `custom_id` of the PayPal order. Before it answers a buyer about an order, it compares this number with the user.
- A `POST` that creates something, or that asks PayPal with a new key, needs the header `Idempotency-Key`. The website makes the key, and the backend passes it to PayPal. A refund is sent with its own saved number as the key, so a second approval cannot send it twice.
- The answers about an order use our own states. What PayPal really said is in the log, without changes, so the demo still shows it.
- If PayPal cannot be reached, the backend answers with 503. It does not use 502, because Cloudflare replaces such an answer with its own page. The website then keeps the key for the next try.
- Every 30 seconds, the backend asks PayPal about payments whose answer got lost.

## Keys

The keys, the secret stores of the four clouds and the names are on the page [deployment and secrets](deployment-and-secrets.md). During development, they are saved with [.NET user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets), in the Windows profile of the developer and outside the project folder. User secrets are not encrypted, and they are meant only for development.

The website needs only the publishable key of Clerk, which is not a secret.

Run these in the folder `src/PayPal.Demo.Api`. The second one asks for the secret, so it is not saved in the history of the terminal:

```powershell
dotnet user-secrets set "PayPal:ClientId" "<client ID>"
```

```powershell
dotnet user-secrets set "PayPal:ClientSecret" (Read-Host "Client secret" -MaskInput)
```

The card fields need a second seller, so there are two more keys. Without them, the API starts, and only the card fields are missing:

```powershell
dotnet user-secrets set "PayPal:Us:ClientId" "<client ID of the seller in the United States>"
```

```powershell
dotnet user-secrets set "PayPal:Us:ClientSecret" (Read-Host "Client secret, United States" -MaskInput)
```

```powershell
dotnet user-secrets set "Clerk:Issuer" "https://<name>.clerk.accounts.dev"
```

```powershell
dotnet user-secrets set "RabbitMq:Uri" (Read-Host "Address of RabbitMQ" -MaskInput)
```

The worker has its own keys. Run these in the folder `shared/dotnet/PaymentGateways.Worker`:

```powershell
dotnet user-secrets set "RabbitMq:Uri" (Read-Host "Address of RabbitMQ" -MaskInput)
```

```powershell
dotnet user-secrets set "Clerk:SecretKey" (Read-Host "Secret key of Clerk" -MaskInput)
```

```powershell
dotnet user-secrets set "Brevo:ApiKey" (Read-Host "API key of Brevo" -MaskInput)
```

```powershell
dotnet user-secrets set "Brevo:SenderEmail" "<verified sender>"
```

The marketplace has its own app. Its keys are `PayPal:Platform:ClientId` and `PayPal:Platform:ClientSecret`, and belong to the API.

A program that misses one of the other keys does not start, and says the name of the key. Only the keys of the second seller and of the marketplace can be missing.

The address of Clerk is called **Frontend API URL** in its dashboard, on the page API keys.

### Staff accounts

The accounts for a developer computer are in `src/PayPal.Demo.Api/appsettings.Development.json`, under `Staff:Accounts`. This file is not used online. There, each account comes from the secret store, for example as `Staff__Accounts__adam__Password`. Without accounts, nobody can sign in as staff.

## Running it

Docker must run, for the database. The keys must be saved, as described above. Then, in the folder `paypal/dotnet-react`:

| Command | What it does |
| --- | --- |
| `docker compose up -d` | Starts the database |
| `dotnet run --project src/PayPal.Demo.Api` | Starts the API at `http://localhost:5080`. It creates the tables by itself |
| `dotnet run --project ../../shared/dotnet/PaymentGateways.Worker` | Starts the worker, which sends the emails. It creates its own database |
| `npm --prefix src/paypal-demo-web run dev` | Starts the website at `http://localhost:5173` |
| `dotnet test tests/PayPal.Demo.Api.Tests` | Runs the tests. They start their own database and message brokers in Docker, and remove them afterwards |

Vite sends every request that starts with `/api` to the backend. The browser sees only one address, so no cross-origin (CORS) settings are needed.

## How the rules are kept

| Rule | How |
| --- | --- |
| [BR-001](../03-reference/04-rules.md) | The request to create an order has no field for a price |
| BR-008 | The address of the sandbox is a constant in the PayPal client |
| BR-009 | Only `/api/config` gives out a key, and it is the client ID. For Fastlane, the browser gets a short token that PayPal makes for browsers. The answer with the access token is not written to the log |
| BR-010 | The API has a list of allowed host names, and refuses all others. During development, it is only `localhost` |
| BR-011 | All calls go through one PayPal client, which writes the log |
| BR-024 | The code reads keys only from the configuration of .NET, and has no library of a cloud |

## Limits

- The log of the PayPal calls is in memory. It keeps the last 2,000 calls of all visitors, shows each visitor the last 200 of their own, and is empty after a restart. A call that belongs to nobody is shown to nobody. The messages and the calls to Clerk and Brevo are in the database. The page shows the last 100 of each, and nothing deletes the old ones.
- One copy of the API and one of the worker run at a time. The access token and the log are in the memory of the API, and the worker handles one email after the other.

**Back to:** [PayPal documentation](../README.md).
