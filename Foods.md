# Foods

`[Since v0.5.0]` A meal item names a food by its **code**. Remy knows three kinds of foods, all with values per 100 g, and computes every one the same way.

| Source | Code | Where it comes from | Who sees it |
|---|---|---|---|
| **Ciqual 2020** | `13005` (digits) | The table shipped with Remy: 2,298 generic foods. | Everyone. |
| **Open Food Facts** | `off:3017620422003` | A packaged product looked up by its barcode, then cached. | Everyone, once looked up. |
| **Recipe** | `recipe:12` | A dish a user saved: ingredients and number of portions. | Only its owner. |

## Searching

`GET /v1/foods?q=…&source=…` (`remy.foods(q, source=…)`):

- `source=ciqual` (default): the Ciqual table only, as before v0.5.0.
- `source=off`: the Open Food Facts products already in the cache. Search never calls Open Food Facts; only a barcode lookup does.
- `source=recipe`: your recipes.
- `source=all`: all three, merged by score; Ciqual comes first on ties.

The brand of a product is searchable too ("nutella", "bonne maman").

Each food comes back with `code`, `name`, `brand`, `source` (`ciqual`, `off` or `recipe`), `per_100g`, `portion_g` (the weight of one portion, for recipes) and `attribution` (the credit to show, for Open Food Facts).

## Open Food Facts: packaged products by barcode

`GET /v1/foods/barcode/{barcode}` (`remy.barcode("3017620422003")`) takes an EAN/UPC barcode, 8 to 14 digits, and returns the product as a food. Log it with its `code`:

```json
{"text": "pain et pâte à tartiner", "items": [{"food_code": "off:3017620422003", "grams": 15}, {"food_code": "7110", "grams": 60}]}
```

| Answer | Meaning |
|---|---|
| `200` | The product, with its values per 100 g. |
| `404` | Open Food Facts does not know the barcode, or the product has no energy value. |
| `422` | Not a barcode. |
| `503` | Open Food Facts cannot be reached (or the lookup is disabled, or the per-minute limit is hit) and the product is not cached. |

How it works:

- **Cache.** A product found is kept in the database for `REMY_OFF_CACHE_DAYS` (30 days by default), then fetched again. An unknown barcode is remembered for one day. If Open Food Facts is down, an expired entry is still served rather than failing.
- **Values.** kcal comes from `energy-kcal_100g`, or from kJ ÷ 4.184; salt from `salt_100g`, or sodium × 2.5. A product with no energy value is not usable and gives `404`. Missing nutrients stay `null`, as with Ciqual.
- **Meals.** An `off:` code is resolved from the cache, or fetched if it is not there yet. If that fails, the item gets the `source_unavailable` warning and the rest of the meal is still computed.
- **Privacy.** Only the barcode leaves the server, with a generic User-Agent (`Remy/<version> (self-hosted nutrition service; …)`), never a user name or key. At most 60 requests a minute. Barcodes are not written to the logs.
- **Turning it off.** `REMY_OFF_ENABLED=false` makes no outbound request at all; products already cached keep working. See [[Configuration]].
- **Licence.** Products come with `attribution`: "Open Food Facts contributors, ODbL 1.0". Show it where you show the product. See [[Data sources and licences|Data-sources-and-licences]].

## Recipes: a dish logged by portion

A recipe is a list of ingredients (Ciqual or Open Food Facts foods, by `food_code` or `food_query`, with grams) and the number of portions it makes. Remy computes it once and stores it as a food, `recipe:<id>`.

```sh
curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  http://localhost:18100/v1/me/recipes \
  -d '{"name": "Chili sin carne", "portions": 4, "yield_g": 1600, "external_id": "groceries:recipe:42",
       "items": [{"food_query": "haricot rouge cuit", "grams": 500}, {"food_query": "riz blanc cuit", "grams": 600},
                 {"food_query": "tomate crue", "grams": 400}]}'
```

| Field | Meaning |
|---|---|
| `name` | Searchable name, up to 120 characters. |
| `items` | Ingredients, as in a meal. |
| `portions` | Portions the dish makes (default 1). |
| `yield_g` | Weight of the cooked dish, if known. Cooking changes the weight (rice absorbs water, sauce reduces), so this gives the right values per 100 g. Default: the weight of the ingredients. |
| `external_id` | Your own id for the recipe (for example the groceries manager's). Posting it again **updates** the recipe instead of creating one. |

The answer is `{recipe, created, warnings}`. The recipe has its `code`, `totals` (the whole dish), `per_portion`, `per_100g`, `weight_g` and `portion_g` (weight ÷ portions). Ingredients that cannot be matched come back as `warnings`; a recipe where **no** ingredient matches is refused with `422`.

Then log it by portion or by weight:

```json
{"text": "chili", "items": [{"food_code": "recipe:12", "portions": 1.5}]}
{"text": "chili", "items": [{"food_code": "recipe:12", "grams": 350}]}
```

`portions` × `portion_g` gives the grams. `portions` on a food without a portion size (a Ciqual or Open Food Facts food) gives the `no_portion` warning: send `grams` instead. When both are sent, `grams` wins.

| Call | Purpose |
|---|---|
| `POST /v1/me/recipes` | Creates a recipe (`201`), or updates the one with the same `external_id` (`200`). |
| `GET /v1/me/recipes?external_id=…` | Your recipes, optionally the one with a given `external_id`. |
| `GET /v1/me/recipes/{id}` | One recipe. |
| `PUT /v1/me/recipes/{id}` | Replaces it. `409` if the `external_id` is already used by another of your recipes. |
| `DELETE /v1/me/recipes/{id}` | Removes it and returns it. |

Rules:

- A recipe belongs to one user: nobody else can see, search or log it (`404`).
- A recipe cannot contain another recipe.
- A meal stores the nutrients computed when it was logged. Editing or deleting a recipe afterwards **never changes past meals**.

Python client: `save_recipe(name, items, portions=…, yield_g=…, external_id=…)`, `recipes(external_id=…)`, `recipe(id)`, `delete_recipe(id)`.

## New warnings

| Code | When |
|---|---|
| `no_portion` | `portions` was sent for a food that has no portion size. |
| `source_unavailable` | An `off:` food is not cached and Open Food Facts cannot be reached. |

They come with the existing `unknown_food_code`, `no_match` and `invalid_grams`.
