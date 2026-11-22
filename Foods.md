# Foods

`[Changed in v0.7.0]` Remy knows one source of foods: the **Ciqual 2020** table (ANSES), 2,298 generic foods with, per 100 g, energy (kcal), protein, carbohydrates, fat, sugars, fibre and salt. Before v0.7.0 it also looked up packaged products on Open Food Facts and stored users' recipes; both are gone, because Remy no longer keeps anything.

## Codes

A food code is a Ciqual code, digits only (`9104` is "Riz blanc, cuit, non salé"). `off:<barcode>` and `recipe:<id>` codes no longer exist.

## Searching

`GET /v1/foods?q=…&lang=fr|en&limit=…` (`remy.foods(q, lang=…)`) returns candidates, best first, each with `code`, `name`, `name_fr`, `name_en` and `per_100g`. Ranking is described in [[Library]].

## Packaged products and your own recipes

- **Packaged products:** name the closest Ciqual food ("biscuit sec", "pâte à tartiner"), or give the weight and values yourself in your own code. Remy does not look products up by barcode any more.
- **Your recipes:** nothing is saved. Ask `POST /v1/suggest` for recipes from what you have; each answer carries the nutrients per serving, and you keep what you want. See [[HTTP API|HTTP-API]].

## Matching in suggestions

For each ingredient of a suggested recipe, the model gives a weight and a short French description in Ciqual style ("riz blanc cru", "oeuf cru"); Remy takes the best Ciqual match for it. The match can be wrong (a raw and a cooked version of the same food differ a lot), so the answer shows the `food_name` it used for each ingredient, and ingredients with no match are listed in `unmatched` and left out of the totals rather than guessed.
