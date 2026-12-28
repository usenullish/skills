---
name: nullish
description: Swiss accounting with nullish, over its MCP server or REST API. Use it to book journal entries, choose accounts, read a balance sheet or an income statement, create, open or get paid for invoices, reconcile bank statements, prepare a VAT declaration, set up payroll and pay salaries, close a year, issue salary certificates, design the PDF of the invoices and payslips, or migrate from Bexio, Banana or another accounting software.
---

# nullish

nullish is an accounting application for Switzerland: accounting, invoices, banking, VAT and payroll. This skill explains how these jobs work and how to do them in nullish.

## Read the reference first

Before starting a job, read its reference. A job can need several: if you are not sure about debit and credit or which account to use, read `accounting.md` as well.

| Job                                                          | Reference                                                   |
| ------------------------------------------------------------ | ----------------------------------------------------------- |
| Journal entries, accounts, corrections, reports              | [accounting.md](references/accounting.md)                   |
| Create, open and get paid for invoices                       | [invoicing.md](references/invoicing.md)                     |
| Match bank movements with invoices and journal entries       | [bank-reconciliation.md](references/bank-reconciliation.md) |
| VAT methods and declaration                                  | [vat.md](references/vat.md)                                 |
| Set up payroll, generate, issue and pay payslips             | [payroll.md](references/payroll.md)                         |
| Close a year, salary certificates, yearly payroll statements | [year-end.md](references/year-end.md)                       |
| Customize the PDF of the invoices and payslips               | [document-templates.md](references/document-templates.md)   |
| Switch from Bexio, Banana or another software                | [migrations.md](references/migrations.md)                   |

## Connect

Use the MCP tools of nullish. If they are not available, ask the user to connect the MCP server: https://nullish.ch/en/developers/mcp/

Use the REST API only for what the MCP tools do not cover, e.g. running a migration. It needs its own API key: https://nullish.ch/en/developers/api/

Never ask the user to paste an API key in the conversation.

## Rules for every job

- **Organization.** Start with `list_organizations`. If there are several and the user did not say which one, ask.
- **Figures.** Take every amount, rate and balance from nullish or from the user's documents. Never invent or guess one, and never use a rate from memory.
- **Amounts** are integers in the smallest unit of their currency: `{ "__bigint__": "12345" }` is 123.45 CHF. `list_currencies` gives the decimals of each currency.
- **Dates** are `{ "__date__": "YYYY-MM-DD" }`.
- **Updates.** Read the record first and pass its version unchanged. If the update fails because the record changed, read it again and retry once.
- **Cannot be undone.** Before opening, paying, voiding or writing off an invoice, issuing or paying payslips, carrying them over or closing a period, show the user what you are about to do and wait for their agreement.
- **Not sure.** If a document is unclear, or no account or VAT rate clearly fits, ask instead of choosing.
- **Tax and law.** Explain the rules, but do not decide for the user. When it depends on a judgment, say so and suggest asking a fiduciary.
- **Answers.** Refer to records by name or number, never by ID, and reply in the language of the user.

## Documentation

`list_docs` lists the pages of the nullish documentation and `get_docs_page` returns one by its slug. Read them for how the application works, instead of guessing.
