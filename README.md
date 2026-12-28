# nullish skills

A skill that teaches your AI agent Swiss accounting, invoicing, banking, VAT and payroll, and how to do them with [nullish](https://nullish.ch).

Your agent can already use nullish over [MCP](https://nullish.ch/en/developers/mcp/). With this skill, it also knows which account to choose, what to check, and when to stop and ask you.

## What it covers

| Job                                                               | Reference                                                   |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| Journal entries, accounts, corrections and reports                | [accounting.md](references/accounting.md)                   |
| Creating, opening and getting paid for invoices                   | [invoicing.md](references/invoicing.md)                     |
| Matching bank movements with invoices and journal entries         | [bank-reconciliation.md](references/bank-reconciliation.md) |
| VAT methods and declaration                                       | [vat.md](references/vat.md)                                 |
| Payroll, from the setup to paying the salaries                    | [payroll.md](references/payroll.md)                         |
| Closing a year, salary certificates and yearly payroll statements | [year-end.md](references/year-end.md)                       |
| Switching from Bexio, Banana or another software                  | [migrations.md](references/migrations.md)                   |
| Designing the PDF of the invoices and payslips                    | [document-templates.md](references/document-templates.md)   |

## Install

### Claude Code

```sh
git clone https://github.com/usenullish/skills.git ~/.claude/skills/nullish
```

### Codex

```sh
git clone https://github.com/usenullish/skills.git ~/.agents/skills/nullish
```

### Other agents

```sh
npx skills add usenullish/skills
```

### Update

Run `git pull` in the folder you cloned, or `npx skills update` if you installed it with `npx`.

## Connect nullish

The skill needs access to your organization:

1. In nullish, create an API key for the **MCP server**.
2. Add nullish to your agent with this key.

The [MCP page](https://nullish.ch/en/developers/mcp/) shows how. Start with a **Read** key if you only want to ask questions.

A few things, like running a migration, need the [REST API](https://nullish.ch/en/developers/api/) and its own key.

## Try it

- "Book this receipt."
- "Which invoices are overdue?"
- "Prepare my VAT declaration for the last quarter."
- "What's left to do before I close the year?"

## License

[MIT](LICENSE)
