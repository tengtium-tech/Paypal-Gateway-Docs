# SC-004: Pay with a card

Version 1.0 | January 2027 | Status: first version.

A buyer wants a T-shirt and has no PayPal account. They type the number of their card, and the shop never sees it.

## The use case

> Maya loses customers: "They have a card, and no PayPal account."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Fields that belong to PayPal | my own fields for the card number | The shop never sees the card, so it cannot lose it |
| The API checks the answer of the bank | trusting the page, or PayPal | In our sandbox, PayPal took the money although the buyer had skipped the check |
| A second seller, in the United States | only the one in the Philippines | PayPal does not offer card fields to a seller in the Philippines |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

The bank does not always ask. Then steps 8 and 9 are missing.

![UML sequence diagram, Pay with a card. Create the order: 1, Sam to Website: types the card; 2, Website to API: one mug; 3, API to PayPal: create order; 4, PayPal to API: order number; 5, API to Website: order number; 6, Website to PayPal: card, not to our API. The bank asks: 7, PayPal to The bank: is this really Sam?; 8, The bank to Sam: asks for a code; 9, Sam to The bank: types the code; 10, The bank to PayPal: yes; 11, PayPal to Website: card is ready. Take the money: 12, Website to API: take the money; 13, API to PayPal: read the order; 14, PayPal to API: answer of the bank; 15, API to PayPal: capture; 16, PayPal to API: COMPLETED; 17, API to Website: paid.](../story/images/seq-cards.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | Three fields from PayPal inside our page, and PayPal's own card form as the second way |
| API | `PayBy.Card` chooses the seller for the order, and the order remembers which check we asked for |
| PayPal part | `FinishAsync` reads the order again, and takes the money only when the answer of the bank fits |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

There are two ways, and the page shows both:

| | Card fields in the shop | PayPal's card form |
| --- | --- | --- |
| How it looks | Like the shop. Only the three fields for the card come from PayPal | PayPal decides. The form opens under a black button |
| What the buyer types | Card, name and postal code | Also the address, the phone number and the email address |
| Check by the bank | The shop chooses when, and reads the result | PayPal does it alone |
| Seller | Only in [some countries](https://developer.paypal.com/platforms/checkout/advanced). The Philippines is not one of them | Also in the Philippines |

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Buyer | Types the card, and confirms the payment at their bank when the bank asks |
| Frontend | Shows the fields of PayPal inside its own page |
| Backend | Creates the order with the right seller, checks the answer of the bank, and captures |
| PayPal | Gets the card number, asks the bank and moves the money |

## 3. What must be true before

- **Two sellers.** The seller in the United States gets the money of the card fields. The seller in the Philippines gets everything else. The [sandbox setup](../03-reference/03-sandbox-setup.md#the-second-seller-for-card-fields) says how to create the second one.
- **The order remembers how it was paid.** Refunds, tracking and every other call then use the keys of the same seller. Another seller cannot even read the order.
- **Each page has one seller.** The script of PayPal keeps the first seller that it gets, until the page loads again. With two sellers on one page, PayPal refused a good card. So the way in and out of "Cards", and the change between the two ways, load the page again.

## 4. The steps

1. The buyer opens "Cards" and types the card into the fields. Each field is a small page of PayPal inside our page, so our code cannot read it.
2. The backend creates the order with the seller for cards. It also says when the bank must confirm the buyer.
3. The fields send the card straight to PayPal.
4. The bank can open its own page over the shop, for example to ask for a code. This check is called 3D Secure.
5. The backend reads the order and checks the answer of the bank, as in the next section.
6. The backend captures the order, and the page shows it as paid.

With PayPal's card form, the buyer clicks the black button and fills in the form. The rest is as in [SC-001](sc-001-online-store.md).

## 5. The check by the bank

The page has two choices: always ask the bank (`SCA_ALWAYS`), or only when a rule requires it (`SCA_WHEN_REQUIRED`). PayPal then writes [the result](https://developer.paypal.com/docs/checkout/advanced/customize/3d-secure/response-parameters) into the order.

| Result in the order | What the backend does |
| --- | --- |
| `liability_shift` is `POSSIBLE` or `YES`: the bank takes the risk of a stolen card | Captures |
| `liability_shift` is `NO`, and `enrollment_status` is `N`, `U` or `B`: this card has no such check, or it was not available | Captures. The shop keeps the risk |
| `liability_shift` is `NO` or `UNKNOWN` in any other case: the buyer failed the check | Refuses |
| No result, the order is `APPROVED`, and we asked for "only when a rule requires it": the bank was not needed | Captures |
| No result, the order is `APPROVED`, and we asked for "always": somebody weakened the choice in the browser | Refuses |
| No result, and the order is still `CREATED`: the buyer never finished the check | Refuses |

**PayPal does not do this for the shop.** In our sandbox, PayPal took the money although the buyer had skipped the page of the bank. Only the check in our backend stops it. A check in the browser is not enough, because anybody can change what a browser does.

**The choice that we send is only a wish.** When the browser sends the card, it can name a weaker choice, and PayPal then uses that one. For this, it needs only the client ID, which is public. PayPal does not tell us that this happened. So our order remembers what we asked for, and after "always" there must be an answer of the bank. A browser cannot take the money itself: PayPal refuses this with 403.

In this demo, the visitor chooses between "always" and "only when a rule requires it", to see the difference. In a real shop, only the backend should choose.

## 6. When something goes wrong

| When | What happens |
| --- | --- |
| A field is empty or wrong | The page says so, and no order is created |
| The buyer closes the page of the bank | The page says that nothing was charged |
| The check by the bank breaks off, although the card is good. This happened once | The page says that the payment did not finish and that nothing was charged. A second try worked |
| The bank does not confirm the buyer | The backend answers with 422 and `CARD_NOT_CONFIRMED`. Nothing is charged |
| The bank declines the money | PayPal answers with 201, and the capture inside is `DECLINED`. The page says that nothing was charged, and asks for another card |
| The answer of PayPal gets lost | The backend asks PayPal about the order. The card is not charged twice |
| The seller for cards has no keys | The page says so, and PayPal's card form still works |

## 7. Test cards

The page "Cards" and the card step of Fastlane show the numbers that fit, each with a "Copy" button.

Use any date in the future and any three digits as the security code. All of these are [published by PayPal](https://developer.paypal.com/docs/checkout/advanced/customize/3d-secure/test) for its sandbox.

| Number | What the bank does |
| --- | --- |
| 4868 7191 9682 9038 | Confirms without asking |
| 4868 7191 6610 1368 | Asks for a code, which is 1234 |
| 4868 7191 5813 0060 | Does not confirm |
| 4868 7194 8865 1967 | The check is not available |
| 4012 8888 8888 1881 | Has no check. Works with "Only when a rule requires it" and in PayPal's card form |

For a declined card, use the last number with the name `CCREJECT-REFUSED` and "Only when a rule requires it".

To save a card, use 4005 5192 0000 0004 with "Only when a rule requires it". PayPal drops the number ending in 9038 again, see [SC-009](sc-009-saved-payment-methods.md#5-remove).

The number 4012 0000 3333 0026 is also published, but PayPal always refused it for our seller, with `PAYER_CANNOT_PAY`.

## 8. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-004-01 | The card fields | An order is created | It belongs to the seller for cards, and has the chosen check |
| TC-004-02 | Each result of section 5 | The order is captured | The money is taken only when the table says so |
| TC-004-03 | A card that the bank declines | The order is captured | The order is not paid |
| TC-004-04 | The website asks for its settings | The backend answers | It gets both client IDs, and no secret |
| TC-004-05 | An order paid by card | It is refunded | The call uses the seller of the order |
| TC-004-06 | The buyer skipped the page of the bank | The browser asks for the capture anyway | The backend refuses |
| TC-004-07 | The answer to the capture got lost | The buyer tries again | The card is charged once |
| TC-004-08 | PayPal's card form | The buyer fills it in | The order is paid, with the seller in the Philippines |
| TC-004-09 | A paid card order | Staff pack and ship it | PayPal gets the tracking number |
| TC-004-10 | The page of the bank is open | The buyer closes it | Nothing is charged |
| TC-004-11 | The shop asked for "always" | A changed browser sends the card with the weaker choice | The backend refuses, although PayPal approved the order |

## 9. What it does not do

- It saves the card only when the buyer ticks a box. See [SC-009 Saved payment methods](sc-009-saved-payment-methods.md).
- It does not reserve the money of a card and charge it later. [SC-002](sc-002-charge-later.md) does this with PayPal.
- It does not compare the address with the one that the bank knows.

**Next page:** [SC-005 Declines and errors](sc-005-declines-and-errors.md).
