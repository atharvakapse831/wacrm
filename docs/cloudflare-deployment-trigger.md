# Cloudflare Workers deployment trigger

Cloudflare Workers Builds must deploy this repository from the `cloudflare-workers` branch.

For the Git-connected Worker project, use:

- Production branch: `cloudflare-workers`
- Root directory: `/`
- Build command: leave empty
- Deploy command: `npm run deploy:vinext`
- Preview command: `npm exec vinext-cloudflare previews deploy`

Use the Vinext deployment wrapper. It sets the Cloudflare build environment, builds the application into Cloudflare Build Output, and deploys that output through `cf`. Do not replace it with a bare `cf deploy --force`: that bypasses the Vinext wrapper and can select the Node standalone-output path instead of the Worker build path.

The typed Worker config is the source of truth for the Worker URL settings:

- `workersDev: true`
- `previewUrls: true`

Before deploying, make the existing dashboard settings match these values. In Cloudflare, open the `wacrm` Worker and go to **Settings → Domains & Routes**:

- Enable the `workers.dev` URL.
- Enable Version/Preview URLs.

Do not force an upload to hide a configuration mismatch. Keep the dashboard and repository configuration aligned so the deploy can validate without unexpectedly overwriting settings.

Do not append the preview command to the deploy command. Keep the build and deployment commands in their separate Cloudflare fields.

A push to `cloudflare-workers` should trigger the Git-connected deployment. Verify the deployment details show `cloudflare-workers`, not `main`, before treating the result as a valid Cloudflare build. The fork's `main` branch and the upstream repository are intentionally left unchanged.
