# Remy

Named after Remy, the rat chef of *Ratatouille*, who knows exactly what goes into every dish.

**Remy is a stateless nutrition service for endurance athletes.** Tell it what you have to cook and it suggests recipes, with the nutrients of each one computed from an open composition table (Ciqual 2020, ANSES). It stores nothing: no account, no meal log, no tracking over time.

`[Changed in v0.7.0]` Until v0.6.0 Remy was a tracker (users, meal log, energy balance against training). That is gone; see [[Administration]] for what to remove when upgrading.

## What it does

- **Suggests recipes** from your pantry (`POST /v1/suggest`): Claude drafts the dishes and the ingredient weights; Remy computes the nutrients per recipe and per serving from Ciqual. The numbers are never the model's.
- **Looks foods up** in Ciqual (`GET /v1/foods`) and **computes the nutrients** of `[{food, grams}]` (`POST /v1/nutrients`), without any model.

## Division of labour

| The model (Claude) | Remy |
|---|---|
| Invents the recipes and steps | Matches every ingredient in Ciqual |
| Estimates the weight of each ingredient | Computes nutrients per recipe and per serving |
| Chooses what fits the meal, target and notes | Lists the ingredients it could not count, instead of guessing |

## Pages

- [[HTTP API|HTTP-API]]: authentication, suggestions, foods and nutrients, examples and the Python client.
- [[Configuration]]: environment variables and Docker Compose.
- [[Administration]]: the Docker image, upgrading from v0.6.0, running Remy.
- [[Library]]: the Python computation core.
- [[Foods]]: the Ciqual table, codes and search.
- [[Bob integration|Bob-integration]]: using Remy from the Bob bot.
- [[Data sources and licences|Data-sources-and-licences]]: where the numbers come from, and what leaves your server.

The roadmap is on the [project board](https://github.com/users/Constantin-Hentgen/projects/15).
