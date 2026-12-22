# Troubleshooting

**Port 8081 is already in use.** Set a different `WEB_PORT` in `.env` and run `docker compose up -d` again. The Vite dev server (`npm run dev`) also uses 8081, so don't run it and the Docker stack at the same time without changing one of them.

**Port 5432 is already in use when running `./gradlew bootRun`.** The development database publishes 5432; stop the other Postgres (or the other stack's container) first. See [Local development](Local-development#gotchas).

**`load-sample-data` says `admin@admin.com` is missing.** The server hasn't finished migrating yet. Wait a few seconds (`docker compose logs -f server`) and retry.

**I want the latest unreleased changes.** The quick-start stack always runs the last published release. Use [Build from source](Build-from-source) to run whatever is on `main`.

**I changed the version I build from source.** Set `SERVER_IMAGE_TAG` and `CLIENT_IMAGE_TAG` in `build-from-source/.env`, run `./build-from-source/build.sh` again, then `docker compose up -d` from `build-from-source/`.

**My data disappeared after `down`.** Check that you didn't run `docker compose down -v`; that flag deletes the `postgres-data` volume. See [Health, logs & reset](Health-logs-and-reset).

**A setting I put in `.env` has no effect.** Only the variables listed in `compose.yaml` reach the server. The lockout, trusted-device, client-IP and CoinGecko host settings have to be added to the `server` service's `environment:` block first. See [Environment variables](Environment-variables#read-by-the-server-not-passed-through-by-compose).

**"Defina MAIL_ENCRYPTION_KEY para salvar a senha do SMTP".** The server has no key to encrypt the SMTP password. Set `MAIL_ENCRYPTION_KEY` and run `docker compose up -d` again. See [E-mail](E-mail).

**The SMTP password stopped working after a redeploy.** `MAIL_ENCRYPTION_KEY` changed, so the stored password can no longer be decrypted. Re-enter it in Configurações → E-mail, and keep the key stable from then on.

**Nobody gets notification e-mails.** Check that an admin turned on **Enviar e-mails** in Configurações → E-mail, that **Enviar teste** works, and that the users are approved. Reports are built from the nightly wallet snapshots, so a fresh install sends nothing until the snapshot for a report's end date exists, and wallet snapshots must be on in Configurações → Preços e Moedas. See [Notifications](Notifications).

**"Esqueci a senha" says that sending is not active, or the link never arrives.** Recovery needs **Enviar e-mails** on and complete in Configurações → E-mail, including the public URL. The page never says whether an account exists, so also check the spelling and the spam folder. Google accounts and `admin@admin.com` never receive a link. See [Security model](Security-model#password-recovery).

**Stock and FII prices never update.** Set `BRAPI_TOKEN` (see [Market data keys](Market-data-keys)), check that the stock sync is on in Configurações → Preços e Moedas, and remember it only runs from 10:00 to 18:00, Monday to Friday, São Paulo time. Failing tickers are logged as warnings in the server log.

**Wallet charts and deltas are empty.** History starts with the first nightly snapshot (23:45 São Paulo time), so a new install or a new wallet shows nothing until snapshots accumulate. Check that wallet snapshots are on in Configurações → Preços e Moedas.

**Users get locked out behind my load balancer.** Lockouts are keyed on the client address; if every request seems to come from the proxy, set `CLIENT_IP_TRUSTED_PROXY_COUNT` to the number of proxies in front of nginx. See [Security model](Security-model#attempt-limiting).

**Google login redirects to the wrong place.** Register the exact redirect URI `http(s)://<your-host>/private/login/oauth2/code/google`, and leave `CLIENT_BASE_URL` empty unless the client and server are on different origins. See [Google OAuth2 login](Google-OAuth2-login).

Still stuck? Open an [issue](https://github.com/arthurgregorio/investlog/issues).
