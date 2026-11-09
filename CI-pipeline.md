# CI pipeline

Five GitHub Actions workflows live in `.github/workflows/`. Two check code; three ship it (covered in [Releases & deployment](Releases-and-deployment)).

| Workflow | Runs on | Does |
|---|---|---|
| `ci.yml` — **CI** | every pull request, and pushes to `main` | Tests the server and/or the client, depending on what changed |
| `codeql.yml` — **CodeQL** | pushes and PRs to `main`, and weekly (Monday 03:30 UTC) | GitHub code scanning |
| `release.yml` — **Release** | a published GitHub release | Builds and pushes the Docker images |
| `release-railway.yml` — **Deploy to Railway** | after Release succeeds | Redeploys the demo |
| `landing-page.yml` — **Deploy landing page** | pushes to `main` touching `landing-page/` | Publishes the website to GitHub Pages |

## CI

A first job, **Detect changed layers**, uses `dorny/paths-filter` to decide which suites to run: changes under `server/` run the server job, changes under `client/` run the client job, and a change to `ci.yml` itself runs both. A docs-only PR runs neither. Newer pushes to the same PR cancel the running build.

**Test server** (Liberica JDK 25, Gradle):

```bash
./gradlew koverXmlReport koverVerify
```

This runs the whole suite (Testcontainers PostgreSQL included, since jOOQ codegen and the integration tests need it) and fails if coverage drops below the floors in `server/build.gradle.kts` (line 98%, instruction 97%, branch 80%). The server leg takes roughly five minutes.

**Test client** (Node 24):

```bash
npm ci
npm run lint
npm run lint:css
npm run type-check
npm run test:coverage
```

## CodeQL

Analyses the Kotlin/Java and JavaScript/TypeScript code, with the same changed-layers filter as CI: a PR or push analyses only the layers it touches, and the weekly scheduled run analyses both. The `java-kotlin` analysis builds the server and takes around seven minutes. Findings show up under the repository's **Security → Code scanning** tab.

## Reproducing CI locally

Run the same commands from `server/` and `client/` (see [Local development](Local-development)). Docker must be running for the server suite.
