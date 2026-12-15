# Bot that accepts client documents: GDPR and AI Act checklist

## Task

Clients send photos of passports, vehicle documents and PIT-11 forms. A free AI chat has no data processing agreement with your company, so it cannot be used for real client documents.

## How it works

A bot can accept such documents under GDPR (RODO in Poland) when:

| Rule | What it means for the bot |
|---|---|
| GDPR Art. 28 | A data processing agreement with the AI provider is signed |
| GDPR Art. 5, minimisation | The bot asks only for the documents the service needs |
| GDPR Art. 5, storage limitation | Documents are deleted once the time needed for the service has passed |
| GDPR Art. 13 | The client knows who processes their data, why and for how long, usually via a privacy policy link in the bot's first message |
| GDPR Art. 32 | Only the people who need the documents can access them |
| GDPR Art. 9 | Health data is processed only under one of the Art. 9 conditions |
| AI Act Art. 50 | From 2 August 2026 the client must know they are dealing with AI |

If the AI provider's servers are outside the European Economic Area, the transfer needs a legal basis under Chapter V of the GDPR.

A bot that accepts documents and answers from a price list is usually not a high-risk system under Annex III of the AI Act. If a bot selects job candidates or affects the price of life or health insurance, check with a lawyer.

## Three ways to process documents

| Option | Suits | Does not suit |
|---|---|---|
| Free AI chat without an agreement | Test documents only | Real clients |
| AI via API under a data processing agreement | Most companies: no training on the data, deletion on schedule | Professions where documents must stay in the office |
| AI on your own computer in the office | Professional secrecy, for example a sworn translator | If you do not want to pay for your own hardware |

## Pre-launch checklist

- Data processing agreement signed, training on your data turned off.
- Retention period written down, deletion set up.
- The bot says it is a bot in its first message and links to the privacy policy.
- The bot asks only for the documents it needs.
- Disputed and unusual cases go to a person.
- You know which country the AI provider's servers are in.

This is not legal advice. Make decisions together with a lawyer or a data protection officer.

Source: [leveloom7.com/en/blog/bot-dokumenty-rodo-ai-act](https://leveloom7.com/en/blog/bot-dokumenty-rodo-ai-act). Law: Regulation (EU) 2016/679, Regulation (EU) 2024/1689.
