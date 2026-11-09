# Google OAuth2 login

Local e-mail/password login always works. Turning this on adds a **Continuar com Google** button to the login page.

## Set up

1. In [Google Cloud Console](https://console.cloud.google.com/), create (or select) a project, then go to **APIs & Services → OAuth consent screen** and configure it. The External user type is fine for a personal deployment; add your own Google account as a test user if the app stays in "Testing" publishing status.
2. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**, application type **Web application**.
3. Under **Authorized redirect URIs**, add `http(s)://<your-host>/private/login/oauth2/code/google`. For a local Compose run with the defaults, that is `http://localhost:8081/private/login/oauth2/code/google`.
4. Copy the generated **Client ID** and **Client secret** into your `.env` (`build-from-source/.env` if that is the stack you run):
   ```
   GOOGLE_AUTH_ENABLED=true
   GOOGLE_CLIENT_ID=<your client id>
   GOOGLE_CLIENT_SECRET=<your client secret>
   ```
5. Run `docker compose up -d` again so the server picks up the new variables.

## How accounts are handled

- A user's **first Google login creates a `PENDING` account**, exactly like self-registration. An admin still has to approve it in **Configurações → Usuários** before that person can use anything else (and, with [E-mail](E-mail) configured, admins are notified).
- If the Google e-mail **already belongs to a local account**, the user is not signed in straight away: the login page asks for that account's password to link the two, and from then on either way works. The pending link lives in memory, so it does not survive a server restart.
- TOTP still applies to Google logins when `TOTP_REQUIRED=true`.

## Where the browser lands afterwards

After Google redirects back, the server sends the browser to `CLIENT_BASE_URL`. In the Compose stacks the client and server share one origin, so the variable is passed empty and a relative redirect is correct; leave it empty there. Set it only when the client and server are served from different origins.

## Against the dev servers

With the client's dev server (`npm run dev`) and `./gradlew bootRun`, the client and server run on separate origins (`localhost:8081` and `localhost:8080`), so after the Google redirect the server cannot send the browser to a relative `/`, which would land on the server's own port. When `CLIENT_BASE_URL` is not set at all, the server defaults it to `http://localhost:8081`, so no extra variable is needed: just register `http://localhost:8080/private/login/oauth2/code/google` as an extra redirect URI in Google Cloud Console and export the three `GOOGLE_*` variables for `bootRun`.
