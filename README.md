# Guess the Fake One

Browser party game where players bluff, discuss clues, and vote on who received a different prompt.

[Open the project](https://gfo-indol.vercel.app)

Players compare clues, bluff, and vote on the suspected impostor. The Vite app separates game logic, Gemini prompt generation, and Supabase access into services.

## Run locally

```sh
npm install
npm run dev
```

Configure Gemini and Supabase for the full game flow. The repository includes [the Supabase schema](supabase_schema.sql).
