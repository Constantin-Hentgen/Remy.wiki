# Administration

`[Since v0.3.0]` Running Remy: users and API keys, the `remy` command, database migrations, the Docker image and backups.

## Docker image

Each release publishes `ghcr.io/constantin-hentgen/remy` with the tags `X.Y.Z` and `latest`. The first time, the package is private: open the repository's **Packages** settings on GitHub and set its visibility to public so that Portainer and `docker pull` need no credentials. Pin a version tag in production rather than `latest`.

```yaml
services:
  remy:
    image: ghcr.io/constantin-hentgen/remy:0.4.0
    restart: unless-stopped
    environment:
      REMY_ADMIN_KEY: ${REMY_ADMIN_KEY}
    volumes:
      - remy-data:/data
    ports:
      - "18100:8000"
volumes:
  remy-data:
```

The variables are listed in [[Configuration]]. The container runs as a non-root user and has a healthcheck on `/health`.

## Users and API keys

Each person is a **user** with their own profile, time zone, language and data. Each user has one or more **API keys**: create one per client (for example one for the Bob bot) so that each can be revoked on its own.

A key looks like `remy_…`. It is **shown once**, at creation: Remy stores only a SHA-256 hash. If it is lost, create another and revoke the old one.

### With the CLI

The CLI works directly on the database, needs no admin key and no running service, and is the simplest way to start:

```sh
docker compose exec remy remy user create alice --timezone Europe/Paris --lang fr --label bob
docker compose exec remy remy user list
docker compose exec remy remy key create alice --label strava-sync
docker compose exec remy remy key list alice
docker compose exec remy remy key revoke 3
```

A revoked key stops working at once and is kept in the list for the record.

### With the admin API

Set `REMY_ADMIN_KEY` and call the admin routes with it:

| Call | Purpose |
|---|---|
| `POST /v1/admin/users` | `{name, timezone, lang}`; returns the user and their first key. `409` if the name is taken. |
| `GET /v1/admin/users` | List users. |
| `GET /v1/admin/users/{id}/keys` | List a user's keys (prefix, label, revoked or not). |
| `POST /v1/admin/users/{id}/keys` | `{label}`; returns a new key, shown once. |
| `POST /v1/admin/keys/{id}/revoke` | Revoke a key. |

```sh
curl -s -X POST -H "Authorization: Bearer $REMY_ADMIN_KEY" -H "Content-Type: application/json" \
  http://localhost:18100/v1/admin/users -d '{"name": "alice", "timezone": "Europe/Paris", "lang": "fr"}'
```

The admin key manages accounts only. It **cannot** read anybody's meals, workouts or profile.

User names are 1–64 characters: letters, digits, `_`, `.` or `-`, starting with a letter or digit.

## Database and migrations

The schema is managed by Alembic, and the migrations ship inside the package.

- **SQLite** (default) needs nothing: the file lives in `/data/remy.db` in the container. Foreign keys are enforced.
- **Postgres** works through `DATABASE_URL=postgresql+psycopg://…` with the `postgres` extra (`pip install "remy[server,postgres]"`). The Docker image includes the driver `[Since v0.4.0]`; earlier images do not. Postgres support has also had less testing than SQLite so far.
- **Migrations run at startup** by default. To run them yourself, for example before rolling out a new version on several replicas, set `REMY_AUTO_MIGRATE=false` and run `remy db upgrade`.

## Importing from Bob

`[Since v0.4.0]` `remy import bob <state file> --user <name> [--dry-run]` and `POST /v1/me/import/bob`: see [[Bob integration|Bob-integration]].

## Backups

- **SQLite**: copy the database with SQLite's online backup, which is safe while Remy runs: `docker compose exec remy python -c "import sqlite3; s=sqlite3.connect('/data/remy.db'); d=sqlite3.connect('/data/backup.db'); s.backup(d)"`, then copy `backup.db` out. Or stop the container and copy the volume.
- **Postgres**: `pg_dump`.

The database holds health data (weight, meals): store backups accordingly. Remy never logs request bodies or query strings.

## Upgrading

Pull the new image tag, restart, and the migrations run at startup. Back up first before a minor version (while Remy is below 1.0, a minor version may include breaking changes, listed in the release notes).
