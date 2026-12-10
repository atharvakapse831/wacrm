# Cloudflare Workers deployment trigger

Cloudflare Workers Builds must deploy this repository from the `cloudflare-workers` branch.

For the Git-connected Worker project, use:

- Production branch: `cloudflare-workers`
- Root directory: `/`
- Build command: leave empty
- Deploy command: `npm run deploy:vinext`
- Preview command: `npm exec vinext-cloudflare previews deploy`

Do not append the preview command to the deploy command. Keep the build and deployment commands in their separate Cloudflare fields.

A push to `cloudflare-workers` should trigger the Git-connected deployment. Verify the deployment details show `cloudflare-workers`, not `main`, before treating the result as a valid Cloudflare build. The fork's `main` branch and the upstream repository are intentionally left unchanged.
