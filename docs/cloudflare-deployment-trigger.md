# Cloudflare Workers deployment trigger

Cloudflare Workers Builds must deploy this repository from the `cloudflare-workers` branch.

For the Git-connected Worker project, use:

- Production branch: `cloudflare-workers`
- Root directory: `/`
- Build command: leave empty
- Deploy command: `npm run deploy:vinext:force`
- Preview command: `npm exec vinext-cloudflare previews deploy`

The normal local deployment command remains `npm run deploy:vinext`. The Workers Builds command uses the explicit `cf deploy --force` variant because the existing Cloudflare Dashboard Worker settings differ from the repository configuration. Before using it, verify that `cloudflare.config.ts` contains the intended production settings:

- `workersDev: true` keeps the production `workers.dev` URL enabled.
- `previewUrls: true` keeps version and preview URLs enabled.

The force deployment applies those repository settings to the remote Worker. Do not use it if the repository settings are not the intended production configuration.

Do not append the preview command to the deploy command. Keep the build and deployment commands in their separate Cloudflare fields.

A push to `cloudflare-workers` should trigger the Git-connected deployment. Verify the deployment details show `cloudflare-workers`, not `main`, before treating the result as a valid Cloudflare build. The fork's `main` branch and the upstream repository are intentionally left unchanged.
