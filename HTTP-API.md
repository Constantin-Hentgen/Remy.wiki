# HTTP API

`[Since v0.3.0]` Remy's HTTP service wraps the [[Library]] with users, a persistent meal log and day/week views. The authoritative reference is the OpenAPI document the service serves itself: `GET /openapi.json`, with interactive docs at `/docs`. This page explains how the pieces fit together.

## Authentication

Every `/v1` route needs a Bearer key, apart from `GET /health` (no key, answers `{"status": "ok", "version": "…"}` after checking the database).

```
Authorization: Bearer remy_…
```

| Key | Can | Cannot |
|---|---|---|
| **User API key** (`remy_…`) | Everything under `/v1/me`, plus `GET /v1/foods`, `GET /v1/foods/barcode/…` and `POST /v1/nutrients`. Sees only their own data. | Manage accounts. |
| **Admin key** (`REMY_ADMIN_KEY`) | Everything under `/v1/admin`: create users and keys. | Read or write anyone's meals, workouts or profile. |

Errors: `401` for a missing, unknown or revoked key; `403` when a key that is not the admin key hits an admin route (the admin key on a user route is `401`: it is not a user key); `404` for something that is not yours; `422` for invalid input. Error bodies are `{"detail": …}`. See [[Administration]] to create users and keys.

## Conventions

- **Dates** are the user's **local** dates. Wherever a date is expected (path or query), `today` and `yesterday` work too, evaluated in the user's time zone.
- **Time zones** are IANA names (`Europe/Paris`, `America/New_York`), set per user. A meal's `at` without an offset is local time; with an offset it is converted. Meals are stored with their local date, time and slot.
- **Languages**: `fr` or `en`, per user, overridable with `?lang=` on foods and day/week views. Finding messages come in the chosen language. `[Changed in v0.6.0]` Every Ciqual food has an English name; before v0.6.0, English fell back to French. Open Food Facts products and recipes keep the single name they were given.
- **Idempotency**: `external_id` on meals and workouts lets a client retry or re-push safely.
- **Nothing is guessed**: unknown foods and absurd weights come back as `warnings`, not as invented numbers.

## Endpoints

### Foods and nutrients

| Call | Purpose |
|---|---|
| `GET /v1/foods?q=riz blanc cuit&limit=5` | Candidate foods, best first, with values per 100 g. The client picks one and sends its `code` back. `[Since v0.5.0]` `source=ciqual` (default), `off`, `recipe` or `all`. |
| `GET /v1/foods/barcode/{barcode}` | `[Since v0.5.0]` A packaged product from Open Food Facts, code `off:<barcode>`. `404` unknown, `503` unreachable. |
| `POST /v1/nutrients` | Computes `[{food_code \| food_query, grams \| portions}]` without storing anything. Returns items, totals and warnings (`unknown_food_code`, `no_match`, `invalid_grams`; `[Since v0.5.0]` `no_portion`, `source_unavailable`). |

`[Since v0.5.0]` Food codes: Ciqual codes are digits, Open Food Facts products are `off:<barcode>`, recipes are `recipe:<id>`. Items may give `portions` instead of `grams` for a recipe. See [[Foods]].

### Recipes

`[Since v0.5.0]` A user's dishes, stored as foods and logged by portion. See [[Foods]] for the body and rules.

| Call | Purpose |
|---|---|
| `POST /v1/me/recipes` | Creates a recipe (`201`); the same `external_id` again updates it (`200`). |
| `GET /v1/me/recipes?external_id=…` | Your recipes. |
| `GET /v1/me/recipes/{id}` | One recipe, with totals, per portion and per 100 g. |
| `PUT /v1/me/recipes/{id}` | Replaces a recipe. Past meals keep their values. |
| `DELETE /v1/me/recipes/{id}` | Removes a recipe and returns it. |

### Profile

| Call | Purpose |
|---|---|
| `GET /v1/me/profile` | Weight, height, birth year, sex, activity factor, time zone, language, goals, the `missing` fields, BMR and rest-day needs. |
| `PUT /v1/me/profile` | Replaces the profile: omitted fields are cleared (time zone and language are kept). |
| `PATCH /v1/me/profile` | Changes only the fields sent; an explicit `null` clears one. |

Energy needs are computed only once `weight_kg`, `height_cm`, `birth_year` and `sex` are all set (`sex` also accepts `homme`/`femme`/`m`/`f`). Before that the day views report `missing_profile` and no balance.

### Meals

| Call | Purpose |
|---|---|
| `POST /v1/me/meals` | Logs a meal. Always stored. Returns `meal`, `created`, `possible_duplicate` and `warnings`. |
| `GET /v1/me/meals?from=…&to=…` | Meals between two local dates, inclusive, oldest first (default: today; at most 366 days). |
| `GET /v1/me/meals/{id}` | One meal. |
| `PATCH /v1/me/meals/{id}` | Corrects text, time, slot, foods or flags; sending `items` recomputes the nutrients. |
| `DELETE /v1/me/meals/{id}` | Removes a meal and returns it. |

Body of `POST /v1/me/meals`:

