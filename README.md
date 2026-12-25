# Budget Tracker for Small Businesses

A Claude skill that helps small business owners and their staff track income and expenses, compare spending against a monthly budget, and spot problems early.

## Who it is for

Small business clients who want a simple, clear view of their money without setting up complex accounting software.

## What it does

- Records income and expense entries from a list, a paste, or a short description
- Sorts entries into standard categories (rent, salaries, utilities, marketing, and so on)
- Compares actual spending with the monthly budget for each category
- Flags overspending, large single entries, possible duplicates, and cash-flow risks
- Produces a monthly summary table with totals and net result
- Provides CSV-ready text for Excel or Google Sheets on request
- Suggests realistic next steps

## What it does not do

- It is not an accountant, tax adviser, or auditor. Tax, legal, payroll, and formal accounts questions go to a qualified professional.
- It does not connect to bank accounts or accounting software unless a connector is active in your chat.
- It does not keep your records between chats. Save the CSV output for your own files.
- It cannot verify that your entries are correct.

## How to use it

Ask in plain words. Examples:

- "Here are our January expenses. Check them against our budget. Currency is BDT."
- "Sort these 40 transactions into categories and tell me which ones need checking."
- "Set up a monthly budget for a shop with rent 25,000, staff 45,000, and utilities 6,000."
- "Give me the February summary as CSV so I can paste it into Sheets."
- "Are there any duplicate payments in this list?"

The assistant asks for the currency once and never assumes it. It also asks for a budget if you do not have one, and can draft one from last month's actuals for you to approve.

## Standard categories

| Type | Categories |
| --- | --- |
| Income | Sales, services, other income |
| Expenses | Rent, salaries and wages, utilities, inventory or supplies, transport, marketing, software and subscriptions, bank and payment fees, repairs and maintenance, miscellaneous |

You can rename or merge categories to suit your business.

## Flag rules

| Flag | When it appears |
| --- | --- |
| Overspending | A category is more than 10% over budget |
| Income shortfall | Expenses are higher than income for the month |
| Large single entry | One expense is above 25% of the month's total income |
| Rising recurring cost | A recurring item costs more than last month |
| Possible duplicate | Same amount, description, and date appear twice |
| Cash-flow risk | Expected payments suggest the balance may dip below zero |

## Privacy

Do not share full bank account numbers, card numbers, passwords, or national ID numbers with the assistant. Refer to staff by role or initials where possible.

## Files in this folder

- `SKILL.md`: the instructions Claude follows when the skill is active
- `README.md`: this guide for people who install or review the skill

## How to install

1. Download or copy the `budget-tracker` folder.
2. In Claude, open the skills section of your settings and add the folder as a new skill. If you use a Project, you can paste the contents of `SKILL.md` into the Project instructions instead.
3. Start a new chat and paste your entries or ask for a summary.

## Customising

- **Categories:** edit the **Standard categories** section of `SKILL.md`.
- **Flag thresholds:** edit the **Flags to raise** section (the 10% and 25% limits are defaults).
- **Personal use:** remove the small business references in the **Role** section and the **Standard categories** section, and keep the rest.
- **Accounting software:** add a connector in your Claude settings and update the **What you cannot do** section to match.

## Version

Version 1.0. Built for small business clients. Calm, factual, professional tone.
