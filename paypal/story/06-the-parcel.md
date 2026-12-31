# The parcel leaves, or Sam cancels

Version 1.0 | January 2027 | Status: first version.

*Chapter 6 of [the story](README.md): the parcel leaves the shop, or Sam changes their mind.*

> Maya asks: "What if the customer changes their mind?"

Olivia packs the mug. Sofia gives it to the shipper. Until that moment, Sam can still say: "I do not want it any more."

This is the whole flow of an order, when everything goes well:

| Step | What happens | Who does it | Chapter |
| --- | --- | --- | --- |
| 1 | The money is taken | The API and PayPal | [4](04-sam-pays.md) |
| 2 | The email goes out, and the packing is prepared | The worker, through the message broker | [5](05-one-payment-many-steps.md) |
| 3 | The mug is packed | Olivia | This one |
| 4 | The label is made | The worker, through the message broker | This one |
| 5 | The parcel is handed over, and PayPal gets the tracking number | Sofia and the API | This one |
| 6 | Sam gets an email that the parcel is on its way | The worker, through the message broker | This one |

Steps 3 to 6, with every call and every message:

![UML sequence diagram, Pack and send. Olivia packs: 1, Olivia, Sofia to Website: clicks "Packed"; 2, Website to API: order is packed; 3, API to Message broker: order packed; 4, Message broker to Worker: order packed; 5, Worker to Message broker: label + number; 6, Message broker to API: label + number. Sofia hands over: 7, Olivia, Sofia to Website: "Hand to shipper"; 8, Website to API: parcel leaves; 9, API to PayPal: tracking number; 10, PayPal to API: saved; 11, API to Message broker: parcel shipped; 12, Message broker to Worker: parcel shipped; 13, Worker to Sam: email, through Brevo.](images/seq-parcel.png)

## Where it can still be stopped

This picture shows the places of the order, and not the calls:

![A paid order goes to "to pack", where Olivia packs it. Then it goes to "to ship", where Sofia hands it over, and then it is on its way, with the tracking number at PayPal. From "to pack" and "to ship", Sam or Olivia can cancel. When the address is not found, the parcel comes back, and Olivia cancels the order. After cancelling, all the money goes back.](images/parcel.png)

| Who stops it | When | How the money goes back |
| --- | --- | --- |
| Sam | Before the parcel leaves | At once. Nothing has left the shop, and the money returns to the person who paid |
| Olivia, because nothing is in stock or there is no shipper | Before the parcel leaves | After an administrator agreed |
| Olivia, because the address was not found | After the parcel came back | After an administrator agreed |

**What if Sam cancels in the same second in which Sofia clicks?** The database lets only one of the two win. Sam never gets both the mug and the money, and never neither of them.

When the parcel leaves, PayPal gets the tracking number. This is not only nice for Sam. It is the proof that the shop needs in [chapter 8](08-something-goes-wrong.md).

The shipper is only pretended. No parcel is sent.

## Take the money only when the parcel leaves

With "Charge later", the shop first only **reserves** the money, for up to 29 days. The click of Sofia takes it. If Sam cancels before, nothing was charged, so nothing has to go back. An order can also leave in two parcels, and each one takes only its own part.

## To remember

- **If it is your shop:** Before the parcel leaves, cancelling is simple. Charge when you ship, if you often cancel.
- **If you build it:** Let the database decide when two people click at the same time. Give PayPal the tracking number.

## Read more

[Roles and order work](../02-scenarios/sc-021-roles-and-order-work.md#4-the-steps) and [Hold the money and charge later](../02-scenarios/sc-002-charge-later.md).

**Next page:** chapter 7, [The money goes back](07-the-money-goes-back.md).
