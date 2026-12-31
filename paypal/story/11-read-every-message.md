# Read every message

Version 1.0 | January 2027 | Status: first version.

*Chapter 11 of [the story](README.md): everything that was sent and received can be read.*

> Noah asks: "How do I learn what to send, and what comes back?"

This is the heart of the demo. Most shops hide what they say to PayPal. Here, a dark panel beside every page shows it: what we sent on one side, and what came back on the other.

![Clerk, PayPal, the message broker and Brevo are on the left. The backend writes down both sides of every talk. Nothing secret gets in: no keys, tokens or card numbers. The lines of Sam go only to the screen of Sam, and the lines of Eve only to the screen of Eve.](images/log.png)

## The first lines of Sam

| Line | Who talks | What it shows |
| --- | --- | --- |
| 1 | The browser and our API | Clerk says who Sam is |
| 2 | Our API and PayPal | An access token, when a new one is needed |
| 3 | Our API and PayPal | Create the order |
| 4 | Our API and PayPal | Take the money |
| 5 | Our API and the message broker | Work for the email and the packing |
| 6 | The worker, Clerk and Brevo | The question for the address, and the email |

PayPal shows up only when Sam does something that needs PayPal. The list "Show" chooses one company, such as only PayPal or only the broker.

## What the panel never shows

- keys, passwords and access tokens
- card numbers and codes
- the lines of another visitor

The lines about PayPal and the sign-in are in the memory of the API, so they are gone after a restart. The orders, the broker messages and the emails are in the database, and stay.

## To remember

- **If it is your shop:** You can skip this one, or watch it once. It shows that nothing is hidden.
- **If you build it:** Click a feature, and read the real request beside the real answer.

## Read more

[Where to see them](../02-scenarios/sc-020-when-a-step-fails.md#where-to-see-them), [API calls and webhooks](../03-reference/02-api-calls-and-webhooks.md), and the rules BR-009 and BR-011 on the page [Rules](../03-reference/04-rules.md).

**Next page:** chapter 12, [Strangers and clouds](12-strangers-and-clouds.md).
