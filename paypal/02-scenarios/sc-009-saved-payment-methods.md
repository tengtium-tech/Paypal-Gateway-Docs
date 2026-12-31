# SC-009: Saved payment methods

Version 1.0 | January 2027 | Status: first version.

A buyer comes back often. They save their PayPal account or a card once, and then pay with one click.

## The use case

> Maya is happy: "My customers come back. Can they pay with one click?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| PayPal keeps the card, and the shop keeps a token | saving the card number | A token works only for this seller, and only with its secret |
| The box "save my card" is not ticked | saving it without asking | The buyer decides |
| Two calls to pay | the one call that PayPal also allows | The shop knows the order before money moves |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

A card is saved in another way, together with a payment. See the steps below.

![UML sequence diagram, Save it, then pay with one click. Save the account: 1, Sam to Website: "Save my PayPal"; 2, Website to API: save it; 3, API to PayPal: create setup token; 4, PayPal to API: link to agree; 5, API to Website: link to agree; 6, Sam to PayPal: agrees; 7, PayPal to Website: back to the shop; 8, Website to API: Sam is back; 9, API to PayPal: create payment token; 10, PayPal to API: token and label; 11, API to API database: keeps the token. Pay with one click: 12, Sam to Website: clicks once; 13, Website to API: mug, saved method; 14, API to PayPal: create order; 15, PayPal to API: order number; 16, API to Website: the order; 17, Website to API: take the money; 18, API to API database: which token?; 19, API database to API: the token; 20, API to PayPal: capture, with token; 21, PayPal to API: COMPLETED; 22, API to Website: paid.](../story/images/seq-saved.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The page "Saved methods", and a box to tick on the page "Cards" |
| API | `Shop.StartSavingAsync`, `FinishSavingAsync` and `RemoveSavedMethodAsync` |
| PayPal part | `ISaveMethods` talks to the vault of PayPal |
| Database | The token, and a label such as "Visa ending 1881". The token never goes to the browser |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The page shows how a shop can charge a buyer again without keeping a card number. PayPal keeps the card or the account. The shop gets a token, which works only for this seller.

## 2. Two ways to save

| What | When | Seller |
| --- | --- | --- |
| PayPal account | Without a purchase, on the page "Saved methods" | Philippines |
| Card | While paying, with a box to tick on the page "Cards" | United States |

The box is not ticked at the start. The buyer decides.

## 3. The steps

**Save a PayPal account**

1. The backend asks for a setup token: `POST /v3/vault/setup-tokens`. PayPal answers with a link.
2. The buyer leaves the shop, agrees at PayPal, and comes back.
3. The backend exchanges the setup token for a payment token: `POST /v3/vault/payment-tokens`. Without the agreement of the buyer, PayPal refuses this.

**Save a card**

1. The order gets `payment_source.card.attributes.vault.store_in_vault` with the value `ON_SUCCESS`.
2. The buyer pays as always. When the payment works, PayPal's answer has the token.

**Pay with one click**

1. The backend creates a normal order.
2. It captures the order with `payment_source.paypal.vault_id` or `payment_source.card.vault_id`.

PayPal could do both in one call. But when that answer gets lost, the shop would not know the number of an order that is paid. With two calls, the order is saved before money moves.

## 4. What the shop keeps

- The token, and PayPal's number of the customer.
- A label, such as "Visa ending 1881" or the email address of the PayPal account.

The token never goes to the browser. The log shows "(hidden)" in its place, also in the messages of PayPal. A token works only together with the secret of the seller, but nobody needs to see it.

## 5. Remove

The buyer can remove a saved method in the shop: `DELETE /v3/vault/payment-tokens/{id}`. They can also do it on the website of PayPal. Then the event `VAULT.PAYMENT-TOKEN.DELETED` tells the shop, and the shop asks PayPal if the token is really gone.

Saving and charging a card worked in the sandbox without a special right. Removing it did not: the app at PayPal also needs the feature "Save payment methods". See [Sandbox setup](../03-reference/03-sandbox-setup.md). Without it, PayPal answers 403 `NOT_AUTHORIZED`, and the shop keeps the method in the list.

**A card can also disappear without an event.** On December 31, 2026, the sandbox saved the test card ending in 9038, and dropped it about 10 seconds later. Reading it then gave `TOKEN_NOT_FOUND`, and paying with it gave 403 `PERMISSION_DENIED`. The same card had worked in the morning. Three other test cards stayed, so use the one ending in 0004. The reason is not known.

The refusal of the payment does not say that the card is gone. So after a refused payment with a saved method, the shop asks PayPal if it still exists. If not, it leaves the list, and the buyer reads: "This card or account is no longer saved, and nothing was charged. Pay in another way, or save it again."

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-009-01 | Nothing is saved | The buyer agrees at PayPal | The account is in the list, and nothing was charged |
| TC-009-02 | The page of PayPal is open | The buyer cancels | Nothing is saved |
| TC-009-03 | A card payment with the box ticked | The payment works | The card is in the list once, without its number |
| TC-009-04 | A card payment without the box | The payment works | Nothing is saved |
| TC-009-05 | A saved method | The buyer pays with it | The order is paid without a window, by the right seller |
| TC-009-06 | A saved method | The buyer removes it | PayPal deletes it, and it cannot pay any more |
| TC-009-07 | A saved method | PayPal says that it was deleted | It leaves the list, but only when PayPal confirms it |
| TC-009-08 | Two visitors, and a staff member | One uses or removes the method of the other | It does not exist for them |
| TC-009-09 | The answer of a payment got lost | The shop looks again | The buyer paid once |
| TC-009-10 | PayPal dropped a saved method without a message | The buyer pays with it | Nothing is charged, the method leaves the list, and the message says so |

## 7. What it does not do

- It does not save a card without a purchase, or a PayPal account while paying.
- It does not charge a saved method while the buyer is away. [Subscriptions](sc-008-subscriptions.md) do this.
- A saved method works only with a normal payment, and not with "Charge later" or with delivery.

**Next page:** [SC-010 Invoices](sc-010-invoices.md).
