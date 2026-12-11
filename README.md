# Abrany

Static Astro website deployed from this repository to Cloudflare Workers with
Static Assets. A push to `main` starts the production build and deployment.

- Website: <https://www.abrany.com>
- Additional hostname: <https://abrany.com>
- **Step-by-step publishing instructions: [DEPLOYMENT.md](DEPLOYMENT.md)**

## Local development

Use Node.js 24. The package manager is pinned to pnpm 9.10.0 in `package.json`.
These commands use that version without requiring a global pnpm installation:

```sh
npx --yes pnpm@9.10.0 install --frozen-lockfile
npx --yes pnpm@9.10.0 run dev
```

To build and preview the production site:

```sh
npx --yes pnpm@9.10.0 run build
npx --yes pnpm@9.10.0 run preview
```

## Production settings

| Setting | Value |
| --- | --- |
| Cloudflare service | Workers Builds, Worker `abrany` |
| GitHub repository | `abrany-tech/abrany` |
| Production branch | `main` |
| Root directory | Repository root |
| Build command | `pnpm run build` |
| Deploy command | `npx wrangler deploy` |
| Static asset directory | `./dist`, configured in `wrangler.jsonc` |
| `NODE_VERSION` | `24` |
| `PNPM_VERSION` | `9.10.0` |

The canonical site URL defaults to `https://www.abrany.com`. Both hostnames are
configured as Custom Domains in `wrangler.jsonc`. Cloudflare installs dependencies
automatically; leave `SKIP_DEPENDENCY_INSTALL` unset.

## Exporting updates from Pagesmith

For content-only updates, merge the exported `src/`, `public/` and `data/` files
into this repository. Preserve `wrangler.jsonc`, the static `astro.config.mjs`,
the bundled fonts and the matching `package.json` / `pnpm-lock.yaml` pair. Full
exports can overwrite these deployment files. The [deployment guide](DEPLOYMENT.md)
explains browser uploads, local Git publishing, verification and rollback.

## Forms

The contact form in `src/pages/contact.astro` uses FormSubmit to deliver enquiries
to `hello@abrany.com`. The recipient must confirm FormSubmit's activation email
before delivery is enabled. Keep the form action and submission handler when
merging future exports. No Cloudflare secret or email DNS change is required.

The homepage newsletter form still references the original
`/psapi-internal-v1/altcha/challenge` and `/psapi-internal-v1/forms/submit` APIs.
Those backends are not included in this repository; newsletter subscriptions
need a separate integration.
