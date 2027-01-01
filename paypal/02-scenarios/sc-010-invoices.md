# SC-010: Invoices

Version 1.0 | January 2027 | Status: first version.

A freelancer has no shop. They send a bill, and the customer pays it on a page of PayPal.

## The use case

> A freelancer calls Noah: "I have no shop. I send bills."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal writes and sends the invoice, and has the page to pay | my own page for bills | The freelancer needs no website |
| The shop chooses the number before it asks PayPal | letting PayPal choose it | PayPal makes a second invoice when the same request comes twice. It refuses a number that it knows |
| A fixed, made-up customer | a free field for the email address | A public demo must not send bills to real people |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The check of each webhook is left out here. It is on the page [Webhooks](sc-006-webhooks.md).

![UML sequence diagram, Send a bill. Create and send: 1, Freelancer to Website: work and hours; 2, Website to API: new invoice; 3, API to API database: saves it + number; 4, API to PayPal: create the draft; 5, PayPal to API: the draft; 6, API to PayPal: send it; 7, PayPal to API: sent; 8, API to PayPal: read the invoice; 9, PayPal to API: state and link; 10, API to Website: sent. The customer pays: 11, PayPal to Customer: the invoice; 12, Customer to PayPal: opens it and pays; 13, PayPal to API: webhook: paid; 14, API to PayPal: read the invoice; 15, PayPal to API: PAID; 16, API to API database: saves it.](../story/images/seq-invoice.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | A small form, and the buttons to send, remind, cancel, and write down cash |
| API | `Shop.CreateInvoiceAsync` and one method for each button |
| PayPal part | `ISendInvoices`. When PayPal knows the number already, it finds that invoice and goes on with it |
| Database | The invoice with its number, and who made it |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The page shows how to get paid without a checkout. PayPal writes the invoice, sends it, and has the page where the customer pays.

The visitor is the freelancer here, and also plays the customer. There are no staff, because a freelancer works alone.

## 2. The invoice

| Field | Value |
| --- | --- |
| Work | Logo design for $40.00 an hour, or text for a website for $25.00 an hour |
| Hours | 1 to 10 |
| Customer | John Doe, `john.doe@example.com`. Always the same, and made up |
| To be paid | In 10 days |
| In parts | Only when the freelancer allows it, from $20.00 |

The visitor cannot type another customer. With a free field, the demo could send bills to real people.

## 3. The steps

1. The backend creates a draft, and sends it.
2. PayPal answers with the address of a page. In real life, it also sends an email with this address.
3. The customer opens the page and pays.
4. The shop learns about it from a [webhook](sc-006-webhooks.md), or when somebody asks PayPal again.

| Step | Call |
| --- | --- |
| Create the draft | `POST /v2/invoicing/invoices` |
| Send it | `POST /v2/invoicing/invoices/{id}/send` |
| Read it, and its payments | `GET /v2/invoicing/invoices/{id}` |
| Remind the customer | `POST /v2/invoicing/invoices/{id}/remind` |
| Cancel it | `POST /v2/invoicing/invoices/{id}/cancel` |
| Write down cash | `POST /v2/invoicing/invoices/{id}/payments` |
| Get a QR code | `POST /v2/invoicing/invoices/{id}/generate-qr-code` |

## 4. What a second click must not do

For an order, the same `PayPal-Request-Id` gives the same answer. For invoices, PayPal ignored it in the sandbox, and created a second invoice. So the shop has other rules:

- **Create.** The shop chooses the number of the invoice before it asks PayPal. PayPal refuses a number that it knows, with `DUPLICATE_INVOICE_NUMBER`. Then the shop searches for this number, and goes on with the invoice that it finds.
- **Send and cancel.** The shop reads the invoice first. PayPal also refuses to do it twice.
- **Cash.** PayPal refuses more than the open amount. We did not test if it stops a second, equal record, so the shop checks this itself. The page sends the open amount that it showed. When the amount at PayPal is another one, the shop records nothing.

## 5. What PayPal does not allow

- An invoice without an email address cannot be sent: `MISSING_RECIPIENT_EMAIL`.
- An invoice that is partly paid cannot be cancelled: `CANNOT_CANCEL_PAID_INVOICE`. The button is not there then.
- A draft cannot be reminded about: `CANNOT_REMIND_INVOICE`.

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-010-01 | Nothing | The freelancer sends an invoice | PayPal has it as "Sent", with the right amount and customer |
| TC-010-02 | A sent invoice | PayPal says that it is paid | It is "Paid", but only when PayPal confirms it |
| TC-010-03 | An invoice that allows parts | The customer pays a part | It is "Partly paid", shows the rest, and cannot be cancelled |
| TC-010-04 | A sent invoice | The freelancer writes down cash twice, or the answer gets lost | The money is recorded once |
| TC-010-05 | A cancelled or paid invoice | The freelancer reminds, cancels or records cash | The shop refuses it |
| TC-010-06 | A sent invoice | The freelancer asks for the QR code | The picture opens the page where the customer pays |
| TC-010-07 | Two visitors, and a staff member | One opens or changes the invoice of the other | It does not exist for them |
| TC-010-08 | The answer of PayPal got lost, or sending failed | The freelancer tries again | There is one invoice, and it is sent once |

## 7. What it does not do

- It does not give the money of an invoice back.
- It has no templates, taxes, discounts, tips or repeating invoices. PayPal has them.
- It does not show the invoice as a PDF. The page of PayPal has a link for this.
- The number of an invoice has a random part, and does not count 1, 2, 3. All visitors use the same account at PayPal.

**Next page:** [SC-011 Payouts](sc-011-payouts.md).
