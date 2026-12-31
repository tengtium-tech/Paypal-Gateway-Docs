# Something goes wrong

Version 1.0 | January 2027 | Status: first version.

*Chapter 8 of [the story](README.md): a card is refused, a message is missing, and Sam complains.*

> Noah asks: "What can go wrong?"

So far, Sam was lucky. This chapter is about the bad days.

## The payment is refused

There is not enough money on the card, or the bank says no. Sam reads one simple sentence, and what to do next. The log shows the exact code of PayPal, because this demo is for learning.

For a stolen card, the shop says only "use another card". A thief should not learn why it failed. The page "Declines" plays eleven such problems, and you type no card.

## Something happens at PayPal, and nobody tells the shop

Sam pays and closes the browser. Or somebody gives money back on the website of PayPal. PayPal then calls the shop by itself. This message is called a **webhook**.

The address for these calls is open, because PayPal cannot sign in. So the shop does two things:

1. It asks PayPal: "Did you really send this?" A fake message is refused. A button on the page "Webhooks" sends one, so you can watch.
2. It does not believe what the message says about the money. It looks at the order at PayPal, and takes over what is true now.

![UML sequence diagram, PayPal calls the shop. Is it real?: 1, PayPal to API: "payment completed"; 2, API to API database: whose order is it?; 3, API database to API: the order of Sam; 4, API to PayPal: did you send this?; 5, PayPal to API: SUCCESS. What is true now?: 6, API to API database: saves the event; 7, API to PayPal: read the order; 8, PayPal to API: the order as it is now; 9, API to API database: updates the order; 10, API to PayPal: 200, thank you.](images/seq-webhook.png)

## Sam complains at PayPal

"My parcel never came." Sam does not tell the shop. Sam tells PayPal, and asks for the money back.

![UML sequence diagram, Sam complains at PayPal. Complaint: 1, Sam to PayPal: "It never came"; 2, PayPal to API: webhook: new dispute; 3, API to PayPal: read the dispute; 4, PayPal to API: possible answers; 5, API to API database: saves it, no refunds now. Answer: 6, Carla to API: sends the evidence; 7, API to PayPal: tracking number; 8, PayPal to API: accepted. Decision: 9, PayPal to API: webhook: decided; 10, API to PayPal: read the dispute; 11, PayPal to API: who won; 12, API to API database: saves the result.](images/seq-dispute.png)

The API checks each webhook as in the picture before. That check is left out here, to keep the picture small.

- **Evidence** moves no money, so Carla can send it alone. The tracking number is already there.
- **An offer** moves money, so Adam must agree.
- **While the complaint is open, the shop refuses every refund.** Otherwise Sam could get the money twice.

At the end PayPal decides. In the sandbox, an administrator can play PayPal and decide. This needs patience: in our test, it was possible about 29 minutes after the evidence.

## To remember

- **If it is your shop:** Keep the tracking number of every parcel. It is your proof when a customer complains.
- **If you build it:** Listen to webhooks, but check each one. Then read the order at PayPal again.

## Read more

[Declines and errors](../02-scenarios/sc-005-declines-and-errors.md), [Webhooks](../02-scenarios/sc-006-webhooks.md) and [Disputes](../02-scenarios/sc-007-disputes.md).

**Next page:** chapter 9, [The same mug, paid another way](09-other-ways-to-pay.md).
