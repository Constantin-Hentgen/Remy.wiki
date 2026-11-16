# Remy

Named after Remy, the rat chef of *Ratatouille*, who knows exactly what goes into every dish.

**Remy is a self-hosted nutrition tracker for endurance athletes.** It:

- looks foods up in an open composition table (Ciqual 2020, ANSES), in Open Food Facts by barcode `[Since v0.5.0]`, and in the user's own recipes `[Since v0.5.0]`;
- computes the nutrients of a meal from `[{food, grams}]`;
- keeps a per-user meal log and profile;
- computes the daily **energy balance against training**: intake versus basal metabolism × daily activity, plus the calories of the day's workouts;
- flags log inconsistencies (the same dish logged twice, a missing lunch) and nutrition anomalies (low protein, few carbs on a run day).

You can use it as a **Python library** (the pure computation core, with no web or database dependency) or as an **HTTP service** (FastAPI, SQLite by default, Postgres through `DATABASE_URL`).

## Division of labour: no LLM inside

Remy is deterministic. It never guesses.

| Client (e.g. the Bob bot and its LLM) | Remy |
|---|---|
| Understands free text ("I ate a box of chili") | — |
| Turns it into structured items: `[{food, grams}]` | Returns candidate foods for each `food` query |
| Picks the right food, estimates portions | Computes nutrients from the composition table |
| Decides what to do with a possible duplicate | Stores the meal and returns a `possible_duplicate` hint |
| Phrases advice for the athlete | Computes needs and balance, and flags log issues and anomalies |
| Pushes workouts (from Strava, Dreeve…) | Adds the workout calories to the day's needs |

## Status

`[Since v0.3.0]` (import from Bob: v0.4.0; Open Food Facts and recipes: v0.5.0) Remy is usable as a Python library (see [[Library]]) and as an HTTP service with users, API keys, a persistent meal log and day/week views (see [[HTTP API|HTTP-API]]), published as a Docker image on GHCR. The roadmap is on the [project board](https://github.com/users/Constantin-Hentgen/projects/15):

1. Scaffold (done, v0.1.0).
2. Core library ported from Bob: Ciqual search, nutrient computation, energy needs, log issues, anomalies (done, v0.2.0).
3. HTTP API v1: users and API keys, persistence, migrations, OpenAPI, typed client, Docker image on GHCR (done, v0.3.0).
4. Import of Bob's existing meal log and profile, then the "Bob integration" page (done, v0.4.0).
5. Open Food Facts, then recipes as foods (done, v0.5.0).

## Pages

- [[Library]]: the Python computation core, its rules and thresholds.
- [[Foods]]: Ciqual, Open Food Facts barcodes, recipes, food codes and attribution.
- [[HTTP API|HTTP-API]]: authentication, endpoints, examples and the Python client.
- [[Bob integration|Bob-integration]]: what replaces each Bob tool and command, the shared stack, the one-shot import.
- [[Administration]]: users and API keys, the `remy` command, migrations, backups, the Docker image.
- [[Configuration]]: environment variables and Docker Compose.
- [[Data sources and licences|Data-sources-and-licences]]: where the numbers come from, and how to credit them.
