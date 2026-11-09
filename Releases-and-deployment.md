# Releases & deployment

## Versions

Releases are tagged `vMAJOR.MINOR.PATCH` (for example `v1.0.0`). A release candidate carries an `-rcN` suffix (`v1.0.0-rc5`) and is published on GitHub as a **pre-release**. Each version maps to a [milestone](https://github.com/arthurgregorio/investlog/milestones); the [releases page](https://github.com/arthurgregorio/investlog/releases) lists them all.

## Publishing images

Publishing a GitHub release runs `.github/workflows/release.yml`, which builds and pushes both images to Docker Hub:

| Image | Built with | Tags pushed |
|---|---|---|
| `arthurgregorio/investlog-server` | `./gradlew bootBuildImage` (Cloud Native Buildpacks, JVM 25) | the release tag, plus `latest` for a full release |
| `arthurgregorio/investlog-client` | `docker build` of `client/`, with `VITE_APP_VERSION` set to the release tag | the release tag, plus `latest` for a full release |

**A pre-release never moves `latest`**, so the [Quick start](Quick-start) stack keeps running the last full release while a candidate is tested by its own tag.

## The demo

The live demo at https://demo.investlog.com.br runs on Railway as an `investlog-server` and an `investlog-client` service, with the server on the `railway` profile (demo mode on, TOTP off; see [Spring profiles](Spring-profiles)).

- **Deploy.** When the Release workflow succeeds for a **full release**, `.github/workflows/release-railway.yml` redeploys `investlog-server` on Railway's production environment, waits for that deployment to succeed, then redeploys `investlog-client`. Pre-releases are not deployed to the demo.
- **Nightly reset.** `railway.json` defines a separate `investlog-demo-reset` service built from `sample-data/Dockerfile.reset` (a `postgres:18-alpine` image with `psql`), run by Railway on the cron `0 3 * * *` (03:00 UTC) with no restarts. It runs `sample-data/reset-demo-data.sql` against `$DATABASE_URL` in one transaction: it deletes every non-admin account and all wallets, then reloads the [sample data](Sample-data), leaving the admin's login and profile untouched. Because the sample data is dated relative to the load day, the demo always shows a full, current history.

## The website

https://investlog.com.br is the static site in `landing-page/` (home, privacy policy and terms, in Portuguese). Any push to `main` that touches `landing-page/` runs `.github/workflows/landing-page.yml`, which publishes the folder to GitHub Pages; it can also be run by hand. Its screenshots are captured from the running app with the demo seed; the capture conventions are in the root `CLAUDE.md`.
