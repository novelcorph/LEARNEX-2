# Learnex AI — deployment requirements

## Render environment variables

OPENAI_API_KEY = your OpenAI API key
OPENAI_MODEL = gpt-5.6-luna
OPENAI_REASONING_EFFORT = low

The value must be lowercase `low`, not `Low`.

## UI language rule
The entire interface is English-only. Bengali is never shown in interface labels, placeholders, buttons, or suggestions. The AI answers in Bengali only when the user's message contains Bengali script; otherwise it answers in English.
