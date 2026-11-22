# Configuration

`[Changed in v0.7.0]` Remy reads its configuration from environment variables, documented in [`.env.example`](https://github.com/Constantin-Hentgen/Remy/blob/main/.env.example). Every variable is optional, and an **empty value counts as unset**: Portainer and `docker compose` interpolation pass `VAR=` for blank fields, and those fall back to the default.

| Variable | Default | Meaning |
|---|---|---|
| `REMY_API_KEY` | *(unset)* | The Bearer key every `/v1` call must send. **Set it**: unset, `/v1` refuses every call. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. |
| `ANTHROPIC_API_KEY` | *(unset)* | Anthropic API key for recipe suggestions. Unset: `POST /v1/suggest` answers `503`; food search and nutrients still work. |
| `REMY_MODEL` | `claude-opus-5-5` | The Claude model that drafts the recipes. |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. |
| `REMY_PORT` | `18100` | Host port published by `docker-compose.yml`. The container listens on 8000. |

Removed in v0.7.0: `DATABASE_URL`, `REMY_ADMIN_KEY`, `REMY_AUTO_MIGRATE`, `REMY_OFF_ENABLED`, `REMY_OFF_BASE_URL`, `REMY_OFF_CACHE_DAYS`. They are ignored if still set.

## Docker Compose

```sh
cp .env.example .env    # set REMY_API_KEY and ANTHROPIC_API_KEY
docker compose up -d
curl http://localhost:18100/health    # {"status": "ok", "version": "…"}
```

Instead of building from source, use the published image `ghcr.io/constantin-hentgen/remy:<version>`; see [[Administration]]. There is no volume: Remy writes nothing. The container runs as a non-root user and has a healthcheck on `/health`.

## Logging

Logs go to stdout, one line per event. Each request is logged with its method, **route pattern**, status and duration, for example `POST /v1/suggest -> 200 (8200 ms)`. Query strings, bodies and path values are **never** logged, because they can carry what someone has in their kitchen, and for the same reason uvicorn's access log is disabled and the HTTP clients' own request logs (including the Anthropic SDK's) are held at WARNING.
