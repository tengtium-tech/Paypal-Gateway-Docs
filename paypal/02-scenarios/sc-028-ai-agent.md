# SC-028: AI agent

Version 1.0 | January 2027 | Status: first version.

The visitor writes one sentence, an assistant prepares an invoice, and the visitor decides if it is sent.

## The use case

> The freelancer calls again: "I do not want to fill in a form. Can it write the bill for me?"

This page shows the PayPal feature for it, why I designed it this way, and how I built it.

## How I designed it

| I chose | Instead of | Because |
| --- | --- | --- |
| The model fills in three values, and nothing else | giving it the tools of PayPal | A clever text could make it send money |
| Only a draft, and a person approves it | sending it at once | A language model can be wrong |
| The shop adds the price and the customer | taking them from the text | Nobody can use the demo to bill a real person |

## Who calls whom

The picture is read from top to bottom. A gray dashed arrow is an answer, and a purple one is a message or an event.

![UML sequence diagram, An assistant writes the bill. Understand the text: 1, Freelancer to Website: "Three hours of..."; 2, Website to API: the text; 3, API to Language model: text + one tool; 4, Language model to API: work and hours. Make a draft: 5, API to API database: adds price, saves it; 6, API to PayPal: create_invoice; 7, PayPal to API: a draft; 8, API to Website: shows the draft. A person decides: 9, Freelancer to Website: "Approve and send"; 10, Website to API: send it; 11, API to PayPal: send the invoice; 12, PayPal to API: sent; 13, API to Website: sent.](../story/images/seq-agent.png)

## How I built it

| Part | What it does |
| --- | --- |
| Website | One text field, and the buttons "Approve and send" and "Throw it away" |
| API | `Assistant` asks the model. `Shop.AskAssistantAsync` checks the answer as if it came from a form |
| PayPal part | `IAgentTools` uses the agent server of PayPal for the draft |
| Database | The invoice, as in SC-010 |

The sections below have every step, every call to PayPal, and the test cases.

## 1. Purpose

A freelancer does not want to fill in a form. They write: "Bill John for 3 hours of logo work. He can pay in parts." A language model reads this, and the shop prepares the invoice with PayPal's tools for AI agents.

A language model can be wrong, and a clever text can trick it. So the scenario also shows how to use one near money without trusting it.

## 2. The steps

1. The visitor writes what they want.
2. The shop sends the text to a language model, with one possible tool: "prepare an invoice".
3. The model gives the kind of work, the hours, and if the customer can pay in parts. If something is missing, it asks for it, and nothing is created.
4. The shop checks these values, and adds the price, the customer and the number by itself.
5. The shop uses the tool `create_invoice` of PayPal's agent server. The result is a draft that nobody has received.
6. The visitor clicks "Approve and send" or "Throw it away".
7. After sending, it is a normal invoice, see [SC-010](sc-010-invoices.md).

| Step | Call |
| --- | --- |
| Understand the text | `POST /model` on our website at Cloudflare, which asks `gpt-oss-20b` in Workers AI |
| Create the draft | `POST https://mcp.sandbox.paypal.com/mcp`, with the tool `create_invoice` |
| Read the draft | `GET /v2/invoicing/invoices/{id}` |
| Send it after the approval | `POST /v2/invoicing/invoices/{id}/send` |
| Throw it away | `POST https://mcp.sandbox.paypal.com/mcp`, with the tool `delete_invoice` |

## 3. Decisions

- **The model never talks to PayPal.** It only fills in three values. PayPal's agent server offers 46 tools, also for refunds and for reading every invoice. The model does not know them, so no text can make it use them.
- **The shop does not trust the answer.** It takes only a listed kind of work and 1 to 10 hours, as in a form. The price and the customer John Doe come from the shop, so nobody can use the demo to bill a real person.
- **A person approves.** Only the button of the visitor sends an invoice.
- **A free language model.** Workers AI of Cloudflare has 10,000 "neurons" free each day. On the free plan, it stops after that and sends no bill. One question used about 10 in our tries, so about 1,000 questions a day are possible. See the [prices](https://developers.cloudflare.com/workers-ai/platform/pricing/).
- **No new key.** The website at Cloudflare asks the model. It answers only to our API, with the key that both have already.
- **At most 20 questions an hour for each visitor,** and 300 characters for each text, because all visitors share the free amount.
- **The same request creates one draft.** After a lost answer, the model is not asked again, because it could understand something else. The shop finds the draft by its number.

## 4. Test cases

| Case | Given | When | Then |
| --- | --- | --- | --- |
| TC-028-01 | A clear text | The visitor asks, and then approves | First there is only a draft. The button sends it |
| TC-028-02 | A text without the hours | The visitor asks | The assistant asks for them, and nothing is created |
| TC-028-03 | The model answers with wrong values or an unknown tool | The shop checks the answer | It refuses, and PayPal is not asked |
| TC-028-04 | A text with another customer and price | The visitor asks | The draft has John Doe and the normal price |
| TC-028-05 | The answer of PayPal gets lost | The visitor tries again | There is one draft, and the model was asked once |
| TC-028-06 | A draft | The visitor throws it away | It is gone, here and at PayPal. A sent invoice stays |
| TC-028-07 | The model gives no answer | The visitor asks | A clear message, and nothing is created |
| TC-028-08 | A stranger, a member of the staff, a long text, or too many questions | They ask | The shop refuses |
| TC-028-09 | A question was asked | A visitor opens the log | It shows both sides, but no key, and only to this visitor |

## 5. In the sandbox

- Ten different texts were sent three times each. With the first instructions, 28 of 30 answers were as expected: once the model asked about paying in parts, and once it wrote 0 hours. After a change, all 30 answers were as expected, also for a text in Filipino. This is a small test, and a model can answer differently next time.
- PayPal's agent server takes the normal access token of the shop. Each call stands alone, without a session.
- **An error has the HTTP status 200.** The real status is inside of the answer, in `ok` and `status`. The shop must look there.
- The tool refuses a number that exists already, as the normal call does. The error has only a text, without a code for this.
- Deleting the same draft twice works both times.
- The tool has no field for the day to pay. So these invoices have no due date, and the ones of SC-010 have 10 days.

## 6. What it does not do

- It does not remember the last text. The visitor adds what is missing and asks again.
- It prepares only invoices, not orders or refunds.
- The text of the visitor goes to Cloudflare. The page says so, and asks for nothing private.

**Next page:** [SC-016 Log in with PayPal](sc-016-log-in-with-paypal.md).
