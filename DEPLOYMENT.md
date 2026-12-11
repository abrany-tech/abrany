# Abrany deployment guide

Instructions checked on 11 December 2026 for the existing Abrany production site.

The normal publishing process is: update the code, commit it to the GitHub
repository's `main` branch, then let Cloudflare build and publish it automatically.
You do not need to download the repository and upload it to the hosting service.

## 1. Understand the current setup

| Item | Current value |
| --- | --- |
| GitHub repository | <https://github.com/abrany-tech/abrany> |
| Production branch | `main` |
| Website framework | Astro, static output |
| Hosting product | Cloudflare Workers with Static Assets |
| Worker name | `abrany` |
| Build output | `dist/` |
| Website addresses | <https://abrany.com> and <https://www.abrany.com> |
| Canonical URL used by Astro | `https://www.abrany.com` |
| Node.js version | `24` |
| Package manager | `pnpm@9.10.0` |

Open the [existing Abrany Worker dashboard](https://dash.cloudflare.com/335d2d2a967815c9b7670b9573881fd0/workers/services/view/abrany/production).
The existing application uses Workers Builds. Pages is a separate Cloudflare
product; use the existing Worker when following this guide.

## 2. Check the hosting settings once

In Cloudflare, go to **Workers & Pages → abrany → Settings → Builds**. The Git
connection and production build settings should have these values:

| Setting | Value |
| --- | --- |
| Connected repository | `abrany-tech/abrany` |
| Production branch | `main` |
| Root directory | Repository root; leave empty if the interface allows it |
| Build command | `pnpm run build` |
| Deploy command | `npx wrangler deploy` |
| Build variable `NODE_VERSION` | `24` |
| Build variable `PNPM_VERSION` | `9.10.0` |
| Build variable `SITE_URL` | Optional; defaults to `https://www.abrany.com` in the code |
| Automatic dependency installation | Enabled; leave `SKIP_DEPENDENCY_INSTALL` unset |

The `packageManager` field in `package.json` also pins pnpm to `9.10.0` and takes
priority over `PNPM_VERSION`. Keep these values consistent.

The asset output directory is set to `./dist` in `wrangler.jsonc`; this Workers
setup does not use a Pages build-output field. Both `abrany.com` and
`www.abrany.com` should appear under the Worker's domains/routes settings.

Namecheap registration, Cloudflare nameservers and email DNS records are already
configured. Routine website updates do not require DNS changes.

## 3. Preserve the deployment files

An exported website archive can contain its own configuration. Replacing the
entire repository with an export can undo the working hosting setup. Preserve
these files when bringing in updated pages:

| File or directory | What to keep |
| --- | --- |
| `wrangler.jsonc` | Worker name, `./dist` asset directory and both Custom Domains |
| `astro.config.mjs` | Static output, real site URL, trailing-slash handling and existing integrations |
| `package.json` | Build scripts, pnpm version and dependencies required by the updated source |
| `pnpm-lock.yaml` | A lockfile generated from the same `package.json` using pnpm 9.10.0 |
| `public/fonts/` | Font assets referenced by the exported site |
| `public/_pagesmith/fonts/` | Bundled Inter/Libre Baskerville fonts and their licenses |
| `.gitignore` | Exclusions for dependencies, generated output, local environment files and Wrangler state |

For ordinary text, style, image and page changes, merge the relevant files in
`src/`, `public/` and `data/`. If the new source introduces dependencies or Astro
integrations, merge those configuration changes deliberately and use the local
build workflow in section 6.

The current `wrangler.jsonc` is:

```json
{
  "name": "abrany",
  "compatibility_date": "2026-11-26",
  "assets": {
    "directory": "./dist",
    "html_handling": "auto-trailing-slash",
    "not_found_handling": "404-page"
  },
  "routes": [
    { "pattern": "abrany.com", "custom_domain": true },
    { "pattern": "www.abrany.com", "custom_domain": true }
  ]
}
```

Keep the compatibility date unless you are intentionally testing an update to
Cloudflare runtime behavior. The current static site needs no Astro Cloudflare
adapter or server session configuration. An export that restores those settings
needs review before it is committed to production.

## 4. Publish a small change directly on GitHub

This is suitable for changing a few text or code files.

1. Open <https://github.com/abrany-tech/abrany> and sign in with repository write access.
2. Select the `main` branch in the branch selector.
3. Open the file to change. Pages normally live in `src/pages/`; shared sections
   and styling may be in other folders inside `src/`.
4. Click the pencil icon to edit the file.
5. Make the change and review the diff/preview.
6. Click **Commit changes**. Enter a clear message, such as `Update homepage services text`.
7. Choose **Commit directly to the main branch** when the change is ready to go
   live. If review is needed, choose a new branch, create a pull request and merge
   it into `main` after review. Branch protection, if enabled, may require a pull request.
8. Complete the commit or merge. Cloudflare starts a production build automatically.
9. Follow section 7 to confirm the deployment and check the public site.

Every production-ready push or merge into `main` can publish the site. Saving a
change on another branch does not update production by itself.

## 5. Upload an exported site through the GitHub browser interface

Use this method for a content-only update that works with the existing
dependencies and Astro configuration.

1. Download the updated site's source archive from your editor and extract the ZIP
   on your computer. Upload the extracted source files, not the ZIP itself.
2. Open <https://github.com/abrany-tech/abrany>, select `main` and stay at the
   repository's top level.
3. Click **Add file → Upload files**.
4. Drag the exported `src/`, `public/` and `data/` folders into the upload area,
   including only folders present in the export. Uploads should produce paths
   such as `src/pages/index.astro`, not `export-name/src/pages/index.astro`.
5. Keep the existing root configuration files from section 3. Do not upload a
   replacement `astro.config.mjs`, `wrangler.jsonc`, `package.json` or
   `pnpm-lock.yaml` as part of a routine content update.
6. Review the upload list and paths. Keep existing font files even if the new
   export does not contain them. Files omitted from an upload are not deleted
   automatically; deliberately remove obsolete pages separately if necessary.
7. Enter a commit message, such as `Publish updated service pages`.
8. Commit to `main` when ready to publish, or use a branch and merge a reviewed
   pull request. Then check the deployment as described in section 7.

GitHub browser uploads allow up to 100 files at a time and 25 MiB per file.
For a larger export, a change involving dependencies, or a change needing several
upload batches, use a local checkout so the complete update can be reviewed and
published in one commit.

If the editor exports directly to GitHub and offers a branch/repository choice,
use a separate branch or export repository for review. Compare and merge the
content into this repository while preserving the hosting files. Check the
editor's actual options before using this approach; do not assume it preserves
the deployment configuration.

## 6. Publish from a local Git checkout

Use this workflow for larger changes, new dependencies or a full source export.
The Git and npm commands below work in a terminal with Git and Node.js 24
installed. Folder merging can be done in your file manager; the optional `rsync`
example is for macOS/Linux.

### A. Set up access and clone the repository once

Install Git and Node.js 24, then confirm:

```sh
git --version
node --version
npm --version
```

Node should report `v24.x`. Configure your Git author name/email if this is your
first Git checkout. Use your GitHub account email or its GitHub-provided private
commit email.

For authenticated Git access, you can install the GitHub CLI and run:

```sh
gh auth login
gh auth setup-git
```

Choose GitHub.com and complete the browser sign-in. These steps authenticate Git;
they do not require a Cloudflare token. An existing SSH or Git credential setup
can be used instead.

In the parent folder where you want the project, clone it once:

```sh
git clone https://github.com/abrany-tech/abrany.git
cd abrany
```

### B. Start each update from the latest production code

Open a terminal inside the local `abrany` folder:

```sh
git status
git switch main
git pull --ff-only origin main
```

Start with a clean working tree. If Git shows existing local work or refuses the
pull, save/review that work before continuing. Do not force-push over changes.

### C. Merge the exported source

Extract the new export outside the checkout. Copy its changed `src/`, `public/`
and `data/` files into the matching folders in `abrany`. Choose a merge/copy
operation that retains existing files omitted from the export, including fonts.
Review intentional page deletions separately.

On macOS/Linux, the following examples merge folders. Replace the source path
with the extracted export's path and run only commands for folders it contains:

```sh
rsync -av "/path/to/export/src/" "./src/"
rsync -av "/path/to/export/public/" "./public/"
rsync -av "/path/to/export/data/" "./data/"
```

These commands deliberately omit `--delete`. Review an export's root files
separately instead of copying them all over the working deployment settings.

If the updated code imports a new dependency, add it with the pinned package
manager, replacing `package-name` with the actual package:

```sh
npx --yes pnpm@9.10.0 add package-name
```

That updates both the package manifest and lockfile. Merge any required Astro
integration changes while retaining the static deployment configuration.

### D. Install, build and preview

```sh
npx --yes pnpm@9.10.0 install --frozen-lockfile
npx --yes pnpm@9.10.0 run build
npx --yes pnpm@9.10.0 run preview
```

Open the local preview URL printed in the terminal. Check the changed pages,
navigation, mobile layout, images and fonts. Stop the preview with Ctrl+C.

If you deliberately edited `package.json` and installation reports an outdated
lockfile, regenerate and verify it locally:

```sh
npx --yes pnpm@9.10.0 install --no-frozen-lockfile
npx --yes pnpm@9.10.0 install --frozen-lockfile
npx --yes pnpm@9.10.0 run build
```

Commit the resulting `package.json` and `pnpm-lock.yaml` together. Keep the
Cloudflare build using its normal frozen dependency installation.

### E. Review, commit and push

```sh
git status
git diff --stat
git diff
```

Confirm that the deployment files and font assets remain in place. Stage the
intended source/dependency changes, review the staged list, then publish:

```sh
git add src public data package.json pnpm-lock.yaml
git diff --cached --stat
git commit -m "Publish updated Abrany website"
git push origin main
```

Stage any other intentionally changed root files explicitly. The existing
`.gitignore` excludes `node_modules/`, `dist/`, `.astro/`, `.wrangler/` and local
environment files. Do not upload these generated directories or credentials.
Pushing the source is sufficient; Cloudflare generates `dist/` during its build.

## 7. Confirm that the update is live

1. Open the [Abrany Worker dashboard](https://dash.cloudflare.com/335d2d2a967815c9b7670b9573881fd0/workers/services/view/abrany/production).
2. Open **Deployments** and, where shown, **View build history**.
3. Find the build for your newest commit message/SHA on `main`. Check that it
   refers to the update you just pushed, rather than an older successful build.
4. Wait for dependency installation, the Astro build **and deployment** to
   succeed. A successful build alone does not confirm that deployment succeeded.
5. Open <https://www.abrany.com> and <https://abrany.com>. Confirm the specific new
   text, image or page you changed. Test an inner page as well as the homepage.
6. If your browser shows an old version after a successful deployment, refresh
   without cache or open a private window, then compare the deployed commit again.

GitHub may also show a `Workers Builds: abrany` check on the commit. Cloudflare's
build/deployment details show the logs and the source commit.

## 8. Retry a failed deployment

Open **Workers & Pages → abrany → Deployments → View build history**. Select the
failed build and use **Retry build** on its details page, or the retry action in
the build's menu.

Retry the build for the commit you actually want to publish. Retrying an older
commit does not publish newer GitHub changes. If a configuration or source fix
is needed, commit that fix to `main`; the new commit starts another build.
Retries use the current saved build settings.

## 9. Troubleshooting

| Problem | What to check or fix |
| --- | --- |
| `ERR_PNPM_OUTDATED_LOCKFILE` | Regenerate `pnpm-lock.yaml` with pnpm 9.10.0 after the intended dependency changes. Verify frozen installation locally and commit the manifest/lockfile pair. |
| Wrangler starts automatic framework setup or runs `astro add cloudflare` | Check that `wrangler.jsonc` exists at the build root and retains the explicit static-assets configuration. |
| Build starts using a server adapter or fails around Miniflare/session configuration | Check whether a full export restored server configuration. Restore the working static Astro setup and review dependency changes. |
| Worker name mismatch | `wrangler.jsonc` must use `"name": "abrany"`, matching the existing Worker. |
| Build succeeds but deploy fails | Inspect the deploy phase's error. Confirm `npx wrangler deploy`, the build root, Wrangler configuration and domain assignments. |
| Site returns 404 after deployment | Check that Astro produced `dist/index.html` and Wrangler serves `./dist`. Use the production Custom Domain to test. |
| Fonts change or font requests return 404 | Restore the referenced assets in `public/fonts/` and `public/_pagesmith/fonts/`. |
| Only one hostname works | Check that both `abrany.com` and `www.abrany.com` remain in `wrangler.jsonc` and the Worker's Custom Domains. |
| No build starts after pushing | Confirm the commit reached `main`, automatic builds are enabled, the correct repository is connected and any build watch paths include the changed files. |
| Public site looks unchanged | Compare the production deployment's commit with GitHub `main`, then check the exact changed URL without browser cache. |
| Contact submissions fail | Check the Web3Forms recipient/key and the `PUBLIC_WEB3FORMS_ACCESS_KEY` build variable, then inspect the provider response. See section 11. |
| Newsletter subscriptions fail | The newsletter still needs its own backend. See section 11. |

## 10. Roll back a broken release

In Cloudflare, open **abrany → Deployments**, find a previously working version,
open its three-dot menu and select **Rollback**. Confirm the selected version and
check both public hostnames after the rollback completes.

Rollback changes the live Worker version. It does not revert the GitHub code, so
correct or revert the problematic changes in the repository before the next
production push. Preserve the deployment files when preparing that correction.

The working source baseline when this guide was written was commit
[`53c9b95`](https://github.com/abrany-tech/abrany/commit/53c9b95d50ae0074a94a07068bc349a72cae2418).
After subsequent successful releases, prefer the most recent known working
deployment. Cloudflare rollback does not revert external account resources.

## 11. Contact form and newsletter delivery

The contact form in `src/pages/contact.astro` uses Web3Forms. Create a form whose
verified destination is **hello@abrany.com** and copy its form access key. Put
that value in the Cloudflare build variable `PUBLIC_WEB3FORMS_ACCESS_KEY`, then
rebuild the site. Web3Forms requires account/email verification before a key can
be used. This is a public form identifier intended for frontend code; it is not
a private email-sending API credential.

The form keeps the current design, uses the visitor's email as Reply-To and
includes a honeypot field. Without a configured key, submission stays disabled
and the direct email link remains available. Provider acceptance alone does not
establish inbox delivery: submit a test and verify its arrival in the mailbox
before considering the switch complete.

Preserve the integration when exporting new content. Changing the destination
requires a form key tied to the newly verified recipient. No iCloud MX or other
email DNS change is needed for this integration.

The homepage newsletter form still references these original platform endpoints:

- `/psapi-internal-v1/altcha/challenge`
- `/psapi-internal-v1/forms/submit`

Those backends are not included in this repository. Newsletter subscriptions
require a separate integration; the contact form setup does not subscribe
visitors to a mailing list.

## Official references

- [Cloudflare Workers Builds: Git integration and automatic deployments](https://developers.cloudflare.com/workers/ci-cd/builds/)
- [Workers build configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
- [Build image and Node/pnpm versions](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)
- [Build failures and retries](https://developers.cloudflare.com/workers/ci-cd/builds/troubleshoot/)
- [Workers Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
- [Workers rollback](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
- [Editing files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
- [Uploading files to GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
- [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login)
- [pnpm installation and frozen lockfiles](https://pnpm.io/cli/install)
- [Web3Forms API reference](https://docs.web3forms.com/getting-started/api-reference)
- [Web3Forms setup](https://docs.web3forms.com/getting-started/installation)
- [Web3Forms public form keys](https://docs.web3forms.com/getting-started/faq)
