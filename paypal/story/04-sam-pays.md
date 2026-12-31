# Sam pays for a mug

Version 1.0 | January 2027 | Status: first version.

*Chapter 4 of [the story](README.md): Sam pays, and the money moves only once.*

> Noah asks: "When do I know that the money is really there?"

Sam clicks the PayPal button, a window opens, and Sam agrees. It feels like one step. For the shop, there are 15 steps, and the most important question is: when is an order really paid?

![UML sequence diagram, Sam pays for a mug. Create the order: 1, Sam to Website: clicks PayPal; 2, Website to API: one mug, no price; 3, API to PayPal: create order, $12.50; 4, PayPal to API: order number; 5, API to Website: order number. Sam agrees: 6, Website to PayPal: opens the window; 7, Sam to PayPal: agrees; 8, PayPal to Website: Sam agreed. Take the money: 9, Website to API: take the money; 10, API to API database: saves "I start now"; 11, API to PayPal: capture; 12, PayPal to API: COMPLETED; 13, API to API database: order paid + messages; 14, API to Website: paid; 15, Website to Sam: "Paid".](images/seq-pay.png)

| Step | What happens |
| --- | --- |
| 1, 2 | The website sends "one mug", and no price. Anybody can change what a browser sends, so the API uses its own price list |
| 3 to 5 | The API creates an order at PayPal, and gets its number. No money moves |
| 6 to 8 | Sam agrees in the PayPal window. **Still no money moves** |
| 9 to 11 | The API first saves that it starts now, and then asks PayPal to take the money. This is called a capture |
| 12 | PayPal answers `COMPLETED`. Only now is the order paid |
| 13 to 15 | The API saves the paid order together with the messages for the next steps, and Sam reads "Paid" |

## The browser is not believed

The website can say "Sam agreed". It can never say "Sam paid". Only the answer of PayPal to our API counts.

## Where is the message broker?

This is where PayPal starts, and the message broker has no part in it. Sam looks at the page and waits: did it work? So the API asks PayPal directly, and waits for the answer too.

| Moment | Who talks | Message broker |
| --- | --- | --- |
| Sam clicks, and agrees | The API, Sam and PayPal | No |
| The money is taken | The API and PayPal | No |
| The order is paid | The API saves the order and a message in its database | Not yet |
| About a second later | The API sends the message to the broker | **It starts here** |

The rule is simple: when somebody waits for the answer, ask directly. When nobody waits, send a message. So Sam can pay even when the broker is down, and only the email and the packing come later. [Chapter 5](05-one-payment-many-steps.md) goes on from here.

## When it does not go well

| What happens | What the shop does |
| --- | --- |
| Sam clicks twice | Both clicks carry the same number, so PayPal does the work once |
| Sam closes the window | Nothing is charged. Sam can try again |
| The answer of PayPal gets lost | The shop says "we do not know yet". It asks PayPal again, and never guesses |
| PayPal wants to look at the payment first | The order says "waiting", and not "paid" |
| The program stops in the middle | After the start, it asks PayPal about every unfinished payment |

## To remember

- **If it is your shop:** Send the goods when the order says "Paid", and not when the customer says so.
- **If you build it:** Create the order, let the buyer agree, then capture. Only `COMPLETED` from the capture counts.

## Read more

[Online store](../02-scenarios/sc-001-online-store.md) has every call and test case. [Payment states](../03-reference/01-payment-states.md) explains the words of PayPal.

**Next page:** chapter 5, [One payment, many steps](05-one-payment-many-steps.md).
