# Learnex AI — Direct GitHub / Render Package

Flat package: upload the files directly to the repository root. No folders are required.

## Render
Build command:
`npm install && npm run build`

Start command:
`npm start`

Environment variables:
- `OPENAI_API_KEY` = your OpenAI API key
- `OPENAI_MODEL` = `gpt-5.6-luna`
- `OPENAI_REASONING_EFFORT` = `low`

Important: reasoning effort is lowercase. `Low` causes the 400 error shown in the screenshot.

## Language behavior
- Interface: English only.
- English user message: English answer.
- Bengali user message: Bengali answer.
- No Bengali words are placed in the UI.
- No visible fake "Thinking..." text.

## Math rendering
The client loads MathJax for proper equations and the UI is prepared to avoid exposing malformed raw LaTeX when common math commands are used.
