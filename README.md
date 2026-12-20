# Plum & Pine — WhatsApp-style plum cake order agent

A Claude agent that takes plum cake orders through chat, checks oven capacity before promising a date,
offers another date when the day is full, quotes price and advance, and gives the baker a daily bake list
and pickup/delivery lists.

## Deploy (about 5 minutes)

```bash
npm install
npx wrangler login
npx wrangler kv namespace create STORE      # copy the id into wrangler.toml
npx wrangler secret put ANTHROPIC_API_KEY   # paste the key from the Santa's Workshop page
npx wrangler deploy
```

Your live link is printed at the end (https://plum-cake-agent.<you>.workers.dev).

## Local test
Create `.dev.vars` with `ANTHROPIC_API_KEY=sk-...`, then `npx wrangler dev`.

## Notes
- Model is set in `wrangler.toml` (`MODEL`). If the challenge's "How to use my credits" page gives a different
  base URL or model names, change `ANTHROPIC_BASE_URL` / `MODEL` there.
- `DAILY_CHAT_LIMIT` caps total chat calls per day so a public link cannot drain the credits.
- Click "Reset demo data" on the page to restore sample orders (one day is nearly full on purpose).
