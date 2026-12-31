# What runs behind the page

Version 1.0 | January 2027 | Status: first version.

*Chapter 2 of [the story](README.md): what runs behind the page, and who asks whom.*

> Noah asks: "Can I not just put the PayPal button on the page?"

Sam sees a website. The website is only a face: it knows no secret, and it decides nothing about money. Behind it are two programs, and each one has its own database.

![The browser opens the website, and the website sends every request to the API. The API calls the PayPal sandbox, and PayPal sends webhooks back. The API has its own database. It gives work to the message broker, which brings it to the worker, and the answer comes back the same way. The worker has its own database. It asks Clerk for the email address, and Brevo delivers the email.](images/parts.png)

Solid lines are questions, and somebody waits for the answer. Dashed lines are messages, and nobody waits.

| Part | What it does | What it never does |
| --- | --- | --- |
| Website | Shows the pages, and opens the PayPal window | Decide a price, or that something is paid |
| API | Keeps the orders, checks the rights, and talks to PayPal | Wait for an email or a parcel |
| Message broker | Keeps each message until its work is finished | Look inside |
| Worker | Sends the emails, and prepares the packing and the label | Talk to PayPal, or read the database of the API |

## Why two programs?

An email can take seconds, or fail for an hour. Sam should not wait for it. So the API only does what Sam waits for, and the worker does the rest. [Chapter 5](05-one-payment-many-steps.md) shows what this is good for.

## Ready for another gateway

The orders, the roles and the refunds do not know PayPal. They ask a **payment gateway**, and PayPal is the first one behind this door. Stripe is planned as the next one, and Braintree after it.

## To remember

- **If it is your shop:** A pay button alone is not enough. Somebody has to keep the orders and check the payments.
- **If you build it:** Keep the secret key and the prices on the server. The page in the browser gets neither.

## Read more

The [architecture page](../dotnet-react/architecture.md) has the folders, the requests and the settings.

**Next page:** chapter 3, [Sam signs in](03-sam-signs-in.md).
