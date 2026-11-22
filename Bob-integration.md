# Bob integration

`[Changed in v0.7.0]` How the Telegram bot **Bob** (formerly Running Coach) uses Remy. Until v0.6.0 Remy took over Bob's meal log, profile and energy balance, with a one-shot import of Bob's history. Since v0.7.0 Remy keeps nothing, so none of that exists: Bob keeps its own state, and calls Remy for two things.

## What Bob calls

| Need | Call |
|---|---|
| "What can I cook with this?" | `POST /v1/suggest` with the pantry Bob read from the chat or its own stock, plus the meal, servings, target and notes (for instance tomorrow's training). Bob shows the recipes and their `per_serving` nutrients. |
| Find a food, or compute a list of weighed foods | `GET /v1/foods` and `POST /v1/nutrients`, as before. Same Ciqual codes. |

All calls send `Authorization: Bearer <REMY_API_KEY>`. With the Python client (`pip install "remy[client]"`), each is one `RemyClient` method; see [[HTTP API|HTTP-API]].

Bob decides what to do with the answer: it can show the recipes, let the athlete pick one, and log the chosen dish in its own state with the nutrients Remy returned. Remy never stores which one was chosen. Anything in `unmatched` should be mentioned to the athlete, since the totals are then a lower bound.

## What no longer exists

If Bob still calls these, they answer `404`:

- `/v1/me/profile`, `/v1/me/meals`, `/v1/me/workouts`, `/v1/me/days/…`, `/v1/me/weeks/…`, `/v1/me/slot-checks/…`, `/v1/me/recipes` and `/v1/me/import/bob`;
- `/v1/admin/…` and per-user API keys;
- `GET /v1/foods/barcode/{barcode}`.

The meal log, daily balance, duplicate detection and anomalies were removed with them. If Bob needs any of that, it has to keep it itself, as it did before Remy.

## Deploying both in one stack

Put both services on the same Docker network and let Bob reach Remy by service name, with the key in Bob's environment:

```yaml
services:
  remy:
    image: ghcr.io/constantin-hentgen/remy:0.7.0
    environment:
      REMY_API_KEY: ${REMY_API_KEY}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
  bob:
    # …
    environment:
      REMY_URL: http://remy:8000
      REMY_API_KEY: ${REMY_API_KEY}
```

Remy has no volume. Bob's own `/data` volume is untouched.
