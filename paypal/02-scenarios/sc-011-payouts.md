# SC-011: Payouts

Version 1.0 | January 2027 | Status: first version.

A company pays the people who helped it, all with one request.

## The use case

> A company calls Noah: "I must pay many helpers at once."

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Two people for each payout | one click | Money leaves the company, as with a refund |
| One request for all helpers, with its own number | one request for each helper | PayPal refuses the same number a second time, so nobody is paid twice |
| Show the state of each helper | one state for all | One can have the money, while another has no account yet |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

Carla and Adam use the website, which is left out to keep the picture small. The check of each webhook is left out here. It is on the page [Webhooks](sc-006-webhooks.md).

![UML sequence diagram, Pay several people. Prepare: 1, Carla to API: amounts + helpers; 2, API to API database: payout is prepared. Approve: 3, Adam to API: approve; 4, API to API database: another person? Yes; 5, API to PayPal: one request for all; 6, PayPal to API: payout number; 7, API to API database: saves the number. PayPal works: 8, PayPal to Helpers: the money; 9, PayPal to API: webhook: result; 10, API to PayPal: read the payout; 11, PayPal to API: result per helper; 12, API to API database: saves the results.](../story/images/seq-payout.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The tab "Payouts" on the staff page |
| API | `Shop.PreparePayoutAsync`, `ApprovePayoutAsync` and `TakeBackAsync` |
| PayPal part | `IPayPeople`. When PayPal knows the number already, it finds the first payout |
| Database | The payout with its helpers, who prepared it, and who approved it |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

In the other scenarios, money comes in. Here it goes out, to people who bought nothing. The page shows how this works, and how a company keeps it safe.

It is not the same as [referenced payouts](sc-017-referenced-payouts.md), where a platform passes on the money of a sale to a seller.

## 2. Who gets money

| Helper | Address | What happens |
| --- | --- | --- |
| Ana Cruz | The test buyer of the sandbox | She has a PayPal account, so she gets the money |
| Ben Reyes | `ben.reyes@example.com` | He has no account, so the money waits for him |

Both are made up. Nobody can type another address, because the demo could then send money to anybody. Each helper gets at most $20.00.

The money comes from the test seller in the United States. The one in the Philippines has pesos but no dollars, and PayPal refused it with `INSUFFICIENT_FUNDS`.

## 3. The steps

1. A cashier or an administrator prepares the payout on the staff page, in the tab "Payouts". No money moves.
2. Another administrator approves or refuses it. Nobody can approve their own payout, as with a [refund](sc-021-roles-and-order-work.md).
3. The shop sends one request with all the helpers.
4. PayPal answers at once, but works on it for about half a minute.
5. The shop learns the result of each helper from a [webhook](sc-006-webhooks.md), or when somebody asks PayPal again.
6. Money that nobody claimed can be taken back. One person is enough for this, because no money leaves.

| Step | Call |
| --- | --- |
| Send the money | `POST /v1/payments/payouts` |
| Read the payout, and each helper | `GET /v1/payments/payouts/{id}` |
| Take unclaimed money back | `POST /v1/payments/payouts-item/{id}/cancel` |

## 4. The states of a helper

| In the shop | At PayPal | Meaning |
| --- | --- | --- |
| On its way | `PENDING` | PayPal has not finished |
| Paid | `SUCCESS` | The helper has the money |
| Waits for an account | `UNCLAIMED` | The helper has 30 days to open an account. Then the money comes back by itself |
| PayPal checks it | `ONHOLD` | PayPal looks at the payment first |
| Came back | `RETURNED`, `REFUNDED`, `REVERSED` | The company has the money again |
| Not paid | `FAILED`, `BLOCKED`, or a payout that PayPal denied | No money moved |

One payout can end in different states. So "PayPal is finished" does not mean that everybody has the money.

PayPal takes a fee for each helper. It was $0.25 in the sandbox.

## 5. Nobody is paid twice

The shop gives each payout its own number, the `sender_batch_id`. PayPal refuses the same number a second time, and its error names the first payout.

So when the answer gets lost, the administrator sends it again. The shop then finds the first payout, and goes on with it. From the address in the error, the shop uses only the path. So an answer can never send the access token to another server.

PayPal remembers a number for 30 days. After 25 days, the shop does not send an old payout again.

## 6. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-011-01 | A prepared payout | An administrator approves it | One request pays both. Ana is paid, and the money of Ben waits |
| TC-011-02 | A prepared payout | The same person, or a cashier, approves it | The shop refuses it, and no money moves. A refused payout cannot be approved |
| TC-011-03 | Nothing | Somebody asks for an unknown helper, the same helper twice, or a wrong amount | The shop refuses it |
| TC-011-04 | An approved payout | The answer gets lost, or an administrator clicks many times | Everybody is paid once |
| TC-011-05 | The answer got lost 26 days ago | An administrator sends it again | The shop refuses it |
| TC-011-06 | The seller has no money, or PayPal denies the payout later | An administrator approves it | It fails, and the page says so |
| TC-011-07 | A finished payout | A cashier takes money back | It works for unclaimed money only, and once |
| TC-011-08 | PayPal is finished | A webhook comes | The payout has the new states, but only when PayPal confirms them |
| TC-011-09 | Two visitors, and a buyer | One looks at or changes the payout of the other | It does not exist for them |

## 7. What it does not do

- It does not pay a phone number, a PayPal number or a Venmo account. PayPal can do this.
- It does not pay from a list in a file.
- It sends no email of its own. In real life, PayPal writes to each helper.
- It does not show the balance of the company.

**Next page:** [SC-012 Reports](sc-012-reports.md).
