# Environment variables

The Compose stacks read their settings from a `.env` file next to the `compose.yaml` you start: copy `example.env` to `.env` at the repository root for the [Quick start](Quick-start), or in `build-from-source/` for [Build from source](Build-from-source). Every default works for a local run, so the file is optional.

After changing a value, run `docker compose up -d` again so the affected container is recreated with it.

## Passed through by `compose.yaml`

These are in `example.env` and wired into the containers by both `compose.yaml` files.

### Database

| Variable | Default | Purpose |
|---|---|---|
| `POSTGRES_DB` | `investlog` | Database created by the postgres container |
| `POSTGRES_USER` | `sa_investlog` | Database user created by the postgres container |
| `POSTGRES_PASSWORD` | `sa_investlog` | That user's password |
| `DB_NAME` | `investlog` | Database the server connects to (mirror `POSTGRES_DB`) |
| `DB_USER` | `sa_investlog` | User the server connects with (mirror `POSTGRES_USER`) |
| `DB_PASSWORD` | `sa_investlog` | Password the server connects with (mirror `POSTGRES_PASSWORD`) |

The server also reads `DB_HOST` and `DB_PORT` (default `5432`); Compose sets `DB_HOST=postgres` itself. The `POSTGRES_*` values only take effect when the volume is first created; changing them later needs a new volume (see [Health, logs & reset](Health-logs-and-reset)).

### Web

| Variable | Default | Purpose |
|---|---|---|
| `WEB_PORT` | `8081` | Host port the web app is published on |

### Security

| Variable | Default | Purpose |
|---|---|---|
| `ADMIN_DEFAULT_PASSWORD` | `admin` | Password set on the seeded `admin@admin.com` account on first boot only |
| `TOTP_REQUIRED` | `true` | Enforces TOTP two-factor authentication at login; `false` disables it for everyone |
| `TOTP_LOCKOUT_MAX_ATTEMPTS` | `5` | Consecutive invalid TOTP codes before that e-mail and address are locked out |
| `TOTP_LOCKOUT_BASE_DURATION` | `60s` | First lockout length; doubles on each repeated lockout |

### Password recovery

| Variable | Default | Purpose |
|---|---|---|
| `RECOVERY_LIMIT_MAX_ATTEMPTS` | `10` | Recovery requests from one address before that address is locked out |
| `RECOVERY_LIMIT_BASE_DURATION` | `15m` | First lockout length; doubles on each repeated lockout |
| `RECOVERY_LIMIT_FAILURE_WINDOW` | `1h` | How long an address's requests count toward its limit |

"Esqueci a senha" is only offered when sending is configured and enabled in Configurações → E-mail, with the instance's public address filled in, and never in demo mode. See [E-mail](E-mail).

### Google login

| Variable | Default | Purpose |
|---|---|---|
| `GOOGLE_AUTH_ENABLED` | `false` | Enables Google OAuth2 login and shows the button |
| `GOOGLE_CLIENT_ID` | _(empty)_ | OAuth 2.0 client ID from Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | _(empty)_ | OAuth 2.0 client secret from Google Cloud Console |
| `CLIENT_BASE_URL` | _(empty)_ | Where to send the browser after Google login. Leave empty when the client and server share one origin (the Compose stacks); set it only when they are served from different origins. When the variable is absent altogether (as with `./gradlew bootRun`) the server defaults it to `http://localhost:8081`, the Vite dev server |

See [Google OAuth2 login](Google-OAuth2-login).

### Market data

| Variable | Default | Purpose |
|---|---|---|
| `BRAPI_TOKEN` | _(empty)_ | Token from [brapi.dev/dashboard](https://brapi.dev/dashboard) for the stock and FII price sync. Without it every sync run fails and holdings keep their last price |
| `COINGECKO_KEY` | _(empty)_ | Optional CoinGecko demo API key for the crypto price sync; raises the rate limit |

See [Market data keys](Market-data-keys).

### E-mail

| Variable | Default | Purpose |
|---|---|---|
| `MAIL_ENCRYPTION_KEY` | _(empty)_ | Base64-encoded 32-byte AES-256-GCM key that encrypts the SMTP password saved in Configurações → E-mail. Without it an SMTP password cannot be saved. Changing it makes the stored password unreadable |

See [E-mail](E-mail).

### Build from source only

| Variable | Default | Purpose |
|---|---|---|
| `SERVER_IMAGE_TAG` | `latest` | Tag for the locally built `investlog/server` image (`build-from-source/.env`) |
| `CLIENT_IMAGE_TAG` | `latest` | Tag for the locally built `investlog/client` image (`build-from-source/.env`) |

## Read by the server, not passed through by Compose

The server reads these too (`server/src/main/resources/application.yaml`), but neither `compose.yaml` lists them, so adding them to `.env` does nothing on its own. To change one, add it to the `server` service's `environment:` block in your `compose.yaml`, or set it directly on a deployment without Compose. They are kept out of the shipped Compose files on purpose: Compose passes a listed variable even when it is blank, and a blank value would override the server's default with an empty one.

| Variable | Default | Purpose |
|---|---|---|
| `LOGIN_LOCKOUT_MAX_ATTEMPTS` | `5` | Failed passwords before that e-mail and address are locked out |
| `LOGIN_LOCKOUT_BASE_DURATION` | `60s` | First password lockout length; doubles on each repeat |
| `IP_LOCKOUT_MAX_ATTEMPTS` | `20` | Failed logins and codes from one address, any account, before that address is locked out |
| `IP_LOCKOUT_BASE_DURATION` | `60s` | First address lockout length; doubles on each repeat |
| `IP_LOCKOUT_FAILURE_WINDOW` | `15m` | How long an address's failures count toward its limit |
| `TRUSTED_DEVICE_EXPIRY` | `30d` | How long a trusted device skips the TOTP step |
| `CLIENT_IP_TRUSTED_PROXY_COUNT` | `0` | Proxies in front of nginx whose `X-Forwarded-For` entries are skipped to find the real client address; `1` on the `railway` profile |
| `COINGECKO_BASE_URL` | `https://api.coingecko.com/api/v3` | CoinGecko API host; `https://pro-api.coingecko.com/api/v3` for a Pro key |
| `COINGECKO_API_KEY_HEADER` | `x-cg-demo-api-key` | Header carrying `COINGECKO_KEY`; `x-cg-pro-api-key` for a Pro key |
| `SPRING_PROFILES_ACTIVE` | _(none)_; Compose hard-codes `prod` | Spring profile; see [Spring profiles](Spring-profiles) |

Durations use Spring's format: `60s`, `15m`, `30d`.

## Client image

The client container reads two variables when it starts, used to render its nginx proxy:

| Variable | Default | Purpose |
|---|---|---|
| `BACKEND_HOST` | `server` | Host nginx proxies `/private/*` to |
| `BACKEND_PORT` | `8080` | Port nginx proxies `/private/*` to |

See [Deploying without Compose](Deploying-without-Compose). The image also takes the `VITE_APP_VERSION` build argument, the version shown in the app.
