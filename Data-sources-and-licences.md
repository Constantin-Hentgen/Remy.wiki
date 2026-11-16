# Data sources and licences

The Remy code is under the [MIT licence](https://github.com/Constantin-Hentgen/Remy/blob/main/LICENSE). Each dataset keeps its own licence, listed in [`NOTICE`](https://github.com/Constantin-Hentgen/Remy/blob/main/NOTICE).

## Ciqual 2020 (ANSES)

- **What:** the French food composition table. Remy embeds a reduced extract with, per 100 g: energy (kcal), protein, carbohydrates, fat, sugars, fibre and salt.
- **Source:** ANSES, *Table de composition nutritionnelle des aliments Ciqual 2020*. See [ciqual.anses.fr](https://ciqual.anses.fr/) and the [data.gouv.fr dataset](https://www.data.gouv.fr/fr/datasets/table-de-composition-nutritionnelle-des-aliments-ciqual/).
- **Licence:** [Licence Ouverte / Open Licence 2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Reuse and redistribution are allowed, including commercially, **provided the source is credited**: "Ciqual 2020, ANSES".
- **Status:** `[Since v0.2.0]` shipped with Remy, 2,298 foods.

## Open Food Facts

`[Changed in v0.5.0]` Now available.

- **What:** packaged products, looked up by barcode on demand and cached in Remy's database. See [[Foods]].
- **Licence:** the database is under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), individual contents under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/), and images under CC BY-SA 3.0 (Remy stores no images). Remy's cache is a derivative database and stays under ODbL: if you share it, share it under the same terms.
- **Credit:** every Open Food Facts food comes with an `attribution` field, "Open Food Facts contributors, ODbL 1.0 (database), DbCL 1.0 (contents). https://world.openfoodfacts.org/". Show it where you show the product.
- **Use of the API:** only the barcode is sent, with a generic User-Agent and at most 60 requests a minute. `REMY_OFF_ENABLED=false` turns lookups off; see [[Configuration]].
- **Quality:** values are entered by contributors and can be wrong or incomplete. A product without an energy value is not used.

## Recipes

`[Since v0.5.0]` A recipe's values come from its ingredients (Ciqual and Open Food Facts), so each ingredient keeps its own source and licence. Recipes are the user's own data and are never shared.

## Values are estimates

Composition tables give average values for a generic food, and the portion weights come from the client, often estimated. Treat totals as estimates good to roughly ±10–20 %. They are useful for trends and balance, not for clinical precision.
