# Administration

`[Changed in v0.7.0]` Running Remy: the Docker image, the `remy` command and upgrading. Remy keeps no data, so there is nothing to back up and no migration to run.

## Docker image

Each release publishes `ghcr.io/constantin-hentgen/remy` with the tags `X.Y.Z` and `latest`. The package must be public so that Portainer and `docker pull` need no credentials (repository **Packages** settings on GitHub). Pin a version tag in production rather than `latest`.

```yaml
services:
  remy:
    image: ghcr.io/constantin-hentgen/remy:0.7.0
    restart: unless-stopped
    environment:
      REMY_API_KEY: ${REMY_API_KEY}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
    ports:
      - "18100:8000"
```

The variables are listed in [[Configuration]]. The container runs as a non-root user and has a healthcheck on `/health`.

## The `remy` command

| Command | What it does |
|---|---|
| `remy serve [--host H] [--port P]` | Runs the HTTP service (the Docker image's default command). |
| `remy suggest "<pantry>" [options]` | Prints recipe suggestions in the terminal; needs `ANTHROPIC_API_KEY`. See [[HTTP API|HTTP-API]]. |

## Cost and privacy

Each suggestion is one request to the Anthropic API, billed to the key in `ANTHROPIC_API_KEY`. Because `REMY_API_KEY` is the only protection, keep it secret and give each client the same key only if you trust it. Only the pantry, meal, servings, target and notes of a request are sent to Anthropic; see [[Data sources and licences|Data-sources-and-licences]].

## Upgrading from v0.6.0

v0.7.0 is a breaking change.

1. Set `REMY_API_KEY` and, for suggestions, `ANTHROPIC_API_KEY` in the stack.
2. Remove `DATABASE_URL`, `REMY_ADMIN_KEY`, `REMY_AUTO_MIGRATE` and `REMY_OFF_*`; they are ignored.
3. The old `remy-data` volume is no longer used. Remy does not touch it. Keep it until you are sure you do not need the old meal log, then remove it yourself.
4. Clients that call `/v1/me/*`, `/v1/admin/*` or the barcode route get `404`. See [[Bob integration|Bob-integration]].
