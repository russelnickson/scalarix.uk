# scalarix.uk

Single-page site (`index.html`) plus one Cloudflare Pages Function (`functions/api/chat.js`) for the chat agent.

- Production on Cloudflare Pages uses the branch name `production` (see README). Don't deploy with a different `--branch`.
- The Anthropic key lives only in Cloudflare's secret store, never in the repo. `.dev.vars` is git-ignored; `.dev.vars.example` is the template.
- Check before a PR: `npx wrangler pages dev .` locally, then CI (secret scan + internal links).
