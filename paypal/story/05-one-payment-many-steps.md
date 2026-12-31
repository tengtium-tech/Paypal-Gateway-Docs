# One payment, many steps

Version 1.0 | January 2027 | Status: first version.

*Chapter 5 of [the story](README.md): one payment starts three pieces of work, and each can fail.*

> Maya asks: "What if the email does not work, just when somebody pays?"

Sam has paid. Now the receipt must go out, somebody must pack the mug, and a label is needed. Each of these can fail: the email service is down, or a program stops.

The money must not care. So the API does not call the others one after the other. It writes down what has to be done, and gives it to a message broker.

![UML sequence diagram, The work after the payment. Hand over the work: 1, API to API database: paid order + 2 messages; 2, API to Message broker: payment received; 3, API to Message broker: packing needed. Email step: 4, Message broker to Worker: payment received; 5, Worker to Clerk: which address?; 6, Clerk to Worker: email address; 7, Worker to Brevo: send the receipt; 8, Brevo to Worker: accepted; 9, Worker to Message broker: step done; 10, Message broker to API: step done. Packing step: 11, Message broker to Worker: packing needed; 12, Worker to Message broker: step done; 13, Message broker to API: step done.](images/seq-steps.png)

## Three promises

| Promise | How it is kept |
| --- | --- |
| Nothing is forgotten | The order and its message are saved together. There is never a paid order that nobody hears about |
| Nothing is done twice | Each step remembers the messages that it has finished. The same message again changes nothing |
| One problem stays one problem | Each step has its own queue. When the email is down, the parcel still leaves |

## When a task fails

The payment is already done, and nothing here can change it. Only the failed task is tried again:

1. The worker tries again by itself: after 5 seconds, then 30 seconds, and then with longer and longer breaks, for about seven hours.
2. The other tasks do not wait for it.
3. When every try has failed, the task is set aside, and the page "Failed steps" shows it.
4. An administrator repairs the problem and clicks "Try again". The task goes on, and Sam is not charged again.

This is what happens when the email service does not answer:

![UML sequence diagram, When the email service is down. First try: 1, Message broker to Worker: payment received; 2, Worker to Worker database: saves the work; 3, Worker to Brevo: send the receipt; 4, Brevo to Worker: no answer. After 5 seconds: 5, Worker to Brevo: tries again; 6, Brevo to Worker: no answer. After 30 seconds: 7, Worker to Brevo: tries again; 8, Brevo to Worker: accepted; 9, Worker to Worker database: email is sent; 10, Worker to Message broker: step done.](images/seq-retry.png)

The worker saves the work before it starts. So it goes on even when the worker itself stops in between.

## Try to break it

An administrator can break a step on purpose, on the page "Failed steps". Then buy something. The order is paid, the parcel can be packed, and only the email waits. Repair the step, and the email goes out by itself, or with "Try again".

## Four brokers

The demo can talk to RabbitMQ, Azure Service Bus, Amazon SNS and Google Pub/Sub. An administrator chooses one for the private shop. Online, only RabbitMQ is set up, and the page shows the others as "Not set up".

## To remember

- **If it is your shop:** A broken email does not lose a sale.
- **If you build it:** Save the order and its message together, and let another program do the slow work.

## Read more

[When a step fails](../02-scenarios/sc-020-when-a-step-fails.md) has all messages and every kind of failure.

**Next page:** chapter 6, [The parcel leaves, or Sam cancels](06-the-parcel.md).
