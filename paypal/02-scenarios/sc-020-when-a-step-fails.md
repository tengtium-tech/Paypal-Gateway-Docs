# SC-020: when a step fails

Version 1.0 | January 2027 | Status: first version.

After a payment, several things must happen: the order is saved, the buyer gets an email, the parcel is packed and shipped. Each of them can fail. This scenario breaks a step on purpose and shows how the demo recovers.

## The use case

> Noah asks: "What if the email is down, just when somebody pays?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Save the order and its message together | sending the message after saving | There is never a paid order that nobody hears about |
| One queue for each step | one queue for all | When the email is down, the parcel still leaves |
| The money does not go through the broker | a message for everything | The buyer waits for this answer |

## How I built it

| Part | What it does |
| --- | --- |
| Website | The pages "Failed steps" and "Message broker" for the administrator |
| API | `SendMessages` gives the saved messages to the broker, and `ReceiveAnswers` writes down the results |
| Brokers | One small part for each of the four, behind the same interface |
| Worker | The steps for the email, the packing and the shipping. Each remembers the messages that it finished |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

- **The money is safe.** A broken email or shipping step never changes a payment.
- **Nothing is forgotten.** A step that could not run is done later, without a person who remembers it.
- **Nothing is done twice.** A repeated message does not ship a second parcel.

## 2. Who takes part

| Who | What they do |
| --- | --- |
| API | Takes the payment, saves the order and tells what happened |
| Message broker | RabbitMQ, Azure Service Bus, Amazon SNS or Google Pub/Sub. An administrator chooses which one. It keeps each message until its step is finished |
| Worker | A separate program with three steps: email, fulfillment and shipping |
| Buyer | Pays |
| Operations | Packs the order |
| Administrator | Breaks a step, repairs it and watches |

Nobody packs a real parcel, and the shipper is only pretended. The tracking number is made up, but it is really added to the order in the PayPal sandbox.

## 3. The steps

1. The API saves that it is about to take the money, together with the idempotency key.
2. The API captures the payment. The buyer waits for this answer, so it does not go through the broker.
3. The API saves the paid order and the message "Payment received" **in one transaction**.
4. The broker brings each step its own message. Each step has its own queue.
5. Email and fulfillment do their work. Fulfillment makes a packing task, and [operations staff](sc-021-roles-and-order-work.md) click "Packed". Then the shipping step makes the label. When shipping staff hand the parcel over, the API adds the tracking number at PayPal, and only then sends the message for the email.
6. The worker answers after each step. The page of staff shows it as waiting, done, failed or stopped.

![1: when the payment is complete, the API saves the order and a message in one step. 2: the message is sent until the broker accepts it. 3: the broker brings "payment received" to the email step and "packing needed" to the packing step. 4: when the order is packed, the shipping step gets "order packed". 5: each step answers "done, or failed" through the broker to the API. The email step uses Brevo.](../story/images/steps.png)

The same work as a sequence, first when all goes well, and then when the email service does not answer. The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, The work after the payment. Hand over the work: 1, API to API database: paid order + 2 messages; 2, API to Message broker: payment received; 3, API to Message broker: packing needed. Email step: 4, Message broker to Worker: payment received; 5, Worker to Clerk: which address?; 6, Clerk to Worker: email address; 7, Worker to Brevo: send the receipt; 8, Brevo to Worker: accepted; 9, Worker to Message broker: step done; 10, Message broker to API: step done. Packing step: 11, Message broker to Worker: packing needed; 12, Worker to Message broker: step done; 13, Message broker to API: step done.](../story/images/seq-steps.png)

![UML sequence diagram, When the email service is down. First try: 1, Message broker to Worker: payment received; 2, Worker to Worker database: saves the work; 3, Worker to Brevo: send the receipt; 4, Brevo to Worker: no answer. After 5 seconds: 5, Worker to Brevo: tries again; 6, Brevo to Worker: no answer. After 30 seconds: 7, Worker to Brevo: tries again; 8, Brevo to Worker: accepted; 9, Worker to Worker database: email is sent; 10, Worker to Message broker: step done.](../story/images/seq-retry.png)

## 4. The messages

| Message | When | Who acts on it |
| --- | --- | --- |
| Payment received | The capture is `COMPLETED` | Email |
| Packing needed | The capture is `COMPLETED` | Fulfillment |
| Payment waiting | The capture is `PENDING` | Email |
| Order packed | Operations staff clicked "Packed" | Shipping |
| Order cancelled | The buyer or operations cancelled the order | Email |
| Parcel shipped | PayPal has the tracking number, from the shipping step or typed by staff | Email |
| Refund sent | PayPal confirmed the refund | Email |
| Step switched | An administrator broke or repaired a step | All steps |
| Step done | A step is finished. Shipping adds the tracking number | API |
| Step failed | The last try of a step failed | API |

