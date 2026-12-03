# Run Precedent Copilot locally

1. Install Node.js 20+ (https://nodejs.org) — optionally Bun (https://bun.sh).
2. Unzip and open the `precedent-copilot` folder in VS Code.
3. In the VS Code terminal: `npm install` (or `bun install`).
4. Copy `.env.example` to `.env` and set `OPENAI_API_KEY` (or `CODEX_API_KEY`/`LOVABLE_API_KEY` as fallback).
5. Start: `npm run dev` (or `bun run dev`), then open the URL shown (usually http://localhost:8080).
6. Tests: `npx vitest run`.

Without a valid key, search, diff, library, roles and report still work; only the AI analysis shows an error.
