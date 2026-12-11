# AI News Digest (n8n)

An n8n workflow that sends me a short daily digest of AI news in Telegram.

## How it works

1. **Schedule Trigger** runs every day at 9:00.
2. **RSS Read** gets the latest AI news (The Verge, AI section).
3. **Limit** keeps the 5 newest articles.
4. **Google Gemini** writes a short summary of each article in Russian (only from the given news, no made-up facts).
5. **Telegram** sends the digest to my chat.

## Tech

- n8n (self-hosted in Docker)
- Google Gemini API (free tier)
- Telegram Bot API

## How to run

1. Import `AI news digest (public).json` into n8n (Workflow menu → Import JSON).
2. Add your credentials: Google Gemini API key and Telegram bot token (from @BotFather).
3. In the Telegram node, replace `YOUR_CHAT_ID` with your chat ID.
4. Click **Execute** to test, then **Publish** to run it daily.

## What I learned

- Connecting nodes and passing data between them
- Using expressions like `{{ $json... }}`
- Prompting an LLM to avoid hallucinations
- Fixing Telegram parse errors (Parse Mode: HTML)
