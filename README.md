# Scalarix.uk

A single-page brand site for **Scalarix**, a remote-first agentic AI consultancy for FinTech and
Banking. Styled after brainlytics.net: bold condensed uppercase type, a near-black + cream palette
with a signature mint accent, a diagonal marquee banner, and numbered accordion rows.

The page is written as an agency, not a CV. No personal name appears anywhere on it. The only
identity on the page is the brand ("Scalarix") and the first name "Nick" in the contact details.

## What's in this version

- **Hero**: agency positioning headline, capability badges (AI Risk Modelling, AI Pricing Strategy,
  AI Transformation, Open Banking Agents), and a stat strip.
- **Scalarix Agent**: an interactive chat widget aimed at CXO procurement questions: risk modelling,
  FCA/PRA compliance, legacy-core integration, engagement cost, pilot timelines, and data handling.
  It's backed by a live LLM call through `functions/api/chat.js` (a Cloudflare Pages Function), using
  a system prompt scoped to Scalarix's actual services, process, and portfolio honesty rules, so it
  can answer free-text questions rather than only matching a fixed list of keywords. If that endpoint
  isn't deployed yet, isn't configured with an API key, or is temporarily unreachable, the widget
  quietly falls back to a small client-side keyword-matched knowledge base (the `knowledgeBase` array
  in `index.html`), so it never visibly breaks. See **Deploying the live agent** below.
- **Services**: six alternating cream/dark cards covering the core offer (AI Consulting for FinTech,
  AI Transformation for Banks, AI Risk Modelling, AI Pricing Strategy, Open Banking & Agentic
  Workflows, Zero-Trust RegTech & PII Guardrails).
- **Portfolio**: a filterable grid modelled on brainlytics.net/portfolio. Every card is explicitly
  labelled **Delivered** (a completed engagement, mint dot) or **Blueprint** (a representative scope,
  not yet delivered for a named client, amber dot). Only one card claims delivered status. It's
  described by sector only, with no company name, since it reflects prior work rather than a named
  agency client. The rest are honestly-labelled blueprints, not fabricated client case studies.
  There are no invented company names, cities, or outcomes anywhere on the page.
- **How We Work**: a six-step process (Discovery & Model-Risk Mapping → Handover & Enablement).
- **FAQ**: the procurement questions a CXO actually asks first (compliance, legacy integration,
  pilot timeline, cost structure, whether the Agent above is real).
- The site is `index.html` (inline CSS + JS, one Google Fonts import), with no build step and no
  dependencies. Open it directly in a browser to preview the static page. The one piece that needs a
  real deployment is the live agent; see below.

## Deploying the live agent

The chat widget calls `POST /api/chat`, which `functions/api/chat.js` serves as a Cloudflare Pages
Function. `wrangler.toml` pins the project name (`scalarix`) and a compatibility date, and Cloudflare
Pages auto-detects anything under `/functions` at deploy time, so no extra config is needed beyond
the steps below.

The Function itself has already been verified end to end with a local `wrangler pages dev` run: the
static page serves, `POST /api/chat` correctly parses a request and returns the "not configured yet"
error until a key is present, and an empty message is correctly rejected with a 400. The only two
things left are account-specific and have to happen on your machine, not through an assistant,
because they involve your own login and your own secret key:

1. **Get an Anthropic API key.** Create one at
   [console.anthropic.com](https://console.anthropic.com) under *API Keys*.
2. **Log in and deploy**, from a terminal on your own machine (this needs a real browser on the same
   machine as the CLI, so it has to be your actual Terminal, not a remote/sandboxed shell). Do not
   pass `--branch=main` or any other `--branch` value: this project's production branch is literally
   named `production`, not `main`, and a deploy with the wrong branch name lands as a non-production
   Preview deployment that neither `scalarix.pages.dev` nor `scalarix.uk` will ever show, with no
   error to warn you. Running the bare command below (no `--branch` flag) is what reliably lands on
   production, confirmed via `npx wrangler pages deployment list --project-name=scalarix`:
   ```
   cd ~/Code/scalarix
   npx wrangler login
   npx wrangler pages deploy . --project-name=scalarix
   ```
3. **Set the API key as a secret**, not a plain environment variable, so it never shows up in the
   dashboard or build logs in plain text:
   ```
   npx wrangler pages secret put ANTHROPIC_API_KEY --project-name=scalarix
   ```
   It will prompt you to paste the key, then store it server-side only, and confirm with "Success!
   Uploaded secret ANTHROPIC_API_KEY" (if that line doesn't appear, it didn't save, check with
   `npx wrangler pages secret list --project-name=scalarix`). Equivalently, in the dashboard: your
   Pages project → *Settings → Environment variables → Secrets → Add secret*, named
   `ANTHROPIC_API_KEY`. Set it for both Production and Preview if you want previews to also have a
   working agent.
4. **Redeploy** after setting the secret (`npx wrangler pages deploy . --project-name=scalarix`
   again, still with no `--branch` flag), so the Function picks it up. A secret attaches at deploy
   time, not retroactively to whatever's already live.
5. **Verify it's actually live**, since the widget silently falls back to a local FAQ on any failure
   and won't visibly tell you something's wrong:
   ```
   curl -s https://scalarix.uk/ | grep -c "api/chat"
   ```
   That should print `3`. A real free-text reply from the chat widget on the live site is the
   final check.
6. **Optional:** set `ANTHROPIC_MODEL` as a plain environment variable if you want to pin a specific
   model instead of the default (`claude-haiku-5-5`, chosen for speed and low cost on a public-facing
   demo). Model IDs change over time, check
   [docs.claude.com/en/docs/about-claude/models](https://docs.claude.com/en/docs/about-claude/models)
   for the current list.

For local testing before you deploy: `cp .dev.vars.example .dev.vars`, fill in a real key, then
`npx wrangler pages dev .` serves the site at `http://127.0.0.1:8788` with the Function live.
`.dev.vars` is gitignored, so a local key never gets committed.

Once the secret is set, the widget on the live site answers free-text questions through the model,
scoped to Scalarix's real services, process, and portfolio-honesty rules (see `functions/api/chat.js`
for the exact system prompt). Until then, or if the call ever fails, visitors still get sensible
answers from the local keyword-matched fallback, so the demo is never broken, just less sharp.

## A note on the Portfolio section's honesty

Brainlytics' own portfolio page shows named clients and measured results. Scalarix doesn't have
agency clients yet, so this page doesn't invent any. There are no fictional company names, cities,
or performance numbers presented as real client outcomes. Instead, each Blueprint card states a
*design target* (e.g. "sub-60s design target for decisioning") rather than a claimed, already-achieved
result. If/when Scalarix delivers real client engagements, swap the relevant Blueprint card's tag to
`live`/`Delivered`, add the real client detail (with their permission), and replace the design-target
metric with the actual measured outcome.

## Files

- `index.html`: the entire static site.
- `functions/api/chat.js`: the Cloudflare Pages Function behind the live agent (see **Deploying the
  live agent** above).
- `wrangler.toml`: project name and compatibility date for Cloudflare Pages/Wrangler.
- `.dev.vars.example`: template for local testing; copy to `.dev.vars` (gitignored) and fill in a
  real key.
- `.gitignore`: keeps `node_modules/`, `.wrangler/`, and `.dev.vars` out of version control.
- `README.md`: this file.
