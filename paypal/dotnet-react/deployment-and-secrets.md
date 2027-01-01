# Deployment and secrets

Version 1.0 | January 2027 | Status: first version.

The demo must run on Azure, Google Cloud, AWS, Cloudflare and Railway, and also with its parts on different clouds. This page says how, and where every key is kept. It is online with Cloudflare and Railway. The files for Azure are ready, and were not used.

## One way to read a key

The programs read a key only through the configuration of .NET. They do not know which secret store is behind it. In a cloud, the platform reads the store and gives the value to the program as an environment variable.

![Five places can keep the keys, one for each cloud: Key Vault at Azure, Secret Manager at Google Cloud, Secrets Manager at AWS, Worker secrets at Cloudflare, and the variables of the service at Railway. Each one gives the keys to the program as environment variables, such as PayPal__ClientSecret. The configuration of .NET reads them, with the name PayPal:ClientSecret. On a developer computer, the user secrets go to the configuration directly. The API and the worker each read only their own keys.](../story/images/secrets.png)

A new cloud therefore changes the deployment files, and not the code.

| Cloud | Where the containers run | Secret store | When a new value is used |
| --- | --- | --- | --- |
| Azure | Container Apps | [Key Vault](https://learn.microsoft.com/azure/container-apps/manage-secrets) | Within 30 minutes, if the reference names no version |
| Google Cloud | Cloud Run | [Secret Manager](https://docs.cloud.google.com/run/docs/configuring/services/secrets) | With a new deployment. Google advises to name a fixed version |
| AWS | ECS. App Runner takes no new customers | [Secrets Manager](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) | With a new deployment |
| Cloudflare | Containers, with the paid Workers plan | [Worker secrets or Secrets Store](https://developers.cloudflare.com/containers/examples/env-vars-and-secrets/) | At the next start. A small Worker passes the value to the container |
| Railway | One service for the API and the worker | [Variables of the service](https://docs.railway.com/variables). A sealed variable cannot be read again | With a new deployment |

## The keys

In an environment variable, two underscores replace the colon: `PayPal:ClientSecret` becomes `PayPal__ClientSecret`. In a secret store, the name has small letters and hyphens, because Key Vault does not allow underscores.

| Name in the program | Name in the store | Secret | API | Worker |
| --- | --- | --- | --- | --- |
| `PayPal:ClientId` | `paypal-client-id` | No | Yes | No |
| `PayPal:ClientSecret` | `paypal-client-secret` | Yes | Yes | No |
| `PayPal:Us:ClientId` | `paypal-us-client-id` | No | Yes | No |
| `PayPal:Us:ClientSecret` | `paypal-us-client-secret` | Yes | Yes | No |
| `PayPal:Platform:ClientId` | `paypal-platform-client-id` | No | Yes | No |
| `PayPal:Platform:ClientSecret` | `paypal-platform-client-secret` | Yes | Yes | No |
| `PayPal:PretendedCaptureIssue` | Never set online. The sandbox then refuses every charge, for example with `AUTHORIZATION_EXPIRED` | No | For tests | No |
| `Clerk:Issuer` | `clerk-issuer` | No | Yes | No |
| `Web:Origins:0` | Not in the store. It is a normal setting | No | Yes | No |
| `Staff:Accounts:<user>:Password` | `staff-<user>-password` | Yes | Yes | No |
| `Staff:Accounts:<user>:Name` and `Role` | Not in the store. They are normal settings | No | Yes | No |
| `Web:ProxyKey` | Only at Railway and Cloudflare | Yes | Yes | No |
| `Assistant:Url` | Not in the store. The step `Website` saves it | No | Yes | No |
| `Assistant:Key` | Never set online, where `Web:ProxyKey` is used. The developer computer has a made-up one | No | For development | No |
| `Clerk:SecretKey` | `clerk-secret-key` | Yes | No | Yes |
| `RabbitMq:Uri` | `rabbitmq-uri` | Yes, it contains the password | Yes | Yes |
| `ServiceBus:ConnectionString` | `service-bus-connection` | Yes | Yes | Yes |
| `Sns:Region` | Not in the store. It is a normal setting | No | Yes | Yes |
| `Sns:AccessKey` and `Sns:SecretKey` | `sns-access-key` and `sns-secret-key` | Yes. On AWS, they are not needed | Yes | Yes |
| `PubSub:ProjectId` | Not in the store. It is a normal setting | No | Yes | Yes |
| `PubSub:Credentials` | `pubsub-credentials` | Yes. On Google Cloud, it is not needed | Yes | Yes |
| `ConnectionStrings:Database` | `api-database` and `worker-database` | Yes, it contains the password | Its own | Its own |
| `Brevo:ApiKey` | `brevo-api-key` | Yes | No | Yes |
| `TestBuyer:Password` | Not at Azure yet | Yes, but signed-in visitors see it | Yes | No |
| `Brevo:SenderEmail` | `brevo-sender-email` | No, but it is a personal address | No | Yes |

- Each program gets only the keys that it needs.
- All keys are in the store, also those that are not secret. There is one place to look.
- The program reads the store with the identity that the cloud gives it. There is no key to open the store.
- If the parts run on two clouds, each cloud has only the keys of its own part.
- `Clerk:Issuer` is the address of the Clerk application. The API accepts only session tokens from there. `Web:Origins` lists the addresses of the website, and a token made for another website is refused.
- The publishable key of Clerk is not a secret. It is built into the website.

## Parts on different clouds

- The API and the worker are container images. The same image runs on every cloud.
- The website is a set of files. The place that serves it also forwards `/api` to the API, so the browser still sees one address.
- RabbitMQ is at CloudAMQP, so every cloud can reach it. The other three brokers can also be reached from every cloud, with their keys. At least one broker must be set up.
- The two databases are PostgreSQL. A program knows only the connection string, so the database can be in any cloud. It should be close to its program.
- The worker waits for messages all the time, and the API sends saved messages in the background. Both need a container that is always on. Cloud Run needs instance-based billing for this. A container at Cloudflare can stop when it is idle, so the worker should run on another cloud (VERIFY-017).

## Cloudflare and Railway for free, step by step

The files are in `deploy/cloudflare-railway`. They need Docker, Node.js and PowerShell 7.4. Sign in first, with `npx @railway/cli login` and `npx wrangler login`.

![A visitor opens the website at Cloudflare. The website passes requests with a key to one container at Railway, which holds the API and the worker, beside a PostgreSQL database service with two databases. The API sends one sentence back through the website to the language model at Cloudflare. The container also uses RabbitMQ at CloudAMQP, PayPal, Clerk and Brevo.](../story/images/online.png)

| Step | What it does |
| --- | --- |
| `Check` | Builds the website and the container on this computer. It uploads nothing |
| `Project` | Makes the project at Railway, with a PostgreSQL database and the service `shop` |
| `Keys` | The first time, asks for the address of a second RabbitMQ. Copies the other keys from the user secrets of this computer, and makes new passwords for staff. It shows none of them. When the demo is online already, the API restarts with the new keys |
| `Program` | Uploads the source of the API and the worker, and starts them in one container |
| `Website` | Uploads the website to Cloudflare, and tells the API its address |

```powershell
./deploy/cloudflare-railway/deploy.ps1 -Step Check
```

- Cloudflare serves the website, and sends `/api` to Railway. The browser sees one address.
- The demo online has its own RabbitMQ. With a shared one, the worker on a developer computer would take its messages.
- [The free plan of Railway](https://docs.railway.com/reference/pricing/plans) gives 5 dollars of use in a month. At rest, the demo needs about 3. When the money is used, the shop stops until the next month.
- A new account at Railway starts with [a trial](https://docs.railway.com/reference/pricing/free-trial) of 5 dollars for 30 days. When it ends, the shop stops. Then choose the free plan, and deploy again. On the free plan, a program can sleep after 5 to 10 minutes without outgoing traffic. I have not tried yet what this means for the worker.
- Only the source folders are uploaded, without the settings for development.
- When the API or the worker stops, the container stops too, and Railway starts both again.
- In one container, both programs can see all keys. A real shop uses the two separate images, so each program gets only its own keys.
- The website and the API share the key `Web:ProxyKey`, which the step `Website` makes. The API refuses requests without it, so nobody can go around the website. With it, the API also believes the address of the visitor, for the limit of sign-in tries.
- The website also asks the language model for [SC-028](../02-scenarios/sc-028-ai-agent.md), under `/model`. It answers only to the API, with the same key. Workers AI belongs to the same account, so it needs no key of its own.
- To remove everything, delete the project at Railway and the Worker `payment-gateways-demo` at Cloudflare.

## CI/CD with GitHub Actions

**CI** (continuous integration) tests each change. **CD** (continuous deployment) puts a tested change online. GitHub does both, on a new machine for each run.

| What happens | What GitHub does |
| --- | --- |
| A push to a branch | The workflow `CI` runs all tests of the backend and the frontend |
| A push or merge to `main` | The workflow `Deploy` runs the same tests. When all pass, it deploys the backend to Railway and the frontend to Cloudflare, and asks the demo online for an answer |
| A test fails | Nothing is deployed, and the old version stays online |

- **One way to deploy:** the workflow runs the steps `Program` and `Website` of `deploy.ps1`, as a person does on their own computer.
- **The tests need no keys.** PayPal, Clerk and Brevo are pretended, and the database and the message brokers start in Docker.
- **One deployment at a time.** A second run waits for the first.
- **How long it takes:** the first automatic run needed about 11 minutes, and 9 of them were the tests. Near the end, the demo can show an error for a moment, while the API restarts.

GitHub needs four values. Secrets cannot be read again after saving, and GitHub hides them in its log.

| Name | Kind | What it is |
| --- | --- | --- |
| `RAILWAY_TOKEN` | Secret | A project token of Railway, for this project only. Railway must verify the account first, and connecting GitHub is enough |
| `CLOUDFLARE_API_TOKEN` | Secret | A token from the template "Edit Cloudflare Workers", for one account and with an end date |
| `CLOUDFLARE_ACCOUNT_ID` | Variable | The number of the account at Cloudflare |
| `VITE_CLERK_PUBLISHABLE_KEY` | Variable | The public key of Clerk, which every browser gets |

The keys of PayPal, Clerk and Brevo are not at GitHub. They stay in the variables of the service at Railway, and the step `Keys` is still done by hand.

## Azure, step by step

The files are in `deploy/azure`. They need the Azure CLI, Docker and PowerShell 7. The account needs the role Owner, because the files also give rights.

| Step | What it does |
| --- | --- |
| `Check` | Shows what `Base` would create. It creates nothing |
| `Base` | Makes a new resource group with the database, Key Vault, Service Bus, the registry for the images and the place where the programs run |
| `Keys` | Copies the keys from the user secrets of this computer to Key Vault, and makes new passwords for staff. It shows none of them |
| `Images` | Builds both images and uploads them |
| `Apps` | Starts both programs, and shows the address of the website |

```powershell
./deploy/azure/deploy.ps1 -Step Check -Subscription <id of the subscription>
```

- Run the steps in this order. `Images` shows a tag, and `Apps` needs it: `-Tag <tag>`.
- The website is inside the image of the API, so there is one address.
- Online, the broker is Azure Service Bus. The demo online must not share a RabbitMQ with a developer computer, because one worker would take the messages of the other.
- The passwords of staff are in Key Vault, with names such as `staff-adam-password`.
- To remove everything and stop the costs, delete the resource group.
- Two things are simpler than for real data: both programs use the same database user, and the address of the database can be reached from inside Azure. A long password protects it.

## What changes when the demo is online

- The API accepts only the host names from its configuration (BR-010).
- Everybody can open the page. With `Staff:FillInAccounts`, every visitor can also be staff, but only in their own private shop. Nobody sees or changes the orders of another visitor. The names of buyers do not show, because Clerk does not send them. Use this only for a demo without real money.
- The cookie of staff is protected with keys that .NET keeps on the disk. A container loses them at a restart, and staff then sign in again.
- The start of a program names a missing key, and never shows a value (BR-024).

**Back to:** [Architecture](architecture.md).