```json
{
  "text": "oatmeal with banana",
  "at": "2026-11-14T08:15:00",
  "items": [{"food_query": "flocons d'avoine", "grams": 60}, {"food_code": "13005", "grams": 120}],
  "nutrients": null,
  "slot": null,
  "repeat": false,
  "skipped": false,
  "external_id": "telegram-1234"
}
```

- With `items`, the nutrients are **computed** from the table. `nutrients` is only a client estimate, used when no item matches.
- `slot` defaults to the slot of the local time: breakfast until 10:30, lunch until 15:30, snack until 17:30, dinner after.
- `repeat: true` says "I really did eat the same dish again", so it is not flagged as a duplicate.
- `skipped: true` records "I skipped this meal": it counts for the missing-meal checks and adds no energy.
- A meal more than 5 minutes in the future is refused with `422`: the log records what was eaten.
- **Duplicates are hints, not refusals.** If the same dish was logged within 3 hours, the meal is stored anyway and `possible_duplicate` points at the other one. The client decides whether to keep both or `DELETE` one.
- Posting the same `external_id` again returns the stored meal with `created: false` and status `200`.

### Workouts

Remy talks to no tracker (Strava, Dreeve…). Clients push the sessions.

| Call | Purpose |
|---|---|
| `POST /v1/me/workouts` | `{date, kind, kcal?, km?, minutes?, external_id?}`. With an `external_id`, posting it again **updates** the stored workout. |
| `GET /v1/me/workouts?from=…&to=…` | Workouts between two dates (default: today). Each has `kcal_counted`, the energy used in the day's needs. |
| `DELETE /v1/me/workouts/{id}` | Removes a workout. |

Counted energy: the device's `kcal` if given, else `km` × weight × 1 kcal/kg/km, else 0. A duration alone adds nothing.

### Days and weeks

| Call | Purpose |
|---|---|
| `GET /v1/me/days/{date}` | Totals, needs (BMR, daily life, workouts), balance, protein and carbs in g/kg against the endurance ranges, log issues, anomalies, plus the day's meals and workouts. |
| `GET /v1/me/weeks/{date}` | The 7 days ending on `date`, with averages over the well-logged days (at least 2 meals). Ask for `yesterday` for a week of complete days. |

**Findings** (`log_issues` and `anomalies`) are structured: `code`, `date`, `slot`, `meal_ids`, `values` and a `message` in the user's language. Codes:

- log issues: `duplicate_meal`, `two_full_meals`, `no_trace`;
- anomalies: `missing_meal`, `skipped_meal`, `light_meal`, `low_intake`, `high_intake`, `low_protein`, `low_carbs_workout_day`.

Clients can show the `message` as is, or branch on `code` and `values` to word it themselves. Thresholds are listed in [[Library]]. While the day is not over, a main meal is only reported missing once its time has passed.

### Slot checks

Remy only stores *what a client already asked*, so it does not nag twice; when to ask stays the client's decision.

| Call | Purpose |
|---|---|
| `GET /v1/me/slot-checks/{date}/{slot}` | Status for `breakfast`, `lunch`, `snack`, `dinner` or `day` (the whole-day recap); `null` if nothing recorded. |
| `PUT /v1/me/slot-checks/{date}/{slot}` | `{"status": "asked" \| "answered" \| "skipped" \| "checked"}`. |

### Import

`[Since v0.4.0]` `POST /v1/me/import/bob` takes the content of Bob's state file as the body (`?dry_run=true` previews) and imports its meals, profile and meal checks. It is idempotent. Returns counts and a list of unreadable entries. See [[Bob integration|Bob-integration]].

## Example with curl

```sh
KEY=remy_…    # a user's API key
curl -s -H "Authorization: Bearer $KEY" "http://localhost:18100/v1/foods?q=riz%20blanc%20cuit&limit=3"

curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  http://localhost:18100/v1/me/meals \
  -d '{"text": "riz et poulet", "items": [{"food_query": "riz blanc cuit", "grams": 200}, {"food_query": "blanc de poulet", "grams": 150}]}'

curl -s -H "Authorization: Bearer $KEY" http://localhost:18100/v1/me/days/today
```

## Python client

`[Since v0.3.0]` `pip install "remy[client]"` gives `RemyClient`, one method per endpoint, returning the same pydantic models the service uses.

```python
from remy.client import RemyClient, RemyError

remy = RemyClient("http://remy:8000", api_key="remy_…")
remy.patch_profile(weight_kg=70, height_cm=178, birth_year=1990, sex="male")
logged = remy.log_meal(text="riz et poulet", items=[{"food_query": "riz blanc cuit", "grams": 200}])
if logged.possible_duplicate:
    ...  # ask the user, or remy.delete_meal(logged.meal.id)
day = remy.day("today")
for finding in day.anomalies:
    print(finding.code, finding.message)
```

A non-2xx answer raises `RemyError(status_code, detail)`.

## Division of labour

Remy has no LLM. The **client** understands the user's words, turns them into `[{food, grams}]`, picks among candidate foods, estimates portions, decides what to do with a possible duplicate, and words the advice. **Remy** looks foods up, does the arithmetic, stores the log, computes needs and balance, and flags problems with stable codes.
