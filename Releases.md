<!-- Publishing note: every RELEASING.md link on this page points at main, and the anchors (#prerequisites, #release-steps, #verify-the-release, #troubleshooting, #re-tag-a-release, #point-latest-back-at-the-release, #version-strings-to-bump-together, #manual-fallback, #laravel-package-split-one-time-setup, #chrome-web-store-extension, #canary-channel) exist only in the rewritten RELEASING.md on docs/complete-guide. Push this wiki page only after that RELEASING.md is merged to main. -->
# Releases

This page explains how Loupe versions and publishes its packages, and what each workflow does when you push. It is background, not a checklist. To cut a release, follow [RELEASING.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md) in the repository.

## Versioning

Loupe follows [Semantic Versioning](https://semver.org) (`MAJOR.MINOR.PATCH`). Every package in the monorepo carries the same version.

| Part | Bump it when |
|---|---|
| `MAJOR` | You break a public contract: the SDK `init` config, an HTTP API route, an MCP tool name or shape, or a database schema change that existing installs cannot migrate through. |
| `MINOR` | You add a backward-compatible feature, for example a new config option, a new route, a new MCP tool, or an additive migration. |
| `PATCH` | You fix a bug without changing a contract. |

Changes are recorded under `## [Unreleased]` in [CHANGELOG.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/CHANGELOG.md) as they merge.

## Release channels

Loupe publishes the npm packages `@loupekit/shared`, `@loupekit/mcp` and `@loupekit/sdk` on two channels. An npm *dist-tag* is the label (`latest` or `next`) that `npm install` resolves when you do not name a version. A *canary* is a prerelease that CI builds and publishes from every push to `main`, before any release is tagged.

| Channel | npm dist-tag | Triggered by | Version format | Install |
|---|---|---|---|---|
| Stable | `latest` | Pushing a tag `vX.Y.Z` | `X.Y.Z` | `npm i @loupekit/sdk` |
| Canary | `next` | Every push to `main` | `X.Y.Z-next.<RUN_NUMBER>` | `npm i @loupekit/sdk@next` |

`<RUN_NUMBER>` is the GitHub Actions run number of the canary workflow, and `X.Y.Z` is the version in `packages/shared/package.json`. SemVer sorts a prerelease below its release, so a canary such as `0.14.0-next.81` is older than `0.14.0`. Canaries move ahead of `latest` only after `main` is bumped to the next planned version.

Both channels also publish a mirror to GitHub Packages under the `@mohamed-ashraf-elsaed` scope, for example `@mohamed-ashraf-elsaed/sdk`.

## The split repository

Packagist, the default Composer package registry, reads a repository's root `composer.json`. It cannot publish `packages/laravel` from inside the monorepo. So `.github/workflows/laravel-split.yml` mirrors `packages/laravel` to a separate repository, the *split repository*, and Packagist publishes `loupekit/laravel` from there.

The split target comes from the repository variables `LARAVEL_SPLIT_ORG` and `LARAVEL_SPLIT_REPO`. This repository sets them to [mohamed-ashraf-elsaed/loupe-laravel](https://github.com/mohamed-ashraf-elsaed/loupe-laravel). Without them the workflow falls back to `loupekit/laravel`, so a fork must set both. See [RELEASING.md → Laravel package split: one-time setup](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#laravel-package-split-one-time-setup).

## What a push to main runs

| Workflow | What it does |
|---|---|
| `.github/workflows/ci.yml` | Runs `npm ci`, `npm run build:shared` and `npm test`. |
| `.github/workflows/publish-next.yml` | Publishes a canary of shared, mcp and sdk under `next`, on npm and GitHub Packages. |
| `.github/workflows/laravel-split.yml`, step `Split (branch)` | Syncs `packages/laravel` to the split repository's `main` branch, which Packagist serves as `dev-main`. |
| `.github/workflows/laravel.yml` | Runs the Laravel package tests. It runs only when `packages/laravel/**` or the workflow file changed. |

## What one tag publishes

A *release* is one annotated tag `vX.Y.Z` pushed to GitHub. An *annotated tag* is a tag object with its own message, author and date, which `git tag -a` creates. Pushing it starts two workflows that do not depend on each other:

| Workflow | What it publishes |
|---|---|
| `.github/workflows/release.yml` | Job `release` creates the GitHub Release, with notes taken from the matching `CHANGELOG.md` section. Job `publish-npm` runs only after `release` succeeds, and publishes `@loupekit/shared`, `@loupekit/mcp` and `@loupekit/sdk` on npm under `latest`, plus the GitHub Packages mirror. |
| `.github/workflows/laravel-split.yml`, step `Split (tag)` | Forwards the tag to the split repository. Packagist then publishes [`loupekit/laravel`](https://packagist.org/packages/loupekit/laravel) at the same version. |

The tag does **not** publish these:

| Package | Why |
|---|---|
| `@loupekit/dashboard`, `@loupekit/extension`, `@loupekit/hub` | Each is marked `"private": true`. |
| `@loupekit/server` | No workflow publishes it. |
| The browser extension | It is uploaded to the Chrome Web Store by hand. See [RELEASING.md → Chrome Web Store extension](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#chrome-web-store-extension). |

If `CHANGELOG.md` has no `## [X.Y.Z]` heading on the tagged commit, the `release` job fails and nothing reaches npm, GitHub Packages or GitHub Releases. `laravel-split.yml` still forwards the tag, so Packagist can still publish the Laravel package. Deleting the tag in this repository does not remove it from the split repository. [RELEASING.md → Re-tag a release](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#re-tag-a-release) covers both tags.

`release.yml` publishes the version written in each committed `package.json`. It does not compare that version with the tag, so every version string must be bumped before you tag. RELEASING.md lists [every file that carries the version](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#version-strings-to-bump-together).

## Cut a release

The release procedure lives in one place, RELEASING.md, so it cannot drift between two copies:

- [Prerequisites](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#prerequisites): secrets, variables and local tools.
- [Release steps](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#release-steps): every command, from `git pull` to pushing the tag, each with its expected output.
- [Verify the release](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#verify-the-release): the run, the dist-tags, the mirror, Packagist and an MCP smoke test.
- [Troubleshooting](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#troubleshooting): a missing changelog section, `latest` on the wrong version, the MCP `ERR_MODULE_NOT_FOUND` error, the widget version flag, and a missing Packagist version.

> [!WARNING]
> Push one tag at a time. Never use `git push --tags` or `git push origin main --tags`. Each tag starts its own release run, the runs publish to npm in parallel, and whichever version npm receives last becomes `latest`, even if it is the older one. Wait for one release run to finish before you push the next tag.

## Next steps

- [RELEASING.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md): the full checklist, plus the [canary details](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#canary-channel) and the [manual fallback](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/RELEASING.md#manual-fallback).
- [Changelog](Changelog): what changed in each version.
- [Testing](Testing): the test suites to run before a release.
- [All releases on GitHub](https://github.com/mohamed-ashraf-elsaed/loupe/releases).
