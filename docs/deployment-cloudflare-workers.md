# Cloudflare Workers deployment readiness

## Status

The fork is being migrated to Cloudflare Workers using **vinext**, Cloudflare's recommended Next.js 16 path. The first deployment keeps the existing Supabase database, authentication, storage, and Meta WhatsApp Cloud API integration.

- Application: Next.js 16.4.6, React 19, TypeScript, Supabase.
- Existing Node deployment remains available through the existing Next.js scripts and Dockerfile.
- Default branch: `main` remains the upstream-tracking branch. Cloudflare changes stay on `cloudflare-workers`.
- Initial Cloudflare mode: no shared response cache, no data cache, no image optimizer, and no build-time prerendering. This avoids introducing Cloudflare bindings or image services before they are actually required.

Cloudflare currently recommends vinext for Next.js 16, but vinext is beta. Its compatibility report is a guide, not a substitute for running the built application in workerd. References: [Cloudflare Next.js guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/), [vinext Cloudflare deployment](https://vinext.dev/docs/deploying/cloudflare), and [vinext migration skill](https://github.com/cloudflare/vinext/blob/main/.agents/skills/migrate-to-vinext/SKILL.md).

## Compatibility scan findings

The first scan of this exact fork reported **93% compatibility**:

- Imports: 7/7 fully supported. `next/server` is used in 55 files and the scan lists `NextRequest`, `NextResponse`, `NextFetchEvent`, `after`, and related APIs as supported.
- Libraries: 3/3 compatible (`next-intl`, Tailwind CSS, and Lucide React).
- Configuration: 3/4 supported. `headers`, `allowedDevOrigins`, and standalone output are supported. Turbopack is partial: resolver aliases/extensions are honoured, but Turbopack loader rules are ignored.
- The only scanner issue is a `__dirname` reference inside `public/opus/encoderWorker.min.js`. It is in the asset's Node-only Emscripten fallback branch. No direct reference to this worker filename or Opus path was found in application source. This is not being removed or rewritten based only on a static scan; the browser worker path must be covered by a real browser/runtime test.
- Next.js 16 reports the current `src/middleware.ts` convention as deprecated in favour of `proxy.ts`. The existing session-refresh and cookie-forwarding behavior must remain intact if the convention is migrated.

The scanner itself exits successfully, but the 93% report is **not** interpreted as full compatibility. Keep this issue visible until the actual worker build and browser usage are verified.

## CI and adapter generation

The `Cloudflare preflight` GitHub Actions workflow now:

1. Installs the locked Node 22 dependencies.
2. Runs `npx vinext check` and retains its compatibility report in the workflow log.
3. Initializes vinext with Cloudflare Workers, no cache, no image optimization, and no prerendering.
4. Builds the vinext application and Cloudflare Build Output locally in CI (no Cloudflare credentials are required for these build steps).
5. Generates Cloudflare binding types.
6. Runs lint, application and MCP typechecks, unit tests, and the original Next.js production build.
7. Commits the generated source configuration and lockfile to `cloudflare-workers` only after all checks pass.

The generated source files are `vite.config.ts` and `cloudflare.config.ts`. Cloudflare's current vinext deployment path uses `cloudflare.config.ts`, the Cloudflare Vite plugin v2, and the `cf` CLI—not a hand-written Wrangler configuration. The generated `.cloudflare/` build output is not committed.

## Runtime areas requiring explicit verification

### Supabase SSR middleware and cookies

`src/middleware.ts` uses `@supabase/ssr`, `NextRequest`, and `NextResponse` to refresh sessions and propagate rotated cookies through redirects. Test login, logout, expired access-token refresh, cookie rotation, protected routes, and invite redirects on the Workers runtime. Do not weaken route authorization or rely on middleware as the only authorization layer.

### Webhook and background execution

The source uses `after()` in the WhatsApp webhook, broadcast resume, and public API send/broadcast paths. The compatibility scanner lists `after` as supported, but that is not proof that long-running business work is durable.

Cloudflare's `waitUntil()` extension after a response is bounded; it is not a durable queue. Before production, verify callback behavior under worker termination and move work that must survive beyond a request to a durable queue or persisted job processor. Acknowledge Meta webhooks only after the event has been durably accepted. Preserve database idempotency, leases, retries, tenant scoping, pause/resume behavior, and duplicate-delivery protection.

### Outbound webhook SSRF protection

The current outbound webhook path is security-sensitive:

- `src/lib/webhooks/ssrf.ts` rejects non-public IPv4/IPv6 addresses and resolves hostnames before delivery.
- `src/lib/webhooks/pinned-fetch.ts` uses `undici.Agent`, a custom connector, and DNS lookup pinning to prevent DNS rebinding between validation and connection.
- Redirects are disabled.

Cloudflare supports several Node DNS and TCP APIs, but this does **not** prove that this exact custom `undici` dispatcher/connector is safe or functional in workerd. Add runtime integration tests for public DNS, mixed public/private answers, DNS rebinding, IPv4/IPv6 literals, redirects, TLS/SNI, aborts, and connection failures. Never replace this code with an unpinned global `fetch()` or loosen private/reserved-address checks merely to make a build pass. If pinning cannot be guaranteed inside Workers, keep outbound webhook delivery behind a separately secured execution boundary.

### Scheduling and broadcasts

The automation cron route claims due rows from Supabase and processes pending executions. Map its invocation to a Cloudflare Cron Trigger or secured scheduled invocation while retaining its database claim/idempotency guard. Broadcast resume has delivery leases and retry semantics; preserve them. For long-running or must-not-drop delivery jobs, use Cloudflare Queues or another durable persisted processor rather than relying on `waitUntil()`.

## Environment and secrets

Keep secrets out of Git, build output, logs, and client bundles. Configure server-side values as Cloudflare Worker secrets:

- `SUPABASE_SERVICE_ROLE_KEY`
- `ENCRYPTION_KEY`
- `META_APP_SECRET`
- `AUTOMATION_CRON_SECRET` when scheduled automation processing is enabled
- Other provider secrets only when those integrations are enabled.

Set public Supabase URL/key and canonical site URL as build-time public configuration. Preserve the existing Supabase project, migrations, RLS policies, private media buckets, and signed-media authorization path for the first rollout.

## Production deployment gate

The repository is not production-ready until:

- The generated Cloudflare adapter files and dependency lockfile are committed to `cloudflare-workers`.
- `npm run build:vinext` and `cf build` pass for the generated config.
- Supabase SSR sessions, webhook verification/ingestion, media access, and all authenticated routes pass workerd smoke tests.
- Outbound webhook SSRF/DNS-pinning tests pass in the Workers runtime without a security regression.
- Background webhook and campaign processing is durable and duplicate-delivery tests pass.
- Cron scheduling, broadcast pause/resume/retry, and rate limits are verified.
- Cloudflare Worker secrets and build-time public values are configured.
- A Cloudflare Preview is deployed and tested before production traffic or DNS is changed.

Cloudflare authentication, account selection, secret provisioning, preview deployment, and production deployment require the account owner's Cloudflare credentials. No Cloudflare token or account configuration is stored in this repository or supplied to this workflow.
