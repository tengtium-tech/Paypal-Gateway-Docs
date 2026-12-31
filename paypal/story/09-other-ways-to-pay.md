# The same mug, paid another way

Version 1.0 | January 2027 | Status: first version.

*Chapter 9 of [the story](README.md): the same mug, paid in many other ways.*

> Maya asks: "My customers have no PayPal account. Do I lose them?"

Not everybody has a PayPal account. Sam has a card, a friend in Austria pays at the bank, and somebody wants to use Bitcoin. For the shop, it is always the same mug.

![Nine ways to pay on the left. The PayPal button, Pay Later, Charge later, and Bancontact and eps use the test seller in the Philippines. Cards, Venmo, Fastlane, Google Pay and crypto use the test seller in the United States. All of them become one kind of order, which remembers how it was paid. After that, the parcel, the refund, the email and the log are the same.](images/ways.png)

| Way to pay | What is special |
| --- | --- |
| [PayPal button](../02-scenarios/sc-001-online-store.md) | The buyer types no card and no address |
| [Pay Later](../02-scenarios/sc-003-pay-later.md) | The buyer pays in parts. The shop gets everything at once |
| [Charge later](../02-scenarios/sc-002-charge-later.md) | The money is only reserved until the parcel leaves |
| [Cards](../02-scenarios/sc-004-cards.md) | The shop never sees the card number. The bank can ask the buyer to confirm |
| [Venmo](../02-scenarios/sc-022-venmo.md) | Only in the United States. On a computer, the buyer scans a code |
| [Fastlane](../02-scenarios/sc-014-fastlane.md) | A guest types an email address and a code, and the card is already there |
| [Google Pay](../02-scenarios/sc-015-google-pay.md) | A card from the Google account |
| [Bancontact and eps](../02-scenarios/sc-023-local-payment-methods.md) | The buyer pays at their own bank, in euros |
| [Crypto](../02-scenarios/sc-027-crypto.md) | The buyer pays with digital money, and the shop gets dollars |

**Try them yourself.** Each page of the demo shows the test buyer or the test cards that fit. The [front page](../../README.md#how-to-pay-in-the-demo) has the list.

## When the buyer leaves the shop

Most ways work like the PayPal button. Bancontact, eps and crypto are different: the buyer goes to another page, and PayPal takes the money by itself. The shop sends no capture. It asks PayPal if the money is there, because anybody can type the address of the way back.

![UML sequence diagram, Pay at the bank. Create the order: 1, Sam to Website: Bancontact, name; 2, Website to API: one mug; 3, API to PayPal: create order in euros; 4, PayPal to API: link to the bank; 5, API to Website: link to the bank. At the bank: 6, Website to The bank: leaves the shop; 7, Sam to The bank: agrees; 8, The bank to PayPal: money for PayPal; 9, The bank to Website: back to the shop. Is it paid?: 10, Website to API: Sam is back; 11, API to PayPal: read the order; 12, PayPal to API: COMPLETED; 13, API to Website: paid.](images/seq-bank.png)

## More to know

**Why two sellers?** PayPal does not offer every way to every country. The seller in the Philippines may not take cards in the shop, and the one in the United States may. Each order remembers its seller, so a refund always goes the right way.

Buyers who come back have two more shortcuts: a [saved PayPal account or card](../02-scenarios/sc-009-saved-payment-methods.md), and [Log in with PayPal](../02-scenarios/sc-016-log-in-with-paypal.md). The shop can also change [its name and the button](../02-scenarios/sc-018-checkout-branding.md) in the PayPal window.

Apple Pay is not in the demo. A test card for it needs a test account of Apple, see decision DEC-041 on the page [Scope and decisions](../01-project/01-scope-and-decisions.md).

## To remember

- **If it is your shop:** Ask where your customers live, and how they pay there. Your own country decides too what PayPal offers you.
- **If you build it:** Make every way to pay end in the same kind of order. Then refunds and parcels are built only once.

**Next page:** chapter 10, [Other businesses](10-other-businesses.md).
