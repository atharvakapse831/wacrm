# Cloudflare Workers deployment readiness

## Status

This fork is being evaluated for Cloudflare Workers using Cloudflare's currently recommended Next.js path, **vinext**. This is a staged migration, not a claim that the application is already deployable.

- Application: Next.js 16.4.6, React 19, TypeScript, Supabase.
- Existing production path: Node.js (the repository currently has a standalone Next.js Docker build).
- Database and auth: keep the existing Supabase project for the first Workers deployment.
- WhatsApp: keep the official Meta Cloud API integration and existing per-account WABA configuration.
- Default branch: `main` remains the upstream-tracking branch. All Cloudflare work belongs on `cloudflare-workers`.

Cloudflare recommends vinext for Next.js 16+, but vinext is still in beta. Its own compatibility scanner must be run against this exact application before the adapter is initialized. See [Cloudflare's Next.js guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/), [Cloudflare's migration guide](https://developers.cloudflare.com/workers/static-assets/migration-guides/vercel-to-workers/nextjs/), and [vinext's project status](https://github.com/cloudflare/vinext).

## Compatibility gate

The `Cloudflare preflight` GitHub Actions workflow runs on pushes and pull requests to this branch. It runs:

1. `npm ci`
2. `npx --yes vinext@latest check`
3. The repository's existing lint, TypeScript, MCP TypeScript, unit-test, and Next.js production-build checks.

The vinext scanner is deliberately run before `vinext init`. Review its findings rather than suppressing them. The existing Next.js build remains the baseline and must continue to pass.

## Runtime areas requiring explicit verification

These are specific to the current wacrm source and must be covered by the migration checks and runtime tests:

### Next.js configuration and middleware

- `next.config.ts` uses `next-intl`, `output: "standalone"`, Turbopack aliases, and custom response headers.
- `src/middleware.ts` refreshes Supabase SSR sessions and copies rotated cookies onto redirects and other responses. Auth refresh, redirects, cookies, and protected-route behavior must be verified on the Workers runtime.
- The app uses `next/server` in many route handlers and middleware. Do not infer complete compatibility merely from successful dependency installation.

### Post-response work and webhook durability

The current implementation uses `after()` in the WhatsApp webhook, broadcast resume, and public API send/broadcast paths. These callbacks are business-critical: they process inbound Meta events and continue message delivery after the HTTP response.

Cloudflare documents a 30-second extension for `waitUntil()` after a response/disconnect, while Queue consumers have a separate execution allowance and retry/acknowledgement model. A successful build is not proof that these callbacks have adequate runtime or durability. Before production, verify the actual vinext behavior on Workers and move work that must survive beyond the request lifetime into a durable queue or equivalent persisted job mechanism. Do not acknowledge a Meta event before the event has been durably accepted for processing.

Preserve existing database idempotency, delivery leases, retries, and tenant scoping when introducing any queue. Queue redelivery must not create duplicate inbox messages or send the same broadcast recipient twice.

### Outbound webhook SSRF protection

The current outbound webhook path is intentionally security-sensitive:

- `src/lib/webhooks/ssrf.ts` classifies IPv4 and IPv6 special-use addresses and resolves DNS before allowing delivery.
- `src/lib/webhooks/pinned-fetch.ts` uses a custom `undici` Agent/connector and a custom DNS lookup to pin the validated destination and prevent DNS-rebinding between validation and connection.
- Redirects are disabled for outbound webhook delivery.

Workers provide Node DNS and TCP-socket APIs, but that does **not** establish that this exact custom `undici` dispatcher/connector works correctly in workerd. Add a Workers-runtime integration test for public DNS, mixed public/private DNS answers, DNS rebinding, IPv4/IPv6 literals, redirects, TLS/SNI, aborts, and connection failures. Do not replace this code with an unpinned global `fetch()` or weaken the private/reserved-address checks to make the build pass.

If the current connector cannot be proven safe on Workers, keep that outbound-delivery capability behind a separately secured execution boundary until an equivalent pinning implementation is tested. Do not ship a security regression.

### Scheduling and background execution

The automation cron route currently claims due rows from Supabase and processes pending executions. Map this to a Cloudflare Cron Trigger or a secured scheduled invocation, while retaining the database claim/idempotency guard. Broadcast resume already has delivery leasing and retry behavior; preserve those invariants. Do not use `waitUntil()` as a substitute for a durable queue for long-running or must-not-drop jobs.

## Initial adapter configuration

Only after the compatibility workflow is reviewed and blocking findings are resolved, initialize vinext on this branch. For the first controlled evaluation, use the no-cache/no-image-optimizer/no-prerender configuration so no cache binding or image service is silently assumed:

```sh
npx vinext init --platform=cloudflare \
  --cdn-cache=none \
  --data-cache=none \
  --image-optimization=none \
  --no-prerender
```

The initializer generates the Vite and Cloudflare configuration and adds the vinext scripts/dependencies. Review every generated file and the dependency lockfile. Do not add a hand-written Wrangler file: current vinext Cloudflare projects use `cloudflare.config.ts` and the `cf` CLI. Keep the existing Next.js commands available during evaluation.

After initialization, run both the existing Node path and the vinext path:

```sh
npm run lint
npm run typecheck
npm test
npm run build
npm run dev:vinext
npm run build:vinext
```

Use the exact script names generated by the pinned vinext initializer if they differ. Then run the app in the Workers runtime and exercise login/logout/session refresh, all webhook verification and POST paths, media access, outbound webhook delivery, broadcast pause/resume/retry, automation scheduling, and the public API.

## Secrets and environment

Keep secrets out of Git, build artifacts, logs, and client bundles. Configure server-side values as Cloudflare Worker secrets, not `NEXT_PUBLIC_*` variables:

- `SUPABASE_SERVICE_ROLE_KEY`
- `ENCRYPTION_KEY`
- `META_APP_SECRET`
- `AUTOMATION_CRON_SECRET` (when scheduled automation processing is enabled)
- Any optional provider/API secrets actually enabled in the deployment.

The `NEXT_PUBLIC_*` Supabase URL/key and canonical site URL are build-time public configuration and must be set to the intended deployment values before building. Preserve the existing Supabase project, migrations, RLS policies, private media buckets, and signed-media authorization path for the first rollout.

## Deployment gate

This branch is not production-ready until all of the following are true:

- The vinext compatibility workflow is green and its scanner output has been reviewed.
- The vinext configuration and dependency lockfile have been generated and committed on this branch.
- Production build and runtime smoke tests pass on the Workers runtime.
- The SSRF/DNS-pinning behavior is verified under workerd without weakening the existing protection.
- Webhook processing and campaign/background execution use durable processing where required, and duplicate delivery tests pass.
- All runtime secrets and public build-time values are configured in the intended Cloudflare account.
- A preview deployment is tested before production traffic or DNS is changed.

Cloudflare authentication, account selection, secret provisioning, preview deployment, and production deployment are intentionally not performed by repository CI. They require the deployment owner's Cloudflare account and environment-specific configuration.
