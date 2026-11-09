# Deploying without Compose

The two images run anywhere that can run containers and reach a PostgreSQL 18 database: Kubernetes, ECS, Railway, a plain `docker run`.

## Server (`arthurgregorio/investlog-server`)

- Set `SPRING_PROFILES_ACTIVE=prod` and the datasource: `DB_HOST`, `DB_PORT` (default 5432), `DB_NAME`, `DB_USER`, `DB_PASSWORD`.
- Set `ADMIN_DEFAULT_PASSWORD` before the first boot, plus any optional settings from [Environment variables](Environment-variables) — on a platform you can also set the ones the Compose files don't pass through.
- It listens on port **8080** and does not need to be public: only the client talks to it.
- Liquibase creates and migrates the schema on startup; the database user needs rights to create schemas and tables.

## Client (`arthurgregorio/investlog-client`)

The image's nginx proxies `/private/*` to `http://${BACKEND_HOST}:${BACKEND_PORT}`, rendered from `client/nginx.conf.template` at container start (the standard `nginx:alpine` template and `envsubst` mechanism). Both default to `server`/`8080`, the server's name on the Compose network.

On a platform without that shared network, set `BACKEND_HOST` (and `BACKEND_PORT` if it isn't `8080`) on the client to wherever the server is reachable from it. The client listens on port **80**; that is the one to expose, behind TLS.

## Behind a proxy

If anything sits in front of the client (a load balancer, a CDN, a platform edge), set `CLIENT_IP_TRUSTED_PROXY_COUNT` on the server to the number of those hops, so login lockouts key on the real client address (see [Security model](Security-model#attempt-limiting)). nginx already forwards `X-Forwarded-Proto`, so cookies are marked `Secure` under HTTPS.

## Railway

The public demo runs on Railway as an `investlog-server` and an `investlog-client` service.

- On the client, set `BACKEND_HOST` to the server's private-networking domain, `${{<server-service-name>.RAILWAY_PRIVATE_DOMAIN}}` as a Railway variable reference, which keeps API calls off the public internet.
- The server runs the `railway` profile, which binds to IPv6 for Railway's private network, trusts one proxy hop, and turns on demo mode and off TOTP — use `prod` instead for a real (non-demo) instance on Railway. See [Spring profiles](Spring-profiles).
- Set `MAIL_ENCRYPTION_KEY` and the other secrets in the service's variables; `railway.json` only describes the demo-reset cron service and needs no changes. See [Releases & deployment](Releases-and-deployment).
