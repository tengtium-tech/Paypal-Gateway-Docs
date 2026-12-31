# Documentation standard

Version 1.0 | January 2027 | Status: first version.

This page says how a document in this project is written, where it belongs and how items are numbered.

## How to write a page

- **Use simple English.** Short sentences and everyday words. Explain a technical word the first time, or in the glossary.
- **Say only what is true.** A page says when something is planned, not checked or not possible.
- **Say who does it.** Write "the buyer", "the seller", "the backend" or "PayPal", not "the user" or "the system".
- **Write each fact once.** Other pages link to it.
- **Name the gateway and its features.** The gateway is the subject of its demo, so its real names are used.
- **Link to the source.** A fact about a gateway links to the gateway's own documentation.
- **Never write a secret.** No keys, passwords, access tokens or test account logins.

Each page has a title, a header line with version, date and status, a short opening, and a last line that names the next page.

## Where information belongs

| Information | Where it goes |
| --- | --- |
| True for every gateway | The main folder |
| How one gateway works, and what its demo must do | `<gateway>/`, such as `paypal/` |
| How one variant is built | `<gateway>/<variant>/`, such as `paypal/dotnet-react/` |

If a sentence would still be true after rewriting the demo in another programming language, it belongs to the gateway and not to the variant.

## Numbers

A number never changes, and it is never used again for something else. Numbers are counted separately for each gateway.

| Prefix | Form | Meaning | Defined in, for PayPal |
| --- | --- | --- | --- |
| `DEC` | DEC-nnn | Decision about the project | [Scope and decisions](paypal/01-project/01-scope-and-decisions.md) |
| `VERIFY` | VERIFY-nnn | Something that must be checked before it is built | [Scope and decisions](paypal/01-project/01-scope-and-decisions.md) |
| `SC` | SC-nnn | Scenario | [Scenarios](paypal/02-scenarios/README.md) |
| `BR` | BR-nnn | Rule that the demo always follows | [Rules](paypal/03-reference/04-rules.md) |
| `TC` | TC-nnn-nn | Test case. The first number is the scenario | The page of the scenario |

## The parts of a scenario page

1. **The use case:** the need, in the words of a client
2. **How I designed it:** what I chose, instead of what, and why
3. **Who calls whom:** a UML sequence diagram with every call and every answer. On some pages, it is among the steps
4. **How I built it:** the parts of the program, and what each one does
5. The details: purpose, who takes part, the steps, the calls to PayPal, and what happens when something goes wrong
6. Test cases
7. What it does not do

Not every page needs every detail. The first four parts are always there.

## When a scenario is done

- It works in the sandbox as its page says.
- Its test cases have a result in the test results page.
- The page says what the demo really does.

**Back to:** [PayPal features demo](README.md).
