# Spring profiles

The server always loads `application.yaml`, which holds every default (see [Environment variables](Environment-variables)). A profile, set with `SPRING_PROFILES_ACTIVE`, layers one more file on top.

| Profile | File | Used by | Changes |
|---|---|---|---|
| _(none)_ | — | `./gradlew bootRun` and the IDE | The datasource comes from `server/compose.yaml` through `spring-boot-docker-compose`. TOTP stays required |
| `dev` | `application-dev.yaml` | opt-in for local work | Turns TOTP off and logs `br.com.investlog` at `debug` |
| `prod` | `application-prod.yaml` | both Compose stacks (hard-coded in `compose.yaml`) | Datasource from `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`; connection-pool lifetimes and timeouts; `forward-headers-strategy: native` |
| `railway` | `application-railway.yaml` | the public demo on Railway | Same datasource and pool settings as `prod` (port fixed at 5432), binds to IPv6 (`::`) for Railway's private network, **turns demo mode on**, turns TOTP off, and trusts one proxy hop (`CLIENT_IP_TRUSTED_PROXY_COUNT=1`) |

## Why `forward-headers-strategy: native`

Behind nginx (and any TLS proxy in front of it), the server learns the original scheme from `X-Forwarded-Proto`. The `native` strategy makes Tomcat apply it before anything reads the request, so the session cookie and the trusted-device cookie are both marked `Secure` exactly when the proxy reports HTTPS, while the Compose stack on plain `http://localhost` still works. Tomcat only trusts those headers from internal addresses, which covers Docker's bridge network and Railway's private range.

## Demo mode

`investlog.demo-mode.enabled` is `false` in `application.yaml` and turned on only by the `railway` profile; it has no variable of its own in `example.env`. It prefills the demo login, protects the admin account, locks the SMTP settings and stops all e-mail. See [Features](Features#demo-mode) and [Security model](Security-model#demo-mode).
