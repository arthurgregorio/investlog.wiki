# Backup & restore

## Back up

Dump the database to a timestamped `.sql` file on the host:

```bash
./backup.sh                  # Windows PowerShell: ./backup.ps1
```

`pg_dump` runs inside the postgres container, and the file is copied out to `backups/investlog-backup-YYYYMMDD-HHMMSS.sql` (the `backups/` folder is git-ignored).

| Mode | Command | Dumps | Use it for |
|---|---|---|---|
| Data only (default) | `./backup.sh` or `./backup.sh --data-only` | table data | routine backups; Liquibase recreates the schema on the next boot anyway |
| Full | `./backup.sh --full` | schema and data | disaster recovery into an empty database |

The script targets the `investlog-postgres` container, the name both Compose stacks use. Pass another container name, in any order with the mode flag, if yours differs:

```bash
./backup.sh --full some-other-container-name
```

It connects as `DB_USER` to `DB_NAME` (defaults `sa_investlog` and `investlog`), read from the shell environment; export them if you changed them in `.env`.

## Restore

There is no restore script; restore with `psql` inside the postgres container.

- **Full dump:** load it into an empty database — a fresh volume, with only the `postgres` service started (`docker compose up -d postgres`) — then start the rest of the stack.
- **Data-only dump:** it needs a database whose schema already exists but whose tables are empty. A server that has booted once has already seeded rows (the admin account, Liquibase's own changelog), which the dump also contains, so loading on top of them fails on duplicate keys. For a plain restore, prefer a `--full` dump.

```bash
docker cp backups/investlog-backup-<timestamp>.sql investlog-postgres:/tmp/restore.sql
docker exec investlog-postgres psql -U sa_investlog -d investlog -v ON_ERROR_STOP=1 -f /tmp/restore.sql
```

## Docker-only scripts

`backup.sh`/`backup.ps1` and the [sample data](Sample-data) loader only work against a Postgres running as a **Docker container reachable from this host's `docker` CLI**: they call `docker exec` and `docker cp` against a container name, with no fallback to a network connection. For a managed service (RDS, Cloud SQL, …), a bare-metal install or any Postgres your Docker daemon can't `exec` into, use `pg_dump` and `psql` directly against that instance's connection details.
