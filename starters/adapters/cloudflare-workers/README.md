## Cloudflare Workers

### Build and Local Preview

Build the client and server bundles, then preview the Worker locally:

```shell
npm run build
npm run serve
```

Then visit [http://localhost:8787/](http://localhost:8787/).

### Deployments

If you do not already have a Cloudflare account, [sign up here](https://dash.cloudflare.com/sign-up/workers-and-pages).

Deploy your built Worker to [Cloudflare Workers](https://developers.cloudflare.com/workers/):

```shell
npm run build
npm run deploy
```

You can also connect your Git repository with [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) (build command: `npm run build`, deploy command: `npx wrangler deploy`).

For static-only (SSG) builds without a server bundle, you can deploy `./dist` directly with the [`cf` CLI](https://developers.cloudflare.com/cf/) (`npx cf@latest deploy ./dist`) and optionally configure settings in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/).

### Configuration

`wrangler.jsonc` contains your Worker configuration:

- **name**: Your Worker's name
- **main**: Path to your Worker entrypoint (default: `./dist/_worker.js`)
- **compatibility_date**: Workers runtime compatibility date
- **assets**: Static asset configuration (`binding` must remain `"ASSETS"` to match Qwik's Cloudflare middleware, with `directory: "./dist"`)
- **bindings**: Resources your Worker can interact with (KV, R2, D1, Durable Objects, Queues, Workers AI)

After adding or updating bindings in `wrangler.jsonc`, regenerate `worker-configuration.d.ts`:

```shell
npm run cf-typegen
```

For more details, see the [Qwik Cloudflare Workers docs](https://qwik.dev/docs/deployments/cloudflare-workers/) and [Cloudflare Workers documentation](https://developers.cloudflare.com/workers/).
