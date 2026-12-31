# Sam signs in

Version 1.0 | January 2027 | Status: first version.

*Chapter 3 of [the story](README.md): Sam signs in, and gets a private shop.*

> Maya asks: "Does my customer need an account?"

Sam can look around without an account. But at the first click on "pay", the shop wants to know who is there. An order belongs to a person, and the receipt needs a real email address.

![Sam signs in at Clerk, which checks the email address. With the pass of Clerk, Sam asks the API, and the API checks if the pass is real. Sam can also sign in as staff, such as Carla or Adam, and is still Sam. The API shows only the orders and the log of Sam. The shop of Eve, another visitor, is not visible.](images/signin.png)

| Step | What happens |
| --- | --- |
| 1 | Sam signs in with Google, Apple, Microsoft, or a code by email. Clerk does this, so the shop never sees a password |
| 2 | Clerk gives the browser a pass, called a session token. The browser shows it with every request, and the API checks its signature |
| 3 | On the staff page, Sam chooses a role. The password is already filled in, because this is a demo |

## Who calls whom

This is a UML sequence diagram. The next chapters use the same kind of picture.

**How to read it:** time goes from top to bottom. Each box at the top is a person, a program or a company. An arrow goes from the one who calls to the one who is called. A gray dashed arrow back is the answer. A purple dashed arrow is a message or an event: nobody waits for an answer.

![UML sequence diagram, Sam signs in. Sign in: 1, Sam to Clerk: signs in; 2, Clerk to Website: the pass. Use the shop: 3, Sam to Website: opens "Your orders"; 4, Website to API: request + pass; 5, API to Clerk: public keys?; 6, Clerk to API: the keys; 7, API to API database: orders of Sam?; 8, API database to API: the orders; 9, API to Website: only the orders of Sam.](images/seq-signin.png)

The API asks Clerk for its public keys only now and then, and not for every request.

## A shop for each visitor

Everybody uses the same sample staff. If all visitors shared one shop, Eve could open the page as Carla and see the orders of Sam.

So every visitor has a **private shop**. The staff that Sam opens work only for Sam. They see Sam's orders, refunds, complaints and log lines, and nothing else. The API takes the owner from the checked pass, and never from the page. An automatic test tries every address of the API as another visitor, and must find nothing.

## Two logins that are easy to mix up

| Login | What it is for |
| --- | --- |
| Clerk, with your own email address | Opens your private shop |
| PayPal sandbox, with the test buyer that the page shows | Pays in the PayPal window. A real PayPal account does not work there, and the test buyer does not work at the real PayPal |

## To remember

- **If it is your shop:** Your customer signs in to your shop. PayPal has its own login, and your shop never sees that password.
- **If you build it:** Take the person from the checked sign-in, and never from a number that the page sends.

## Read more

[Account and emails](../02-scenarios/sc-019-account-and-emails.md) and [Roles and order work](../02-scenarios/sc-021-roles-and-order-work.md#3-how-staff-sign-in).

**Next page:** chapter 4, [Sam pays for a mug](04-sam-pays.md).
