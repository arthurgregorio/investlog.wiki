# E-mail

InvestLog sends e-mail through one SMTP server that an admin configures in the app. It is used for:

- **Account e-mails:** every approved admin is told when a new account (local registration or first Google sign-in) is waiting for approval, and the user is told when their account is approved. Users also get the [password recovery](Security-model#password-recovery) link they ask for, and a notice once the password has been changed that way.
- **[Notifications](Notifications):** each user's periodic and month-end reports, the frozen-holding alert and the fund maturity reminder.

All messages are in Brazilian Portuguese and share one layout linking back to the app's public URL.

## Set up

The SMTP password is stored encrypted with a key that only exists if you set `MAIL_ENCRYPTION_KEY`.

1. Generate a key, a base64-encoded 32-byte value:
   ```bash
   openssl rand -base64 32
   ```
   On Windows PowerShell without openssl:
   ```powershell
   $bytes = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes); [Convert]::ToBase64String($bytes)
   ```
2. Put it in your `.env` (`build-from-source/.env` if that is the stack you run) and run `docker compose up -d` again so the server picks it up:
   ```
   MAIL_ENCRYPTION_KEY=<your generated key>
   ```
3. Log in as an admin, open **Configurações → E-mail**, fill in the SMTP server and the **public URL** of your InvestLog (used for the links in every e-mail), and click **Salvar**.
4. Use **Enviar teste** to send a test message to an address you can read, then turn on **Enviar e-mails**. The switch stays disabled until the settings are complete. Turning it on also makes **Esqueci a senha** work on the login screen.

The common case is port `587` with `STARTTLS`. Gmail (`smtp.gmail.com`) needs an [app password](https://support.google.com/accounts/answer/185833) instead of your account password, which in turn requires 2-Step Verification on the Google account.

On Railway, or any platform without these Compose files, set `MAIL_ENCRYPTION_KEY` in the server service's variables.

## The encryption key

The SMTP password is encrypted with AES-256-GCM and the API never returns it; the settings page only shows whether one is set.

- **Keep the key stable.** Changing or losing it makes the stored SMTP password unreadable, and you have to re-enter it in Configurações → E-mail.
- **Without a key**, saving an SMTP password is refused ("Defina MAIL_ENCRYPTION_KEY para salvar a senha do SMTP"), and only SMTP servers without authentication can be used.

## Delivery behaviour

- Sending never breaks the action that triggered it: if SMTP is off, incomplete or failing, the server logs a warning and carries on. Only **Enviar teste** shows the SMTP error, so you can fix it.
- Account e-mails are sent after the registration, approval or password change is committed, so a failed action sends nothing.
- In [demo mode](Spring-profiles#demo-mode) nothing is sent and the settings cannot be changed.