A message has its own number, the number of the order, the number of the Clerk user, and the amount where it matters. It has no name and no email address. The email step asks Clerk for the address.

### Breaking a step

- An administrator opens "Failed steps", and breaks or repairs a step there.
- An administrator opens "Message broker", and chooses which one gets the next messages of this private shop. Other visitors keep their own choice, and do not wait when this broker is away. A broker without its keys shows "Not set up".
- A step that is broken on purpose tries three more times, and shows as failed after about half a minute. A real problem, such as Brevo being away, is tried again for about seven hours.
- A step that is repaired before its last try finishes by itself. After that, "Try again" sends the same message once more.

### Where to see them

The dark panel beside every page shows what was sent and what came back. Its list "Show" chooses whose lines are visible:

| Choice | What it shows |
| --- | --- |
| All | Everything, newest first |
| PayPal | The calls of the backend to PayPal |
| All message brokers, or one of the four | Each message with its queue, and the answer of the worker. A message that no broker has taken yet says "Not sent yet" |
| Brevo | The email that the worker sent, and what Brevo answered |
| Clerk | The sign-in of the buyer, as the first line, and the question for their email address |
| Webhooks from PayPal | Each message of PayPal, and our answer |

A buyer sees only the lines of their own orders. Email addresses are hidden by the worker, before the report goes through the broker.

The backend checks a sign-in with the public keys of Clerk, and makes no call for it. So the line about it shows what is in the session token, once for each session. The token itself is hidden.

## 5. When something goes wrong

| What fails | What happens | What the buyer sees |
| --- | --- | --- |
| The API stops after PayPal took the money, but before the order was saved as paid | At the next start, the API asks PayPal about each unfinished payment, and saves the result | The payment shows a little later |
| The broker is down | The message waits in the database of the API. It leaves when the broker is back, or when an administrator chooses another one | The order is paid. The email and the parcel come later |
| The worker is down | The message waits at the broker | The same |
| Brevo does not answer | The email step tries again, and waits longer each time | The email comes later. The parcel does not wait for it |
| The same message arrives twice | The step sees its number, and does nothing | Nothing |
| A message fails every time | It is set aside with the failed messages, and the others go on | Nothing. Staff see the step as failed, and an administrator can try it again |
| The full amount is refunded before the parcel is shipped | The parcel is stopped | The order is refunded, and nothing is shipped |

An email can still arrive twice in one rare case: the worker stops after Brevo accepted the email, and starts again more than 30 minutes later. A payment or a refund cannot happen twice this way, because PayPal checks the idempotency key.

## 6. Test cases

Rules: BR-014 and BR-016 to BR-019, on the [rules page](../03-reference/04-rules.md).

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-020-01 | Everything works | The buyer pays, and staff pack the order | The email arrives, and the order at PayPal has a tracking number |
| TC-020-02 | The worker is stopped | The buyer pays, and the worker starts again | The order is paid at once, and the waiting steps finish later |
| TC-020-03 | RabbitMQ is stopped | The buyer pays, and RabbitMQ starts again | The order is paid at once, and the waiting steps finish later |
| TC-020-04 | Brevo is switched off in the demo | The buyer pays, and staff pack the order | The parcel is shipped, and the email waits |
| TC-020-05 | A message was handled | The same message arrives again | No second parcel exists |
| TC-020-06 | PayPal took the money, and the API stopped before saving it | The API starts again | The order is paid once, and its steps start |
| TC-020-07 | A step fails every time | The last try is over | The step shows as failed, and other orders go on |
| TC-020-08 | An order is paid, and not shipped yet | The full amount is refunded | Nothing is shipped |
| TC-020-09 | Another broker is chosen | The buyer pays, and staff pack the order | The email arrives, and the parcel is shipped, as with RabbitMQ |
| TC-020-10 | RabbitMQ is down, and messages wait | An administrator chooses another broker | The waiting messages take the new way. Other roles cannot choose, and a broker without its keys is refused |
| TC-020-11 | An order is paid | The log is opened | It shows the messages, their answers, and the calls to Clerk and Brevo. No email address and no key is in it. Another buyer sees nothing |
| TC-020-12 | The log has lines of several services | One is chosen | Only its lines are visible |
| TC-020-13 | One visitor has broken all three steps | Another visitor buys, packs and ships | Everything works for the other visitor |

## 7. What it does not do

- It does not send text messages. They need the phone number of the buyer, and can cost money. They would be one more step that listens to the same messages.
- It does not notice by itself that a waiting payment was completed. The order must be opened again, or a [webhook](sc-006-webhooks.md) tells the shop, which works only online.
- It does not change the broker by itself when one is down. An administrator does this.
- It does not check that the worker has the same keys as the API. When only the API has them, the messages wait at the broker until the worker has them too.
- The prototype has no broker, and shows a broken step as failed at once, without the tries before.

**Next page:** [SC-021 Roles and order work](sc-021-roles-and-order-work.md).
