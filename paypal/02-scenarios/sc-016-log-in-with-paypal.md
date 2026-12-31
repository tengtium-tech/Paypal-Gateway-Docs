# SC-016: Log in with PayPal

Version 1.0 | January 2027 | Status: first version.

A shopper signs in to a shop with a PayPal account, instead of making a new password.

## The use case

> Maya hears it often: "Nobody wants to make a new password."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| The API exchanges the code of PayPal | doing it in the browser | This needs the secret key |
| A random number for each login | trusting every return | Only then does the answer belong to the login that this visitor started |
| Do not save the profile | keeping it for later | The demo needs only the name for the greeting |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Log in with PayPal. Start: 1, Sam to Website: clicks the button; 2, Website to API: start a login; 3, API to Website: login page + state; 4, Website to PayPal: goes to PayPal. At PayPal: 5, Sam to PayPal: logs in and agrees; 6, PayPal to Website: back, code + state. Who is it?: 7, Website to API: code + state; 8, API to PayPal: exchange the code; 9, PayPal to API: access token; 10, API to PayPal: read the profile; 11, PayPal to API: name and email; 12, API to Website: the profile; 13, Website to Sam: "Hello".](../story/images/seq-login.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The button "Log in with PayPal", and the greeting. It removes the code from the address |
| API | `PayPalLogin` starts the login, compares the random number, and asks for the profile |
| PayPal part | `ReadProfileAsync` reads the name and the email address |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The shop gets a name and an email address that PayPal has checked. No money is involved. This login is not the one that opens the demo: that one is [Clerk](sc-019-account-and-emails.md).

## 2. Who takes part

| Who | What they do |
| --- | --- |
| Shopper | Agrees on the page of PayPal to share a name and an email address |
| PayPal | Checks the login, and sends a code to the return address |
| Backend | Exchanges the code for an access token of the shopper, and reads the profile |

## 3. What must be true before

- Log in with PayPal is switched on for the app, with the exact return address. See [Sandbox setup](../03-reference/03-sandbox-setup.md#log-in-with-paypal).
- The visitor is signed in to the demo as a buyer.

## 4. The steps

1. The shopper clicks "Log in with PayPal".
2. The backend makes a random `state`, remembers for 15 minutes who started the login, and answers with the address of PayPal's login page. The browser goes there.
3. The shopper logs in at PayPal and agrees to share the name and the email address.
4. PayPal sends the shopper back with the `state` and a code that works once. The website removes both from the address.
5. The backend compares the `state`, and exchanges the code: `POST /v1/oauth2/token` with `grant_type=authorization_code`.
6. The backend reads the profile: `GET /v1/identity/oauth2/userinfo?schema=paypalv1.1`.
7. The shop greets the shopper by name.

## 5. When something goes wrong

| When | What happens |
| --- | --- |
| The shopper cancels at PayPal | The shop says so, and nobody is logged in |
| The answer does not belong to the login that was started | The backend refuses it. It compares the `state` value that it sent. This is also the answer after a restart of the backend, because it remembers the logins only in its memory |
| The code is old or was used before | The shopper is asked to log in again |

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-016-01 | The shopper is not logged in | They agree on the page of PayPal | The shop shows their name and email address |
| TC-016-02 | The login page of PayPal is open | The shopper cancels | Nobody is logged in |
| TC-016-03 | A login is finished | The log is opened | The code and the access token are hidden |
| TC-016-04 | A login was started | An answer with another `state` arrives | It is refused, and PayPal is not called |
| TC-016-05 | A login was started | The code is old or was used before | The shop asks for a new login |
| TC-016-06 | A staff member, or nobody, is signed in | They start a login | It is refused |

## 7. What it does not do

- It cannot take a payment.
- It does not ask for the postal address, although the app may ask for it.
- The profile is not saved. It disappears when the shopper logs out of the shop.

**Next page:** [SC-017 Referenced payouts](sc-017-referenced-payouts.md).
