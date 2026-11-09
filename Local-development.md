# Local development

For working on the code with hot reload, run the server and the client separately rather than through the Docker images. The packaged stacks are covered in [Quick start](Quick-start) and [Build from source](Build-from-source).

## Prerequisites

- **Docker** running — the server starts its own PostgreSQL through it, and jOOQ code generation uses a throwaway Testcontainers database.
- **Node 24.15 or newer** for the client.
- No JDK needed: the Gradle wrapper provisions the Java 25 toolchain. IntelliJ IDEA or any Kotlin-capable IDE works.

## Server

```bash
cd server
./gradlew bootRun
```

The API listens on **http://localhost:8080**. `spring-boot-docker-compose` is a development-only dependency wired to `server/compose.yaml`, so `bootRun` (or running `Application.kt` from the IDE) starts the `investlog-postgres` container itself, published on port 5432 with database, user and password `investlog`/`sa_investlog`/`sa_investlog`. No `.env` is read here; every setting falls back to its default in `application.yaml` (see [Environment variables](Environment-variables)), and you can export any variable in your shell or IDE run configuration to override it. Activate the `dev` profile (`SPRING_PROFILES_ACTIVE=dev`) to turn off TOTP and get debug logging (see [Spring profiles](Spring-profiles)).

| Command | Does |
|---|---|
| `./gradlew bootRun` | Run the app |
| `./gradlew build` | Compile and run all tests |
| `./gradlew test` | Run all tests |
| `./gradlew test --tests "<fully.qualified.TestClass>"` | Run one test class |
| `./gradlew jooqCodegen` | Regenerate the jOOQ sources from the Liquibase schema |
| `./gradlew koverHtmlReport` | Run the tests and write a coverage report to `build/reports/kover/html` |
| `./gradlew koverVerify` | Run the tests and fail below the coverage floors |

`jooqCodegen` runs automatically before `compileKotlin`, so `build`, `test` and `bootRun` all need Docker: it starts a `postgres:18-alpine` Testcontainer, applies the Liquibase changelog, generates Kotlin sources into `build/generated-sources/jooq/main` and stops the container. After adding a migration, the next build regenerates the classes.

`TestServerApplication` (in `src/test`) is an alternate `main` that boots the app against a throwaway Testcontainers PostgreSQL instead of the Compose one.

## Client

```bash
cd client
npm install
npm run dev
```

Vite serves the app on **http://localhost:8081** and proxies `/private` to `http://localhost:8080`, so it talks to the server started above with no extra configuration.

| Command | Does |
|---|---|
| `npm run dev` | Dev server with hot reload on port 8081 |
| `npm run build` | Type-check with `vue-tsc`, then build `dist/` (fails on type errors) |
| `npm run preview` | Serve the production build |
| `npm run type-check` | Type-check only |
| `npm run test:run` | Run the test suite once (what CI runs) |
| `npm run test:coverage` | Run the tests with v8 coverage into `client/coverage/` |
| `npm run test` | Vitest in watch mode (interactive) |
| `npm run lint` | ESLint with `--fix` |
| `npm run lint:css` | Stylelint over CSS files and `<style>` blocks |

Format with Prettier **only the files you changed** (`npx prettier --write <files>`); `src/` as a whole is not Prettier-clean, so don't run `npm run format`.

## Google login against the dev servers

The client and the server run on different origins here (8081 and 8080), so the Google redirect needs an absolute target. `bootRun` with no profile already defaults `CLIENT_BASE_URL` to `http://localhost:8081`; just register `http://localhost:8080/private/login/oauth2/code/google` as the redirect URI. See [Google OAuth2 login](Google-OAuth2-login#against-the-dev-servers).

## Gotchas

- **Port 8081 clash.** The Vite dev server and the Docker stack's `WEB_PORT` both default to 8081; don't run both without changing one.
- **Port 5432 clash.** The dev Postgres publishes 5432; stop any other local Postgres or Docker stack holding it.
- **Sample data** works against the dev database too, since it uses the same `investlog-postgres` container name: see [Sample data](Sample-data).

Conventions for each side (naming, comments, tests, styling, migrations) are in `server/CLAUDE.md` and `client/CLAUDE.md`; see [Contributing](Contributing).
