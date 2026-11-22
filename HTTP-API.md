# HTTP API

`[Changed in v0.7.0]` Remy's HTTP service is stateless. The authoritative reference is the OpenAPI document the service serves itself: `GET /openapi.json`, with interactive docs at `/docs`. This page explains how the pieces fit together.

## Authentication

Every `/v1` route needs the service's key, apart from `GET /health` (no key; answers `{"status": "ok", "version": "…"}`).

```
Authorization: Bearer <REMY_API_KEY>
```

There is one key for the whole service, set with `REMY_API_KEY`. If it is not set, every `/v1` call is refused with `401`: suggestions spend the operator's Anthropic credit, so an open service is never the default. A missing or wrong key is `401`; invalid input is `422`. Error bodies are `{"detail": …}`.

## Suggestions

`POST /v1/suggest` `[Since v0.7.0]`

```json
{
  "pantry": "4 oeufs, 200 g de riz, épinards, feta, une boîte de thon",
  "pantry_only": false,
  "meal": "dinner",
  "servings": 2,
  "count": 3,
  "target": {"kcal": 700, "protein_g": 35},
  "notes": "sortie longue demain, 20 minutes maximum",
  "lang": "fr"
}
```

| Field | Meaning |
|---|---|
| `pantry` | What you have, in free text (required, up to 2,000 characters). |
| `pantry_only` | `true`: use only the pantry plus water, salt, pepper, oil and dried spices. `false` (default): a few extra ingredients may be suggested; they come back marked as missing. |
| `meal` | `breakfast`, `lunch`, `dinner` or `snack`. |
| `servings` | 1 to 12 (default 1). |
| `count` | How many recipes, 1 to 5 (default 3). |
| `target` | What one serving should bring: `kcal`, `protein_g`, `carbs_g`, `fat_g`, all optional. |
| `notes` | Anything else: time, equipment, dislikes, training context (up to 1,000 characters). |
| `lang` | `fr` (default) or `en`: the language of the recipes. |

The answer has `recipes`, `target` (echoed) and `model`. Each recipe:

| Field | Meaning |
|---|---|
| `name`, `summary`, `minutes`, `servings`, `steps` | The dish, as drafted. |
| `ingredients` | `name`, `grams`, `on_hand`, and, when matched, `food_code`, `food_name` and `nutrients` (the Ciqual food used and its nutrients for that weight). |
| `totals`, `per_serving` | Nutrients of the whole recipe and of one serving, computed from Ciqual. |
| `missing` | Ingredients you do not have. |
| `unmatched` | Ingredients left **out** of the numbers: no Ciqual food matched, or an absurd weight (over 2,000 g). Treat the totals as a lower bound when this is not empty. |

How it works: Claude drafts the recipes and, for each ingredient, a weight and a short Ciqual-style description ("riz blanc cru"). Remy matches that description in Ciqual and does the arithmetic. The model is told never to state nutrient numbers, and none of its numbers is used.

Errors: `503` when `ANTHROPIC_API_KEY` is not set on the server, or when the model cannot answer (it declined, the answer was incomplete, or it could not be reached). The call can take up to a minute; set a generous client timeout.

## Foods and nutrients

| Call | Purpose |
|---|---|
| `GET /v1/foods?q=riz blanc cuit&limit=5&lang=fr` | Candidate Ciqual foods, best first, with values per 100 g. `lang` is `fr` (default) or `en`. |
| `POST /v1/nutrients` | Computes `{"items": [{"food_code" \| "food_query", "grams"}], "lang": "fr"}` and returns `items`, `totals` and `warnings` (`unknown_food_code`, `no_match`, `invalid_grams`). |

A `food_code` wins over a `food_query`; a query alone takes the best search match. See [[Foods]].

## Example with curl

```sh
KEY=…    # REMY_API_KEY
curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  http://localhost:18100/v1/suggest \
  -d '{"pantry": "4 oeufs, riz, épinards", "meal": "dinner", "servings": 2}'

curl -s -H "Authorization: Bearer $KEY" "http://localhost:18100/v1/foods?q=riz+blanc+cuit&limit=3"
```

## Python client

`pip install "remy[client]"` gives `RemyClient`, one method per endpoint, returning the same pydantic models the service uses.

```python
from remy.client import RemyClient, RemyError

with RemyClient("http://remy:8000", api_key=KEY) as remy:   # default timeout: 180 s
    out = remy.suggest("4 oeufs, riz, épinards", meal="dinner", servings=2, target={"kcal": 700})
    for recipe in out.recipes:
        print(recipe.name, recipe.per_serving.kcal, recipe.unmatched)
    remy.foods("riz blanc cuit", lang="fr", limit=3)
    remy.nutrients([{"food_code": "9104", "grams": 200}])
```

`[Since v0.7.0]` A non-2xx answer raises `RemyError(status_code, detail)`.

## From a terminal

`[Since v0.7.0]` Without running the service: `ANTHROPIC_API_KEY=… remy suggest "4 eggs, rice, spinach" --servings 2 --kcal 700 --lang en`. Other options: `--meal`, `--count`, `--protein`, `--notes`, `--pantry-only`.

## Removed in v0.7.0

`/v1/me/*` (profile, meals, workouts, days, weeks, slot checks, recipes, import), `/v1/admin/*`, and `GET /v1/foods/barcode/{barcode}`, along with the `source` parameter of food search.
