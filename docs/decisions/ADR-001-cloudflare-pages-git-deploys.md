# ADR-001: scalarix.uk is hosted on Cloudflare Pages with Git deploys

- Date: 2026-12-02
- Status: proposed (becomes accepted when Nick approves the PR)

## Context

scalarix.uk is a single static page (`index.html`, no build step) plus one server-side endpoint,
`POST /api/chat`, served by a Cloudflare Pages Function in `functions/api/chat.js`. The Function
calls the Anthropic API and needs `ANTHROPIC_API_KEY`, which must never be in the repo.

What the repo shows today:

- `wrangler.toml` sets the Pages project name `scalarix`, `pages_build_output_dir = "."` and a
  `compatibility_date` of `2026-10-06`.
- `functions/api/chat.js` reads `env.ANTHROPIC_API_KEY` and an optional `env.ANTHROPIC_MODEL`
  (default `claude-haiku-5-5`), and returns a "not configured" error when the key is missing.
- `.gitignore` excludes `.dev.vars`; `.dev.vars.example` is a placeholder-only template for local
  `npx wrangler pages dev .`.
- CI (`.github/workflows/ci.yml`) runs a gitleaks secret scan and an offline lychee internal-link
  check on every pull request and on pushes to `main`. It does not deploy.
- PR #1 shows a `Cloudflare Pages` status check and a comment from the Cloudflare Workers and Pages
  bot ("Deploying scalarix with Cloudflare Pages"), so the GitHub repo is connected to the Pages
  project and PRs get preview deployments.
- Before PR #1 the README described a manual `wrangler pages deploy` step; PR #1 removed it and
  documented automatic deploys instead.

## Decision

1. **Host on Cloudflare Pages**, project `scalarix`, with the repo root as the output directory and
   `/functions` providing the chat endpoint.
2. **Merge to `main` = production.** Cloudflare Pages deploys `main` automatically to scalarix.uk.
3. **Every pull request gets a preview URL** from Cloudflare Pages, used for review before merge.
4. **No manual deploys.** Nobody runs `wrangler pages deploy` (or uploads by hand); the only path to
   production is a reviewed PR merged into `main`, so production cannot drift from `main`.
5. **The Anthropic API key lives only in Cloudflare's secret store**, as the Pages secret
   `ANTHROPIC_API_KEY`. It is never committed; local testing uses a git-ignored `.dev.vars`.

## Consequences

- Production is always the state of `main`; rolling back means reverting on `main` (or Cloudflare's
  own deployment rollback, which then must be followed by a matching revert).
- Reviewers can check a change on its preview URL before approving.
- CI guards the repo (secret scan, internal links) but is not a deploy gate inside Cloudflare;
  Cloudflare builds independently of the GitHub Actions result. Branch protection on `main` is what
  stops an unchecked merge.
- A new or rotated secret only reaches the Function after a fresh deployment (README step 4).
- If previews have no `ANTHROPIC_API_KEY`, the chat widget on previews falls back to the local
  keyword knowledge base, so previews do not prove the live agent works.
- Hosting is tied to Cloudflare; moving off it would mean rewriting `functions/api/chat.js` for
  another runtime.

## To confirm (Nick)

These cannot be verified from the repo and are taken from the README or are open questions:

- **To confirm (Nick):** the production branch in the Pages project is set to `main`, and the
  custom domain scalarix.uk is attached to the `scalarix` project.
- **To confirm (Nick):** `ANTHROPIC_API_KEY` is set as a Secret (not plain text) for Production, and
  whether it is also set for Preview.
- **To confirm (Nick):** branch protection on `main` requires the `secrets` and `links` checks and
  your approval before merge.
- **To confirm (Nick):** why Cloudflare Pages was chosen over alternatives (e.g. Vercel, Netlify,
  Cloudflare Workers with static assets), so the alternatives considered can be recorded here.
- **To confirm (Nick):** who holds access to the Cloudflare account and the secret.
