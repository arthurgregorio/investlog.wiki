# Architecture

InvestLog is a monorepo with two independently built projects, shipped as three containers:

- **client** (`client/`) — a Vue 3 single-page app, served by nginx, which also reverse-proxies the API. See [Client stack](Client-stack).
- **server** (`server/`) — a Spring Boot 4 REST API in Kotlin on Java 25, built as a Cloud Native Buildpacks image. See [Server stack](Server-stack).
- **postgres** — PostgreSQL 18, the only state.

```
┌─────────┐   /          ┌──────────────┐   /private    ┌──────────────┐
│ browser │ ───────────► │ client       │ ────────────► │ server       │
│         │  :8081       │ nginx:alpine │   proxy_pass  │ Spring  :8080│
└─────────┘              │ serves SPA   │               └──────┬───────┘
                         └──────────────┘                      │ JDBC
                                                        ┌──────▼───────┐
                                                        │ postgres:18  │
                                                        └──────────────┘
```

## One origin

The browser only ever talks to nginx (port `8081` by default, `WEB_PORT`). nginx serves the SPA, falls back to `index.html` for client-side routes, and forwards every `/private/*` request unchanged to the server. Because the SPA and the API share one origin, there are no cross-origin calls and no CORS configuration, and the session cookie is a plain same-site cookie.

The proxy target is `http://${BACKEND_HOST}:${BACKEND_PORT}`, rendered from `client/nginx.conf.template` at container start by the standard `nginx:alpine` template and `envsubst` mechanism. Both default to `server`/`8080`, the server's service name on the Compose network. Elsewhere, see [Deploying without Compose](Deploying-without-Compose).

nginx also sets the security headers on every response (`X-Frame-Options: DENY`, `X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security` and a `Content-Security-Policy` restricted to `'self'` plus Google Fonts) and `X-Robots-Tag: noindex, nofollow`, gzips static assets, and passes `X-Forwarded-For` and `X-Forwarded-Proto` on to the server.

## API shape

Every endpoint lives under `/private/v1/...`: the server prefixes all its REST controllers with `/private/{version}`. Collections are paginated with Spring Data's `Pageable` (20 rows by default), and errors come back as RFC 7807 `ProblemDetail` bodies. Authentication is a server-side session (see [Security model](Security-model)).

## Data

The database has two schemas: `system` (users, trusted devices, mail settings, notification preferences and deliveries, configurations) and `finances` (wallets, the three holding kinds with their lots and contributions, stock income, results, moves, reinvestments, cash, strategies, types, segments, currency rates and snapshots). Liquibase owns the schema and applies every migration on startup, so there is no manual migration step. Much of the arithmetic — net positions, gains, wallet totals, the cash replay, the capital timeline — lives in SQL views and functions, so every screen reads the same numbers.

## Profiles

The server runs with one of three Spring profiles: none or `dev` for local development, `prod` for the packaged Compose stack, and `railway` for the public demo. See [Spring profiles](Spring-profiles).

## Repository layout

| Path | What it is |
|---|---|
| `server/` | The Spring Boot API ([Server stack](Server-stack)) |
| `client/` | The Vue SPA and its nginx image ([Client stack](Client-stack)) |
| `compose.yaml`, `example.env` | The quick-start stack using published images ([Quick start](Quick-start)) |
| `build-from-source/` | The same stack built from the working tree ([Build from source](Build-from-source)) |
| `sample-data/` | Demo data loader and the nightly demo reset ([Sample data](Sample-data)) |
| `backup.sh`, `backup.ps1` | Database dump scripts ([Backup & restore](Backup-and-restore)) |
| `landing-page/` | The static site at investlog.com.br ([Releases & deployment](Releases-and-deployment)) |
| `railway.json` | The demo-reset cron service on Railway |
| `.github/workflows/` | CI, CodeQL, release and deploy workflows ([CI pipeline](CI-pipeline)) |
| `CLAUDE.md`, `server/CLAUDE.md`, `client/CLAUDE.md` | The authoritative conventions for each part of the repo ([Contributing](Contributing)) |
