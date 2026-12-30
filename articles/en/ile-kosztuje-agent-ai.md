# What is an AI agent for business, and what does it cost?

> Originally published at [https://leveloom7.com/en/blog/ile-kosztuje-agent-ai](https://leveloom7.com/en/blog/ile-kosztuje-agent-ai) by [leveloom7.com](https://leveloom7.com/).

Leveloom 7 team · 27 December 2026

An AI agent for business is software built on a language model that is given a task, uses your data, carries out several steps itself and hands to a person anything that needs a decision. With us, implementing one process starts at 1 486 €, and support at 23 € a month.

## AI agent, chatbot or automation: what is the difference?

The three terms get mixed up, and they come with different price tags. The difference is who picks the next step.

| What it is | How it works, with an example |
|---|---|
| Chatbot | Replies from a script or a knowledge base. Example: “What time do you open?” and an answer from a list. |
| Automation | Runs fixed steps when a condition is met. Example: a reminder the day before a lesson. |
| AI agent | Gets a task, chooses the steps and uses your tools. Example: it reads a photo of a document, counts pages, takes the price from the list and hands the order to a person. |

A good system usually combines all three. Where the step is always the same, plain automation is cheaper and more reliable than an agent.

## How does an AI agent work?

Inside an agent is a language model such as Claude, GPT or Gemini. On its own it only reads and writes. Four things around it turn it into an agent:

- **Instructions.** What to do, in what tone and when to hand over to a person.

- **Data.** Your price list, rules, schedule and client records.

- **Tools.** Access to a calendar, email, a spreadsheet or a CRM, limited to what the task needs.

- **Limits.** A list of actions that wait for your yes.

Then it works in a loop: it reads the message, works out what is missing, fetches data, takes a step and checks the result. When it is not sure, it should ask.

## What can an AI agent do for a small business?

- **Client questions.** Answers from your price list in the evening and at weekends and passes unusual cases to a manager.

- **Documents.** Accepts photos, says what is missing and prepares the order card.

- **Requests.** Notices that a client is waiting and offers to pass the case to whoever is on duty.

- **Call review.** Transcribes recordings and compares them with your script.

Two examples from our own projects. The [bot for a sworn translation office](https://leveloom7.com/en/blog/bot-biuro-tlumaczen) reads a photo of a document and gives the price and deadline from the price list, and the translator confirms the price with one button. For a chain of beauty salons, AI transcribes receptionists' calls and sends the owner a daily report on who follows the script. More is on our [AI automation](https://leveloom7.com/en/ai-automatyzacja) page.

## How to create an AI agent for your business, step by step

- **1. One task.** Pick one that comes up daily and has a clear rule. Our article on [what to automate first](https://leveloom7.com/en/blog/chto-avtomatizirovat-pervym) shows how to choose.

- **2. Rules in writing.** Prices, answers, required documents and the cases that go to a person.

- **3. Ready-made or custom.** Sometimes a feature in software you already pay for is enough. A custom build makes sense when your process is unusual.

- **4. Access.** Connect only the data and channels the task cannot do without.

- **5. Testing on test data.** Write the acceptance checklist before launch and judge the work against it.

- **6. Launch with approval.** At first the agent proposes and a person clicks. Review the mistakes every week, then widen the scope.

Our guideline for a project of this size is 3–4 weeks to launch. It is not a promise: the date goes into the specification. If something on the checklist does not work in the finished project, you get your money back.

## How much does an AI agent cost?

There is no single market price. “AI agent” is used for both a subscription costing tens of dollars and a project costing over ten thousand euros. These are published figures, read on 27.12.2026.

| Option and source | Price |
|---|---|
| Ready-made support agent, [Fin (Intercom)](https://fin.ai/pricing) price list | $0.99 per outcome, helpdesk extra |
| Hosted agent, vendor blog [Ultimo Bots](https://ultimo-bots.com/blog/ai-agent-cost) (14.11.2026) | $29–249 a month |
| Custom agent on n8n, estimate by the agency [Blck Alpaca](https://blckalpaca.at/pl/blog/koszt-agenta-ai-w-firmie-realistyczna-kalkulacja-na-2026-rok) (26.10.2026, in Polish) | €9 000–14 400 for the first 12 months |

All three come from companies that sell these services, not from an independent study. Their scopes differ, so do not compare them directly.

**Our prices:** turnkey implementation of one process from 1 486 €, support from 23 € a month. We give the exact price after a free 30-minute call. If the agent is to work inside a CRM, see [CRM implementation costs](https://leveloom7.com/en/blog/skolko-stoit-vnedrenie-crm).

## What does the AI model cost to run?

A model used through an API is billed per token, a small piece of text. Take this example: 1 000 conversations a month, 5 model calls in each, and 4 000 input tokens (instructions, price list, history) plus 300 output tokens per call. That is 20 million input and 1.5 million output tokens.

| Model | Price per 1M tokens, input / output | 1 000 conversations |
|---|---|---|
| [Claude Haiku 5.5](https://platform.claude.com/docs/en/about-claude/pricing) | $0.10 / $0.50 | $2.75 |
| [GPT-6 Luna](https://developers.openai.com/api/docs/pricing) | $0.10 / $0.50 | $2.75 |
| [Gemini 3.8 Flash](https://ai.google.dev/gemini-api/docs/pricing) | $1.50 / $7.50 (from 1.01.2027) | $41.25 |
| [Claude Sonnet 5.6](https://platform.claude.com/docs/en/about-claude/pricing) | $2 / $10 | $55 |
| [GPT-6.2 Sol](https://developers.openai.com/api/docs/pricing) | $2 / $10 | $55 |

The sum for Claude Sonnet 5.6 is 20 × $2 + 1.5 × $10 = $55. These are official list prices on 27.12.2026, without caching, retries, web search or taxes. Photos and audio add tokens. Only a test shows whether a cheap model is good enough. You can also run a model on a computer in your office: no token fees, but you buy the hardware.

## What should an AI agent not do on its own?

- **Discounts and prices outside the list.** A manager decides.

- **Money.** A person approves payments, refunds and invoices.

- **Complaints and disputes.** The agent collects the facts and hands over.

- **Decisions about people.** Hiring, credit, medical and legal conclusions.

- **Deleting data and mass messaging.** Only after approval.

An agent can be wrong and sound sure: it may misread a photo or use an old price. That is why you need an action log, a person who approves and a price list that is kept current.

## GDPR and the AI Act: what to check

If the agent receives client data, you need a data processing agreement with the AI provider and a set retention period. Since 2 August 2026 a client has to know they are talking to AI unless it is obvious. Details and a checklist are in our article on [what GDPR and the AI Act require](https://leveloom7.com/en/blog/bot-dokumenty-rodo-ai-act).

## Which AI agent is best for a small business?

The one that handles your task on your own examples. Take 20–30 real enquiries with personal data removed, run them through two or three options, and count the mistakes, the handovers to a person and the cost per case.

## Questions

### What is an AI agent for a small business?

Software built on a language model that is given a task, your data and access to the tools it needs. It carries out the steps itself, and a person approves the decisions that matter.

### Can I create an AI agent for my business myself?

You can build a simple assistant with your price list yourself. We run a “your own bot in 3 hours” workshop, online for 117 €. Connecting a CRM or payments usually needs a developer.

### How do you use an AI agent day to day?

Clients write in the channel they already use, and you get a summary and approve what the agent prepared. Once a week, check the mistakes and update the price list.

### Will an AI agent replace an employee?

It takes over the repetitive part of a job. Unusual cases, client relationships and responsibility stay with people.

Author: the Leveloom 7 team, Warsaw. Updated 27.12.2026.

Sources: our prices, timelines and projects from leveloom7.com. Market prices and model price lists read on 27.12.2026: [Fin](https://fin.ai/pricing), [Ultimo Bots](https://ultimo-bots.com/blog/ai-agent-cost), [Blck Alpaca](https://blckalpaca.at/pl/blog/koszt-agenta-ai-w-firmie-realistyczna-kalkulacja-na-2026-rok), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing), [Google](https://ai.google.dev/gemini-api/docs/pricing).

---

Originally published at [https://leveloom7.com/en/blog/ile-kosztuje-agent-ai](https://leveloom7.com/en/blog/ile-kosztuje-agent-ai). More on [leveloom7.com](https://leveloom7.com/).
