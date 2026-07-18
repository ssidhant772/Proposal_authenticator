# Proposal Platform

## Status: all 10 phases (0–9) built

Live Supabase project wired up via `.env.local`; `schema.sql` plus
`supabase/migrations/0001` and `0002` have been run against it. Netlify
hasn't been linked/deployed yet, and `ANTHROPIC_API_KEY`, `STRIPE_*`, and
`RESEND_API_KEY` are all still blank — see "Manual steps remaining" below.
Every route that depends on one of those fails closed (401/503) rather than
silently no-op-ing; this has been verified against the live project
end-to-end where it doesn't require those missing keys (auth redirects,
publish, public-page 404s, PDF generation, etc.).

### What exists

- **Auth** (`/login`, `/dashboard`): email + password via Supabase Auth. No
  public signup — this is a single-owner tool, so create your one account
  directly in Supabase Studio → Authentication → Users. `src/proxy.ts`
  (Next 16 renamed Middleware → Proxy) gates `/dashboard`, `/proposals/*`,
  and redirects signed-in users away from `/login`; it never touches
  `/p/*` or `/api/*`.
- **Templates**: `templates.structure` is an ordered list of
  `{ key, label, guidance, required }` sections
  (`src/lib/templates/types.ts`). `src/lib/templates/default-structure.ts`
  holds a **placeholder** (Overview / Scope of work / Timeline / Pricing)
  until the real template is handed over — swap that one file, nothing
  downstream needs to change. `getDefaultTemplate()` lazily seeds it as a
  user's `templates` row on first use.
- **Generation** (`/proposals/new` → `/api/generate`): streams a
  structured draft from `claude-opus-4-8` using the Messages API's native
  `output_config.format` (not tool-use forcing) — the JSON schema is built
  dynamically from the owner's template structure, so the response parses
  straight into `proposals.content`. Streams NDJSON over a `ReadableStream`
  rather than blocking, since Netlify's synchronous function timeout is
  well short of a full generation. The model is explicitly told never to
  state prices.
