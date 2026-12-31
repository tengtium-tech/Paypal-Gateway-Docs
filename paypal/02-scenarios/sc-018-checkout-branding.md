# SC-018: checkout branding

Version 1.0 | January 2027 | Status: first version.

A shop decides what the buyer sees in the PayPal window: its name, the question about the address and the words on the button.

## The use case

> Maya looks at the PayPal window: "I want my own shop name there."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Send the settings with each order | saving them once at PayPal | This is the way for new projects, and Orders v2 cannot use a saved profile |
| Show the old way beside it | leaving it out | A programmer with an older project meets it |
| A last look in the shop, when the button says "Continue" | taking the money at once | The buyer was promised one more step |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

This is the choice "Continue". With "Pay now", steps 9 and 10 are missing.

![UML sequence diagram, The shop in the PayPal window. With each order: 1, Maya to Website: name and button; 2, Sam to Website: clicks PayPal; 3, Website to API: T-shirt + settings; 4, API to PayPal: order + settings; 5, PayPal to API: order number; 6, API to Website: order number; 7, Sam to PayPal: agrees; 8, PayPal to Website: Sam agreed; 9, Website to Sam: last look; 10, Sam to Website: confirms; 11, Website to API: take the money; 12, API to PayPal: capture; 13, PayPal to API: COMPLETED; 14, API to Website: paid. Or as a profile: 15, Maya to Website: save as a profile; 16, Website to API: the settings; 17, API to PayPal: save the profile; 18, PayPal to API: profile number; 19, API to Website: profile number.](../story/images/seq-brand.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The settings with a preview, and the page for the last look |
| API | Checks the settings, and creates a normal order with them |
| PayPal part | Writes them into the order, or saves them as a profile with `SaveProfileAsync` |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The demo shows two ways to do the same thing, so that an older project can be compared with a new one.

| Way | How it works | Use it for |
| --- | --- | --- |
| With each order | The settings are in `experience_context` of the order | New projects |
| Web experience profile | The settings are saved once at PayPal, under a number | Older projects that already have profiles |

## 2. The settings

| Setting | With each order | Web experience profile |
| --- | --- | --- |
| Name of the shop | `brand_name` | `presentation.brand_name` |
| Address | `shipping_preference`: `GET_FROM_FILE` or `NO_SHIPPING` | `input_fields.no_shipping`: 0 or 1 |
| Button | `user_action`: `PAY_NOW` or `CONTINUE` | `flow_config.user_action`: `commit`, or left out for "Continue" |

The website must say it too: the button of PayPal's library has the setting `commit`, and this one decides the words in the window. With `false`, the window says "Review Order" in place of "Pay".

## 3. The steps

1. The seller changes the settings and sees a preview.
2. **With each order:** the backend creates an order for one T-shirt with the settings, and the buyer agrees in the PayPal window. It is a normal order of the shop, which staff can pack, ship and refund.
   - With "Pay now", the money is taken at once.
   - With "Continue", the buyer sees the order in the shop again. The money is taken when they confirm it there.
3. **As a profile:** the backend saves the settings with `POST /v1/payment-experience/web-profiles`, and shows the number of the profile. PayPal deletes it after three hours, because the demo marks it as temporary.

A profile does not change the orders of this demo. An order of Orders v2 has no field for the number of a profile. Only the old Payments v1 has one.

## 4. When something goes wrong

| When | What happens |
| --- | --- |
| The name of the shop is empty | The buttons cannot be clicked |
| PayPal refuses a setting | The page shows the reason, and nothing is saved |
| The buyer agrees with "Continue", and leaves before the last step | Nothing is charged. The order waits in the list, and can be paid from there while PayPal keeps the approval |

## 5. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-018-01 | Settings are chosen | An order is created | The request has exactly these settings |
| TC-018-02 | The address is set to "Do not ask" | The PayPal window opens | It does not ask where to ship |
| TC-018-03 | Settings are chosen | They are saved as a profile | The page shows the number of the profile |
| TC-018-04 | The name is empty or too long, or a choice is unknown | An order or a profile is asked for | It is refused, and PayPal is not asked |
| TC-018-05 | No settings are chosen | An order is created | PayPal shows its normal window |
| TC-018-06 | The button is set to "Continue" | The buyer agrees at PayPal | Nothing is charged until the buyer confirms in the shop |

## 6. What it does not do

- It does not change the colours of the PayPal window.
- It cannot promise that the buyer sees the name of the shop. PayPal accepts it, but the sandbox window of December 2026 did not show it to a buyer who was signed in.
- With "Do not ask", the order still goes to the packing. The demo does not ask for the address in another way.

**Next page:** [SC-019 Account and emails](sc-019-account-and-emails.md).
