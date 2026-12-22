# Security model

How users sign in, what they can reach, and what protects the login. Every value below can be tuned; the settings are listed in [Environment variables](Environment-variables#security).

## Accounts

- **Seeded admin.** On first boot the server creates `admin@admin.com` with the password from `ADMIN_DEFAULT_PASSWORD` (default `admin`). Change it immediately.
- **Self-registration.** Anyone can register with e-mail and password; the account starts as `PENDING`. An admin approves it in **Configurações → Usuários** (`PENDING` → `APPROVED`), and until then the user only sees the "pending approval" page. With [E-mail](E-mail) configured, admins are emailed when an account is waiting and the user is emailed when it is approved.
- **Statuses:** `PENDING`, `APPROVED`, `BLOCKED`. A blocked account cannot sign in, and an open session of a blocked or deleted user stops working on its next action, because every business call re-reads the user from the database.
- **Roles:** `USER` and `ADMIN`. Admins manage users, types and segments, currency rates, price syncs and the SMTP settings (everything under **Configurações**). An admin cannot block, delete, demote or reset the password of their own account, so the last admin cannot lock themselves out. Role changes take effect at the user's next login.

## Signing in

- **Password login.** Local e-mail/password always works.
- **Google login** (optional, `GOOGLE_AUTH_ENABLED`). A user's first Google sign-in creates a `PENDING` account, exactly like registration. If the Google e-mail already belongs to a local account, the user is asked for that account's password to link the two. See [Google OAuth2 login](Google-OAuth2-login).
- **Sessions** are server-side, with an HTTP-only `JSESSIONID` cookie (`SameSite=Lax`). Behind an HTTPS proxy the cookie is marked `Secure` (the `prod` and `railway` profiles read `X-Forwarded-Proto`).
- **Inactivity logout.** The client ends the session after 30 minutes without activity. After logging in again the user returns to the page they were on.

## Password recovery

**Esqueci a senha** on the login screen sends a link to create a new password. It works only while [E-mail](E-mail) is configured and turned on, and never in demo mode; otherwise the page tells the user to ask an administrator.

- The link is valid for **3 hours** and works **once**. Only a hash of its token is stored, and the token travels after the `#` of the address, so it never reaches a server log.
- The answer is the same whether or not the account exists. Nothing is sent to Google accounts, which have no password here, or to the seeded `admin@admin.com` account.
- One account gets at most one new link every 5 minutes.
- Creating the new password ends that user's open sessions, cancels other unused links, clears their login lockouts and e-mails them that the password was changed.

## Two-factor authentication (TOTP)

TOTP is **required by default** (`TOTP_REQUIRED=true`). On the first login after it is enabled, the user scans a QR code into an authenticator app and confirms a code; every later login asks for a six-digit code. An admin can reset a user's TOTP, which makes them enrol again. Setting `TOTP_REQUIRED=false` turns the second factor off for everyone; the `dev` and `railway` profiles do this.

**Trusted devices.** After a successful code the user can trust the device, which skips the TOTP step there for `TRUSTED_DEVICE_EXPIRY` (default 30 days). Only a hash of the device token is stored, and the cookie is scoped to `/private/v1/auth`. Users review and revoke their devices under **Dispositivos confiáveis** in the avatar menu.

## Attempt limiting

Four limiters protect the login and password recovery, all with escalating lockouts (each repeated lockout doubles the duration):

| Limiter | Keyed by | Default | Settings |
|---|---|---|---|
| Password attempts | e-mail + client address | 5 failures, then 60 s | `LOGIN_LOCKOUT_*` |
| TOTP codes | e-mail + client address | 5 failures, then 60 s | `TOTP_LOCKOUT_*` |
| Per address | client address only | 20 failures within 15 min, then 60 s | `IP_LOCKOUT_*` |
| Password recovery | client address only | 10 requests within 1 h, then 15 min | `RECOVERY_LIMIT_*` |

Keying the first two by e-mail **and** address means an attacker can only lock their own address out of an account, never its owner. The per-address limiter counts every failed password and code, unknown e-mails included, which catches one password sprayed across many accounts; a successful login does not clear it. Locked requests get HTTP 429. An admin resetting a user's TOTP or password clears that user's lockouts.

**Client address behind proxies.** The address is taken from `X-Forwarded-For`, skipping `CLIENT_IP_TRUSTED_PROXY_COUNT` trusted hops from the right. The default `0` fits the Compose stack, where nginx sees the browser directly; the `railway` profile uses `1` for Railway's edge in front of nginx. Set it to the number of proxies in front of nginx in your own deployment, or lockouts will key on the proxy's address.

## Transport and headers

nginx adds `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Strict-Transport-Security` and a restrictive `Content-Security-Policy` to every response (see [Architecture](Architecture#one-origin)). It also sends `X-Robots-Tag: noindex, nofollow`, which asks search engines to keep your instance out of their results. Terminate TLS in front of the client container in any real deployment.

## Secrets at rest

User passwords are hashed with BCrypt. The SMTP password is encrypted with AES-256-GCM under `MAIL_ENCRYPTION_KEY` and never returned by the API (see [E-mail](E-mail)).

## Demo mode

With `investlog.demo-mode.enabled` (the `railway` profile), the protected `admin@admin.com` account cannot be blocked, deleted, have its role changed or have its password changed or reset, the SMTP settings cannot be changed or tested, password recovery is not available, and no e-mail is sent. See [Features](Features#demo-mode).
