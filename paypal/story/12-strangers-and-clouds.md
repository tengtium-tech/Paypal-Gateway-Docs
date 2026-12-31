# Strangers and clouds

Version 1.0 | January 2027 | Status: first version.

*Chapter 12 of [the story](README.md): how strangers stay out, and where the demo runs.*

> Maya asks: "Is it safe, and can it go online?"

Sam's order is done. One question is left: what stops a stranger, and where does all this run?

## What the shop does not trust

| It does not trust | So it |
| --- | --- |
| The browser | Uses its own prices, and checks the person and the role for each request |
| Somebody who calls the API directly | Refuses every request that did not come through the website. PayPal calls through the website too |
| A message at the webhook address | Asks PayPal if it is real |
| A second try with the same number | Does the work once |
| A missing answer | Asks again, and never guesses |
| A wrong setting | Can reach only the sandbox. The address is fixed in the code, so no setting can move real money |

## Where it runs

![A visitor opens the website at Cloudflare. The website passes requests with a key to one container at Railway, which holds the API and the worker, beside a PostgreSQL database service with two databases. The API sends one sentence back through the website to the language model at Cloudflare. The container also uses RabbitMQ at CloudAMQP, PayPal, Clerk and Brevo.](images/online.png)

| Place | What runs there |
| --- | --- |
| Cloudflare | The website, and the language model |
| Railway | The API and the worker in one container, and the databases |
| CloudAMQP | The message broker |

The demo is built for free plans. When the free amount of a month is used up, the shop stops until the next month, instead of sending a bill.

The code knows no cloud. It reads its settings from the environment, so the same programs can run on Azure, Google Cloud or AWS. Files for Azure are ready, but were not used.

## Before real money

This is a demo. A real shop needs more, and the [rules](../03-reference/04-rules.md#not-ready-for-real-money) name the first things.

## To remember

- **If it is your shop:** This demo is for learning. A real shop needs more before it takes real money.
- **If you build it:** Trust nothing that comes from outside, and keep the test keys and the real keys apart.

## Read more

[Rules](../03-reference/04-rules.md) and [Deployment and secrets](../dotnet-react/deployment-and-secrets.md).

This is the end of the story. Now try it yourself, as Maya, Noah or Sam.

**Next page:** [Demo script](demo-script.md), a walk through the demo in 15 minutes.
