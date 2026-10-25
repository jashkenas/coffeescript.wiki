> (for maintainers only)

Releases are published to NPM by a GitHub Actions workflow ([`.github/workflows/release.yml`](https://github.com/jashkenas/coffeescript/blob/main/.github/workflows/release.yml)) using NPM [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), so there are no NPM tokens and nobody runs `npm publish` locally. The workflow only _stages_ the version (`npm stage publish`); it doesn’t go live until a maintainer approves it with 2FA. So a release has three human steps: merge the release PR, publish a GitHub Release, and approve the staged version on NPM.

In the example below we’ll use `2.99.9` as the version.

## 1. Prepare the release PR

Open a PR against `main` that contains everything for the release (see [#5505](https://github.com/jashkenas/coffeescript/pull/5505), the 2.7.1 release, for a complete example):

- Bump `version` in `package.json`, then run `npm install` so `package-lock.json` matches.
- Add the changelog at `documentation/sections/changelog/2.99.9.md` (copy the previous one; it starts with a `releaseHeader(date, version, previousVersion)` line) and include it in `documentation/site/body.html`.
- Run `cake release` to regenerate everything built: `lib/`, the browser compilers, the annotated source and the docs in `docs/`. Commit the results.

Merge the PR once CI is green. Make sure `main` is green after the merge too.

## 2. Publish a GitHub Release

Go to [Releases → Draft a new release](https://github.com/jashkenas/coffeescript/releases/new) and set:

- **Tag:** a _new_ tag that is exactly the `package.json` version, with **no `v`**: `2.99.9`. The workflow fails if the tag and `package.json` version differ, and our tag history has no `v`.
- **Target:** `main`.
- **Title:** `2.99.9`.
- **Notes:** the bullets from the changelog file, then a `## New Contributors` list if there are any and the `**Full Changelog**` compare link. (“Generate release notes” lists every PR, including housekeeping, so the changelog is a better base.)
- Leave **pre-release** unchecked for a normal release.

Click **Publish release**. A release run uses the workflow file _from the tagged commit_, so any change to `release.yml` has to be merged before you create the release.

## 3. Watch the workflow

Open the [Actions tab](https://github.com/jashkenas/coffeescript/actions) and follow **Publish to NPM**. It installs the latest `npm` (trusted publishing needs 11.5.1 or later), builds, runs the tests, checks that the tag matches `package.json`, and runs `npm stage publish`. If it fails, nothing has been published: fix the cause and use **Re-run jobs** (or, if the fix is a commit, merge it and create a new release/tag).

## 4. Approve the staged version

Any maintainer can do this, with 2FA, in either of two ways:

- On npmjs.com, open your **Staged Packages** page, find `coffeescript 2.99.9` and click **Approve**.
- Or in a terminal: `npm stage list coffeescript`, then `npm stage approve` with the stage ID it prints.

Before approving you can click **Inspect** (or run `npm stage download <stage-id>`) to download the staged tarball. Its shasum should match what you get by checking out the tag, running `cake build:full` and `cake build:browser`, and running `npm pack`.

Approval makes the version public as `latest`, and a published version can’t be replaced, so this is the point of no return.

## 5. Move the other dist-tags

Approving only updates `latest`. The workflow can’t move the other tags because the version doesn’t exist on NPM until you approve it. Run these locally (normal `npm login`, with 2FA):

```bash
npm dist-tag add coffeescript@2.99.9 stable
npm dist-tag add coffeescript@2.99.9 next     # Unless there are also beta versions ahead of this version
```

Then `npm dist-tag ls coffeescript` should show `latest`, `stable` and `next` all pointing to `2.99.9`.

## 6. Verify

```bash
npm view coffeescript version dist-tags
```

and check that the version on the [NPM package page](https://www.npmjs.com/package/coffeescript?activeTab=versions) shows the “Built and signed with provenance” badge.

## One-time setup (already done)

These live on npmjs.com and in the repo, and only need attention if something changes:

- **Trusted publisher:** package `coffeescript` → Settings → Trusted Publisher → GitHub Actions, owner `jashkenas`, repository `coffeescript`, workflow `release.yml`, no environment, with **Allow `npm publish`** and **Allow `npm dist-tag`** both _unchecked_ (stage-only). NPM doesn’t validate these when you save them, so a typo only shows up as an auth error during a release. The workflow filename is case-sensitive. To change any of these fields, delete the publisher and create a new one.
- **Package access:** “Require two-factor authentication and disallow bypass 2fa tokens”.
- **Maintainers:** see the package’s Settings page. Anyone listed there can approve a staged version.
- If you ever add a _new_ trusted publisher, NPM expects its first successful publish within 2 days.

## Notes and gotchas

- **Don’t test with “Run workflow” (`workflow_dispatch`).** It skips the tag check and stages a real version. If that happens by accident, reject it on the Staged Packages page.
- **Prereleases** (for example `2.8.0-beta.1`) haven’t been run through this workflow. It doesn’t pass `--tag`, so check how `npm stage publish` handles the dist-tag before the first one, and make sure `latest` doesn’t move.
- **Automating step 5** would need a second workflow, run after approval, and a trusted publisher with **Allow `npm dist-tag`** checked (NPM CLI 11.21.0 or later). We decided it wasn’t worth it for how rarely we release.
- **`engines`:** the compiler’s `flatten` helper uses `Array.prototype.flat` (Node 11+), while `package.json` still says `"node": ">=6"`. CI tests Node 16 and later.