- **Editor** (`/proposals/[id]`): section textareas, a line-items table,
  and payment mode (full / deposit / custom). Totals are never trusted from
  the client — saving replaces line items, then calls the server-side
  `recalc_totals` Postgres function (twice: once after line items land,
  once after payment-mode settings land, since the second depends on the
  first's fresh total). Locks read-only once a proposal is
  signed/paid/void, so a signed proposal can't be silently altered.
- **Publish** (`/api/proposals/[id]/publish`): mints a 32-char base62
  `public_token` (rejection-sampled from `crypto.randomBytes`, not modulo-
  biased), moves `draft → published`, only from `draft`.
- **Public page** (`/p/[token]`): rendered server-side with the
  service-role key (`src/lib/supabase/service-role.ts` — used nowhere else
  in the app), an explicit field whitelist rather than `select("*")`.
  Drafts 404. First view flips `published → viewed`; every view logs an
  audit event with IP/user-agent.
- **Signing**: typed or drawn (canvas → PNG), behind a `SignatureProvider`
  interface (`src/lib/signing/types.ts`) — `InlineSignatureProvider` is the
  only implementation; both the public page (`begin()`) and the sign route
  (`finalize()`) go through `getSignatureProvider()`, never the concrete
  class, so a future `DropboxSignProvider` drops in without touching either
  call site. On sign: content is hashed with a sorted-key
  `JSON.stringify` (deterministic regardless of object key order),
  snapshotted into `signed_snapshot`, the `signatures` row is written with
  IP/user-agent/consent text, a `signed` audit event is logged, status
  moves to `signed`. Drawn signatures upload a PNG to a Storage bucket
  named `signatures` (manual step — not created automatically). Rate
  limited by token+IP (in-memory — see caveat below).
- **Payment**: `/api/p/[token]/checkout` creates a Stripe Checkout Session
  only once a proposal is `signed`, for exactly `amount_due_cents` — never
  a client-submitted amount. `/api/stripe/webhook` is the *only* place a
  proposal is ever marked `paid`: verifies the Stripe signature, refuses to
  process (503) if unconfigured rather than trusting an unverified
  payload, and is idempotent against retried delivery.
- **Success** (`/p/[token]/success`): checks the proposal's real status
  before showing confetti — the Stripe success redirect proves nothing by
  itself, so hitting the URL without having paid shows a neutral
  "confirming your payment" state instead.
- **PDF export**: `/api/proposals/[id]/pdf` (owner) and
  `/api/p/[token]/pdf` (public, same whitelist discipline as the main
  public page) share one `ProposalDocument` (`@react-pdf/renderer`, Node-
  only `renderToBuffer`, no headless browser needed). The public route uses
  `signed_snapshot` once signed, so the PDF matches what was actually
  signed rather than whatever the content column holds now.
- **Email notifications**: sign and pay events best-effort notify the
  owner via Resend (`src/lib/email/`) — optional; skipped with a log line
  rather than failing the request when `RESEND_API_KEY` is unset, since a
  bounced notification must never undo a signature or a payment.

### Known limitations worth knowing about

- **Rate limiting is in-memory** (`src/lib/rate-limit.ts`) — fine for a
  single Netlify Function instance, not a hard cap across concurrent
  instances. Move to Upstash/Redis if that gap matters.
- **Two new dependencies beyond the original spec's stack**:
  `@react-pdf/renderer` (PDF) and `resend` (email) — neither was named in
  the brief, both added for Phase 9's explicit requirements and documented
  here rather than silently introduced.
- **No `profiles` row is auto-created on signup** — there's no
  `auth.users` insert trigger. `/api/generate` handles a missing profile
  gracefully (null company name), but if you want branding on generated
  proposals, insert a `profiles` row for your user manually for now.

## Local development

    npm install
    cp .env.example .env.local   # fill in values once you have a Supabase project
    npm run dev

## Manual steps remaining (not automated, require your own account login)

1. In Supabase Studio → Authentication → Users, manually add the one
   account you'll sign in with (email + password) — there's no self-serve
   signup page.
2. In Supabase Studio → Storage, create a **private** bucket named
   `signatures` (drawn-signature PNGs land here via the service-role key,
   so it works regardless of the bucket's public/private setting; private
   is just safer since these are signed legal artifacts).
3. Get an Anthropic API key and set `ANTHROPIC_API_KEY` — required for
   `/api/generate` to do anything.
4. Create a Stripe account (or use an existing one), grab the secret key,
   and set up a webhook endpoint pointing at
   `<your-app-url>/api/stripe/webhook` listening for
   `checkout.session.completed` — Stripe gives you the signing secret for
   `STRIPE_WEBHOOK_SECRET` when you create it. Locally, the Stripe CLI
   (`stripe listen --forward-to localhost:3000/api/stripe/webhook`) gives
   you a temporary webhook secret for testing.
5. (Optional) Get a Resend API key and set `RESEND_API_KEY` for
   sign/pay email notifications — everything else works without it.
6. Create a Netlify site, run `netlify link` from this repo, and set all
   of the above env vars in the Netlify UI / `netlify env:set`.
7. `netlify deploy --build` (or push to the linked git remote) to confirm
   the first live deploy works — test the streaming `/api/generate` route
   on the deploy preview specifically, not just localhost, per the
   Netlify timeout trap in the original brief.

## Build order

All 10 phases (0 scaffold, 1 auth/dashboard, 2 template schema, 3 AI
generation, 4 editor, 5 publish/public render, 6 signing, 7 Stripe
checkout/webhook, 8 success animation, 9 PDF export/email) are built. What's
left is entirely the manual provisioning steps above, plus your real
template swapped into `src/lib/templates/default-structure.ts` whenever
you hand it over.
