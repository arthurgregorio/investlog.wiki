# Health, logs & reset

Run these from the folder whose `compose.yaml` you started: the repository root for the [Quick start](Quick-start), `build-from-source/` for [Build from source](Build-from-source).

## Status and logs

```bash
docker compose ps                       # service status
docker compose logs -f server           # follow server logs
docker compose logs -f client           # follow nginx logs
```

The server logs its Liquibase migrations on startup, and a warning for each price that fails to sync and each e-mail that can't be delivered.

## Health

The server exposes Spring Boot Actuator. Its health endpoint is reachable inside the Compose network at `http://server:8080/actuator/health`; it is not published through nginx, which only forwards `/private/*`. Postgres has a Compose health check (`pg_isready`), and the server waits for it before starting.

## Stop and reset

```bash
docker compose down        # stop and remove containers, keep the database volume
docker compose down -v     # also delete the database volume — wipes all data
```

After `down -v`, the next `docker compose up -d` starts from an empty database: the server migrates it and seeds the admin account again with `ADMIN_DEFAULT_PASSWORD`. Take a [backup](Backup-and-restore) first if you need the data.

## Updating to a new release

```bash
docker compose pull
docker compose up -d
```

The quick-start stack follows the `latest` tag. Migrations run automatically when the new server starts. Back up first; migrations only move forward.
