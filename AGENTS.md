# Colou - Project Guidelines

## Product
  - E-commerce de adesivos para universitários e empresas.
  - UI copy in Brazilian Portuguese (pt-BR); code, identifiers and commits in English.
  - Currency: BRL. Store all money as integer cents (`amount_cents`), never floats.

## Tech Stack & Architecture
  - Next.js 16 (App Router) + React 19 + TypeScript (strict)
  - Tailwind CSS v4 — CSS-first config via `@theme` in `src/app/globals.css`; there is no `tailwind.config.js`
  - Supabase (Postgres + Auth) via `@supabase/ssr`
  - Cloudflare R2 (S3-compatible) for images
  - Stripe for payments
  - Melhor Envio (Mini Envios) for shipping
  - Hosted on Vercel 

## Commands
  - Dev: `npm run dev`
  - Build: `npm run build`
  - Lint: `npm run lint`
  - Typecheck: `npx tsc --noEmit`
  - Dependency audit: `npm audit --omit=dev`
  - New migration: `npx supabase migration new <name>`
  - Reset local DB (local only, never with `--linked`): `npx supabase db reset`
  - Lint DB schema/functions: `npx supabase db lint`
  - DB types: `npx supabase gen types typescript --local > src/lib/supabase/database.types.ts`
  - Stripe webhooks locally: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`
  - Fire a test Stripe event: `stripe trigger checkout.session.completed`
  - Pull env vars from Vercel: `vercel env pull .env.local`

## Definition of Done
  - `npm run lint` and `npx tsc --noEmit` pass.
  - `npm run build` passes when routes, config or caching changed.
  - After a migration: types regenerated and `npx supabase db lint` clean.
  - After a dependency change: `npm audit --omit=dev` has no high/critical issues.
  - New env var added to `.env.example`.
  - Change touches auth, RLS/migrations, payments, webhooks, uploads, secrets or HTTP headers → run `/security-review` (Claude Code) and fix findings before finishing. Other agents: review the diff against the Security section and report.
  - Large or cross-cutting change → run `/code-review` (Claude Code).

## Project Structure
  - `src/app/` — routes only; keep page files thin
  - `src/components/` — UI components (`ui/` for generic primitives)
  - `src/lib/supabase/` — `server.ts` and `client.ts` clients, generated types
  - `src/lib/stripe/`, `src/lib/r2/`, `src/lib/melhor-envio/` — one module per integration, server-only
  - `src/app/api/webhooks/*` — Route Handlers for external webhooks
  - `supabase/migrations/` — all schema changes as SQL migrations

## Next.js Conventions
  - Default to Server Components; add `'use client'` only for interactivity or browser APIs, as low in the tree as possible.
  - Mutations use Server Actions; validate all input with Zod.
  - `cacheComponents` is enabled: use `"use cache"` + `cacheTag`/`cacheLife` for cacheable data, wrap dynamic data in `<Suspense>`, and call `revalidateTag` after mutations.
  - React Compiler is enabled: don't add `useMemo`/`useCallback`/`memo` manually.
  - Use `proxy.ts` (not `middleware.ts`) for request interception.
  - Use `next/image` for all images; R2 domain is configured in `images.remotePatterns`.
  - Mark integration modules with `import "server-only"`.

## Supabase
  - RLS enabled on every table, no exceptions. Write policies in the same migration that creates the table.
  - Server code uses the cookie-based server client; the service-role key is only for webhooks/admin jobs and never leaves the server.
  - Never edit the remote DB by hand — always via a migration. Never run migrations against production without asking.
  - Regenerate types after every migration.

## Cloudflare R2
  - Access via `@aws-sdk/client-s3` with the R2 endpoint.
  - Uploads go directly from the browser using presigned URLs generated server-side; never proxy file bytes through a Server Action.
  - Store only the object key in the DB, not the full URL.

## Stripe
  - Prices and totals are always computed on the server from DB data — never trust amounts from the client.
  - The webhook (`/api/webhooks/stripe`) is the single source of truth for order/payment status. Verify the signature using the raw body (`await req.text()`).
  - Webhook handlers must be idempotent (store processed event IDs).
  - Pix/boleto are asynchronous: handle `checkout.session.async_payment_succeeded` / `..._failed`.

## Melhor Envio (Mini Envios)
  - Use the sandbox API in dev/preview; production only in production.
  - Shipping quotes are server-side, by destination CEP + product weight/dimensions (products must have these fields).
  - Respect Mini Envios size/weight limits; fall back to another service when exceeded.
  - OAuth tokens expire — keep refresh logic in `src/lib/melhor-envio/`.

## Environment Variables
  - Only `NEXT_PUBLIC_*` vars reach the browser. Secrets (Stripe secret, Supabase service role, R2 keys, Melhor Envio token) must never be prefixed with `NEXT_PUBLIC_`.
  - Keep `.env.example` updated when adding a variable; never commit `.env*.local`.
  - Pull envs from Vercel with `vercel env pull`.

## Security
Treat every boundary as hostile: the browser, URL params, webhooks and the Supabase anon key are attacker-controlled.

### Auth & Authorization
  - Every Server Action and Route Handler is a public endpoint: check authentication AND authorization inside each one. Never rely only on `proxy.ts`, layouts or hidden UI.
  - Identify the user on the server with `supabase.auth.getUser()` (or `getClaims()`); never trust `getSession()` or a user id sent by the client.
  - Roles (admin, company) live in a DB table or `app_metadata`, never in `user_metadata` (user-editable).
  - Scope every query on user data to the current user (and enforce it with RLS) to prevent IDOR.

### Database (Supabase)
  - The anon key is public and anyone can call PostgREST directly: RLS is the real security boundary.
  - Insert/update policies need `WITH CHECK`; users must not be able to change sensitive columns (role, price, order status, totals).
  - `security definer` functions: set `search_path = ''` and keep them out of exposed schemas; views use `security_invoker = true`.
  - No SQL string concatenation; use the query builder or parameterized RPCs.

### Data Exposure & Privacy (LGPD)
  - Pass Client Components only the fields they need; props are serialized and visible in the browser.
  - Never use shared `"use cache"` on user-specific or authenticated data (cross-user leak); don't read cookies/headers inside cached functions.
  - PII (CPF, address, phone, email) never goes into logs, error messages, URLs or analytics.
  - Return generic errors to the client; log details server-side only.

### Input & Output
  - Validate with Zod at every boundary: Server Actions, Route Handlers, `searchParams`, webhook payloads.
  - Never use `dangerouslySetInnerHTML` with user content.
  - Redirect targets (`?next=`) must be relative paths (prevent open redirects).
  - Never `fetch` a URL supplied by the user (SSRF).

### File Uploads (R2)
  - The server generates the object key (UUID); never use the client's filename as the path.
  - Presigned URLs: short expiry (≤ 5 min), fixed content-type and max size.
  - Allowlist PNG, JPEG, WebP, PDF. No SVG/HTML uploads (XSS). Check magic bytes before using an uploaded file.
  - Customer artwork goes in a private bucket, served via short-lived signed URLs; only product images are public. Serve files from a separate domain, never the app domain.

### Payments & Webhooks
  - Never mark an order paid from the `success_url` redirect; only from the verified webhook, after checking amount and currency match the order.
  - Card data never touches our servers (Stripe Checkout/Elements only).
  - Authenticate every incoming webhook (signature or secret). If a provider doesn't sign, re-fetch the status from its API before acting.
  - Coupons, discounts, shipping cost and stock are validated on the server, atomically.

### Abuse Protection
  - Rate limit login, signup, password reset, shipping quotes, checkout creation and contact forms.
  - Use Cloudflare Turnstile (Supabase Auth CAPTCHA) on signup, login and password reset.

### HTTP Headers
  - Set CSP, HSTS, `X-Content-Type-Options: nosniff`, `Referrer-Policy` and `frame-ancestors 'none'` via `headers()` in `next.config.ts`. CSP must allow Stripe's domains.

## Rules for Agents
  - Don't install new dependencies without asking.
  - Don't change payment, order-status or shipping logic without explaining the impact.
  - Never weaken a security check, CSP, RLS policy or validation (or disable RLS) to fix an error. Explain the problem and ask.
  - Never print, log, commit or hardcode secrets; use placeholders in examples.
  - Explicitly flag any change touching auth, RLS, payments, uploads or webhooks in your summary.
  - Never run commands against production (DB, Stripe live mode, Vercel prod) without asking.