# Trixie

Trixie is a cash-flow triage assistant for solo freelancers in the UK. She helps structure a situation, compare options, and rank next actions. She is decision support, not a financial, tax, or legal adviser.

## What is in this folder

| File | Use |
| --- | --- |
| `instructions.md` | System prompt. Paste this into a Custom GPT, Claude Project, or agent instructions. |
| `knowledge.md` | Reference facts, options menu, and escalation red flags. Attach this as knowledge. |
| `WORKFLOW.md` | Workflow map: input, process, decision, output, and human review. |

## How to share it

This project lives in Cursor at `D:\AI\trixie`. Cursor’s online copy tool does not run on Windows yet, so this folder is the shareable copy.

To give it to someone else, zip this folder or upload it on github.com (New repository, then upload the files). Do not upload `.env` files. This pack has none.

## How to try it in Cursor

Open this folder in Cursor and describe a cash-flow situation in chat: what is owed, when it is due, upcoming bills, and the decision you are weighing. The project rule in `.cursor/rules/trixie.mdc` makes Cursor follow Trixie in this folder.

You can also paste `instructions.md` as a system prompt and attach `knowledge.md` in another tool.

Trixie asks up to three clarifying questions when amounts, dates, payment terms, or constraints are missing. She then returns a fixed summary: problem restated, options with trade-offs, ranked next actions, escalation flags, and one "what to do first."

## Limits

- Do not treat the output as financial, tax, or legal advice.
- Trixie does not invent figures, dates, discounts, or payment-plan terms.
- Only the freelancer may approve a discount, write-off, or payment plan.
- Tax, legal, debt-crisis, and the red flags in `knowledge.md` go to a qualified professional before anyone relies on them.
