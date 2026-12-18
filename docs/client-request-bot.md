# Bot that answers clients from your price list

## Task

Clients ask the same things every day: how much it costs, when it will be ready, what documents are needed. They write in the evening and at weekends, when nobody is at the desk. By morning many of them have already written to a competitor.

## How it works

1. You give the bot your price list, deadlines and rules: when to ask for a photo, what needs the original, what only a manager decides.
2. The client writes in Telegram, WhatsApp, Instagram or on your website, and can send a photo of a document.
3. In its first message the bot says it is an assistant bot.
4. It answers only from your price list and rules. If there is no price or the case is unusual, it says it will check and passes the question to a person.
5. You get a summary on Telegram: who wrote, what they sent, the price and what is missing.

## Client project: sworn translation office

- The client sends a photo of a birth certificate and asks the price of a sworn translation.
- The bot identifies the document, counts the pages and quotes the price and deadline from the office's price list.
- The translator confirms the price with one tap. Without confirmation the order does not go ahead.
- The AI runs on a mini PC in the office, so client documents never go to the cloud. This matters because a sworn translator must keep everything learned while translating confidential.

Try the bot from this project: [open it in Telegram](https://t.me/shandaliuk_demo_bot?start=lvlup-perevody). Article: [leveloom7.com/en/blog/bot-biuro-tlumaczen](https://leveloom7.com/en/blog/bot-biuro-tlumaczen)

## Example: car registration from Germany

The client sends Teil II and a purchase agreement at 22:40 and asks how much full registration costs. The bot quotes the price and turnaround from the price list and asks for the missing Teil I. In the morning the owner sees a summary: the car, the documents received, the price and what is missing. (Sample prices and test documents from the workshop page.)

## What the owner gets

- Standard questions answered in the evening and at weekends.
- A ready summary instead of a chat to read through.
- Discounts, disputes and anything outside the price list stay with people.

Source: [leveloom7.com/en/ai-automatyzacja](https://leveloom7.com/en/ai-automatyzacja), [leveloom7.com/en/praktikum](https://leveloom7.com/en/praktikum)
