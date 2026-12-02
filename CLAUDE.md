# scalarix.uk

Single-page site (`index.html`) plus one Cloudflare Pages Function (`functions/api/chat.js`) for the chat agent.

- Cloudflare Pages deploys automatically: merge to `main` = production, every PR gets a preview URL. Never deploy by hand with wrangler.
- The Anthropic key lives only in Cloudflare's secret store, never in the repo. `.dev.vars` is git-ignored; `.dev.vars.example` is the template.
- Check before a PR: `npx wrangler pages dev .` locally, then CI (secret scan + internal links).
