# Configuration

`[Since v0.1.0]` Remy reads its configuration from environment variables. They are documented in [`.env.example`](https://github.com/Constantin-Hentgen/Remy/blob/main/.env.example). Every variable is optional, and an **empty value counts as unset**. This matters because Portainer and `docker compose` interpolation pass `VAR=` for blank fields, and those must fall back to the default.

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | In Docker: `sqlite:////data/remy.db`; outside Docker: `sqlite:///./data/remy.db` | SQLAlchemy URL. Postgres works too: `postgresql+psycopg://user:password@host:5432/remy`. |
| `REMY_ADMIN_KEY` | *(unset)* | Bearer key with admin rights: creating users and their API keys. Unset means no admin access over HTTP. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. |
| `REMY_AUTO_MIGRATE` | `true` | `[Since v0.3.0]` Apply database migrations at startup. Set to `false` to run `remy db upgrade` yourself. |
| `REMY_OFF_ENABLED` | `true` | `[Since v0.5.0]` Look products up on Open Food Facts by barcode. Only the barcode is sent, with a generic User-Agent. `false` makes no outbound request at all; products already cached still work. See [[Foods]]. |
| `REMY_OFF_BASE_URL` | `https://world.openfoodfacts.org` | `[Since v0.5.0]` Open Food Facts server. |
| `REMY_OFF_CACHE_DAYS` | `30` | `[Since v0.5.0]` Days a cached product is trusted before it is fetched again. An unknown barcode is remembered for one day. |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. |
| `REMY_PORT` | `18100` | Host port published by `docker-compose.yml`. The container listens on 8000. |

## Docker Compose

```sh
cp .env.example .env    # optional
docker compose up -d
curl http://localhost:18100/health    # {"status": "ok", "version": "…"}
```

`[Since v0.3.0]` Instead of building from source, you can use the published image `ghcr.io/constantin-hentgen/remy:<version>`; see [[Administration]].

The SQLite database lives in the named volume `remy-data`, mounted at `/data`. The container runs as a non-root user and has a healthcheck on `/health`.

## Logging

Logs go to stdout, one line per event. Each request is logged with its method, path, status and duration. Query strings and bodies are **never** logged, because they can carry health data, and for the same reason uvicorn's access log is disabled. `[Since v0.5.0]` The HTTP client's own request log is silenced too, because Open Food Facts URLs carry barcodes.
