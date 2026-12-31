# SC-012: Reports

Version 1.0 | January 2027 | Status: first version.

A bookkeeper checks that the shop and PayPal agree about the money, and sees the fees.

## The use case

> The bookkeeper of Maya asks: "Does our list match the money at PayPal?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| Compare two lists | showing only the list of PayPal | Only the difference shows a lost payment |
| "Waits for PayPal" as its own result | calling it an error | The list of PayPal can be three hours late |
| The report changes nothing | repairing by itself | A person should look first |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, Compare the shop with PayPal. Read both sides: 1, Carla to Website: "Compare"; 2, Website to API: the report; 3, API to API database: payments of the shop; 4, API database to API: our list; 5, API to PayPal: 30 days, first seller; 6, PayPal to API: payments and fees; 7, API to PayPal: 30 days, second seller; 8, PayPal to API: payments and fees. Compare: 9, API to Website: totals and differences; 10, Website to Carla: what needs a look.](../story/images/seq-report.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | The totals for each currency, and first the payments that need a look |
| API | `Shop.GetReportAsync` compares both lists, line by line |
| PayPal part | `IListMoney` reads the last 30 days, and leaves out the payments of other visitors |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

The shop writes down each payment, and PayPal does the same. Both lists can differ, for example when the answer about a payment got lost. The shop then sends nothing, although the buyer paid. The report finds such a payment.

It also shows what the shop really keeps, because PayPal takes a fee from each payment.

## 2. Who uses it

A cashier or an administrator, on the staff page in the tab "Reports". Nobody else sees it.

## 3. The steps

1. The cashier clicks "Compare with PayPal".
2. The shop reads the payments of the last 30 days from both of its accounts at PayPal. PayPal allows at most 31 days in one request.
3. The shop compares each payment with its own record: the amount, the currency, and the money that went back.
4. The page shows the totals for each currency, then the payments that need a look, and then the others.

| Step | Call |
| --- | --- |
| Read the payments, the refunds and the fees | `GET /v1/reporting/transactions` |

The report changes nothing, and the shop does not save it.

## 4. The results

| On the page | Meaning | What to do |
| --- | --- | --- |
| Fits | Both sides have the same amounts | Nothing |
| Waits for PayPal | It is too new for the list of PayPal, or PayPal still checks the payment | Compare again later |
| Amounts differ | For example, money went back and the shop has not heard it | Open the order, and reload it |
| Not at PayPal | Only the shop has it | Look for it at PayPal |
| Not in this shop | Only PayPal has it | Look for the lost order |

The online shop and the shop on a developer's computer use the same accounts at PayPal. So a payment in one of them is "Not in this shop" in the other. This is no mistake.

## 5. The list of PayPal is late

A new payment is not in the list at once. PayPal says that this can take three hours. Its answer tells until when the list is complete (`last_refreshed_datetime`), and the page shows this time.

A missing payment is a problem only when it is older than this time. Otherwise it waits. The shop remembers for this when the money of an order last moved.

For an invoice, PayPal tells only the day of the payment, without a time. So the shop waits two days before it says that such a payment is missing.

## 6. What the shop reads from the list

| Code | Meaning | In the report |
| --- | --- | --- |
| `T00..` with a positive amount | A payment | Yes, with its fee |
| `T11..`, `T12..` | Money that went back: a refund, or a lost dispute | Yes |
| `T1105`, `T1108` to `T1111` | Money that PayPal holds or releases, for example during a dispute | No, it did not go back |
| `T02..` | Changed into another currency | No |
| `T21..` | A reserve | No |

PayPal keeps its fee when the money goes back.

While PayPal checks a payment, its list already calls it finished (`S`). So the shop does not trust the list alone. When its own record says that the payment waits, the report says so too.

## 7. Only your own money

All visitors share the accounts at PayPal, and another project uses one of them too. The list has the payments of everybody.

The shop keeps only the lines that carry the number of the visitor, or that belong to one of their payments. It removes the others before it writes the answer into the log. So nobody sees them on the page, and nobody sees them in "What was sent and received".

## 8. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-012-01 | A paid order, also in the list of PayPal | A cashier compares | It fits, and the fee is shown |
| TC-012-02 | A refund that only the shop knows | A cashier compares | The amounts differ, until PayPal has it too |
| TC-012-03 | A dispute | PayPal holds the money, and later the buyer wins | Held money changes nothing. The lost dispute does |
| TC-012-04 | A paid order that PayPal does not have | The list ends before the payment, or after it | It waits, or it is only in the shop |
| TC-012-05 | A payment that the shop does not know | A cashier compares | It is found, with its refund. A denied payment is not shown |
| TC-012-06 | A list with several pages, from both accounts | A cashier compares | Every page counts |
| TC-012-07 | Two visitors, a buyer, and staff who pack or ship | They ask for the report | Each visitor gets only their own money, also in the log. The others are refused |
| TC-012-08 | Payments in dollars and euros | The page shows the totals | The currencies stay apart |
| TC-012-09 | A payment that PayPal still checks | A cashier compares | It waits, although the list calls it finished |
| TC-012-10 | An invoice, paid with PayPal and partly in cash | A cashier compares | The cash is not in the report. The rest waits two days before it is missing |

## 9. What it does not do

- It does not show [payouts](sc-011-payouts.md). They are no payments of a buyer.
- It does not show the balance of the account, because all visitors share it.
- It has no file for a spreadsheet, and no other period than the last 30 days.
- It repairs nothing by itself. A person decides.

**Next page:** [SC-013 Marketplace](sc-013-marketplace.md).
