# Who comes to the shop

Version 1.0 | January 2027 | Status: first version.

*Chapter 1 of [the story](README.md): who comes to the shop, and which companies help it.*

> Maya asks: "I only want a pay button. Why do you talk about so many companies?"

Sam wants a coffee mug. For Sam this is one page and one button. Behind the button, four people do their work, and five other companies help.

Nothing here is real except the technology. The mug is made up, the staff are made up, and the money is test money. The calls to PayPal are real calls to its test system, the sandbox.

![On the left are the people: the buyer uses the shop page; the cashier, operations, shipping and the administrator use the staff page. Both pages ask the backend, which has the prices, the rules and the checks. On the right are other companies: Clerk checks who somebody is, the PayPal sandbox has the test money, one of four message brokers carries the work, Brevo sends the emails, and a language model reads one sentence.](images/context.png)

## The people

| Person | What they do | What they cannot do |
| --- | --- | --- |
| Sam, the buyer | Orders, pays, cancels, and complains when the parcel never comes | See the orders of another visitor |
| Carla, the cashier | Looks after the money, and prepares refunds | Approve a refund |
| Olivia, operations | Packs the parcels, and cancels what cannot be sent | Give money back |
| Sofia, shipping | Hands the parcels to the shipper | Pack, or touch the money |
| Adam and Bea, administrators | Approve refunds, repair failed work, and choose the message broker | Approve a refund that they prepared themselves |

In the demo, you are all of them. You buy as Sam, and then you change to the staff page and do the rest of the work.

## The other companies

| Company | What it does | What the shop still decides |
| --- | --- | --- |
| PayPal | Moves the money, and hears complaints | The price, what may be refunded, and who must agree |
| Clerk | Checks the email address of a visitor | What this visitor may see |
| CloudAMQP, or another message broker | Keeps the work until somebody has done it | What the work is |
| Brevo | Delivers the emails | What is written, and when |
| Cloudflare | Runs the website and the language model | If the answer of the model is used |

## To remember

- **If it is your shop:** You decide the prices, the refunds and who may do what. PayPal only moves the money.
- **If you build it:** Draw this picture first. It shows what you must build, and what somebody else already does.

## Read more

[Roles and order work](../02-scenarios/sc-021-roles-and-order-work.md) has the exact rights of each person. The [scope](../01-project/01-scope-and-decisions.md) says what the demo leaves out.

**Next page:** chapter 2, [What runs behind the page](02-behind-the-page.md).
