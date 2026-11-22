# Library

`[Since v0.2.0]` The `remy` package is the pure computation core. It imports no web code and depends only on pydantic, so a client can embed it directly. The HTTP service is built on top of it.

```sh
uv add "remy @ git+https://github.com/Constantin-Hentgen/Remy"
```

`[Changed in v0.7.0]` The library shrank with the service: `remy.slots`, `remy.energy`, `remy.checks`, `remy.summary` and `remy.off` are gone.

## Modules

| Module | What it does |
|---|---|
| `remy.foods` | The Ciqual 2020 table (2,298 foods, values per 100 g, French and English names) and food search. |
| `remy.nutrients` | Nutrients of a meal from `[{food_code \| food_query, grams}]`. |
| `remy.suggestions` | `[Since v0.7.0]` The suggestion request and answer models, and `check`, which computes a drafted recipe's nutrients from Ciqual. It does not call a model; the service does (`remy.service.chef`). |

## Example

```python
from remy import foods
from remy.nutrients import compute

foods.search("riz blanc cuit", limit=3)          # candidates, best first

meal = compute([
    {"food_query": "pâtes cuites", "grams": 250},
    {"food_code": "26039", "grams": 100},         # a code wins over a query
])
meal.totals.kcal                                   # 426
meal.warnings                                      # unknown foods, invalid weights
```

## Food search

Search ignores case, accents and simple plurals, treats « œ » as « oe », and drops stopwords. Foods whose name starts with the main word come first, because Ciqual names put the food first and its preparation after ("Riz blanc, cuit, non salé"). `lang` is `fr` or `en`; every food has both names. Search ranks a plain food above a compound that merely starts with the same word ("pomme" finds an apple before "Pomme de terre"), prefers Ciqual's "aliment moyen" entries on ties, and rewrites "jambon blanc" and "fromage râpé" to Ciqual's wording. English word order is not handled specially, so "boiled egg" may rank worse than "egg boiled".

Remy returns candidates and the client picks one. Send short, generic descriptions ("blanc de poulet cuit"), then pass the chosen `code` back.

## Meal nutrients

- A `food_code` wins over a `food_query`. A query alone takes the best search match.
- Each item must weigh more than 0 g and at most **2,000 g**, so a mistaken weight cannot inflate a total.
- A problem with one item becomes a warning and the rest of the meal is still computed: `unknown_food_code`, `no_match` or `invalid_grams`.
- An unknown value in Ciqual stays unknown (`null`) for the item and counts as zero in totals.
