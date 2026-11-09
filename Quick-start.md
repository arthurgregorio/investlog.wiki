# Quick start

The quick start runs the latest published release from Docker Hub. No JDK, Node or build step is needed. To run unreleased code from `main`, see [Build from source](Build-from-source).

## Prerequisites

- **Docker** with **Docker Compose v2** (`docker compose ...`). Nothing else.

## Start the stack

From a clone of the repository:

```bash
# 1. (optional) create your .env — the committed defaults already work
cp example.env .env

# 2. start postgres, server and client
docker compose up -d
```

`compose.yaml` pulls `arthurgregorio/investlog-server:latest` and `arthurgregorio/investlog-client:latest` and starts them with PostgreSQL 18. Open **http://localhost:8081** (or the `WEB_PORT` you set).

## First login

On first start the server runs its database migrations and seeds an admin account, so the app is usable straight away, with no data yet.

- **E-mail:** `admin@admin.com`
- **Password:** `admin` (the value of `ADMIN_DEFAULT_PASSWORD` on first boot)

**Change this password immediately** in any real deployment. Two-factor authentication (TOTP) is required by default, so the first login asks you to enrol an authenticator app; see [Security model](Security-model) and the `TOTP_*` settings in [Environment variables](Environment-variables).

To explore with realistic data instead of an empty portfolio, load the [Sample data](Sample-data).

## Testing a release candidate

Release candidates (tags like `v1.0.0-rc5`, published on GitHub as pre-releases) are pushed to Docker Hub under their own tag but never move `latest`. To try one, pin the tag:

```bash
docker pull arthurgregorio/investlog-server:v1.0.0-rc5
docker pull arthurgregorio/investlog-client:v1.0.0-rc5
```

and change both `image:` lines in `compose.yaml` to that tag before `docker compose up -d`. See [Releases & deployment](Releases-and-deployment) for how tags are published.

## Next steps

- Optional integrations: [Google OAuth2 login](Google-OAuth2-login), [E-mail](E-mail), [Market data keys](Market-data-keys) (needed for stock and FII prices).
- Keeping it running: [Backup & restore](Backup-and-restore), [Health, logs & reset](Health-logs-and-reset), [Troubleshooting](Troubleshooting).
