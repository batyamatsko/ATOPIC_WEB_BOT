# ATOPIC_WEB_BOT

## ChatGPT configuration

The bot should read ChatGPT/OpenAI settings from a local `.env.local` file.

1. Copy the example file:

   ```bash
   cp .env.local.example .env.local
   ```

2. Fill in the values:

   ```env
   OPENAI_API_KEY=your_api_key_here
   OPENAI_MODEL=gpt-4.1-mini
   BOT_PROMPT=your_prompt_here
   BOT_PERSONA=your_persona_here
   ```

`OPENAI_API_KEY` must stay only in `.env.local`. That file is ignored by git and should not be committed.

## Questions before wiring the web bot

- Which web framework should this use, or should I choose one for you?
- Should the bot call OpenAI from a backend route only, so the API key never reaches the browser?
- What exact prompt and persona should be used?
- Which model do you prefer if not `gpt-4.1-mini`?
