# Data sources and licences

The Remy code is under the [MIT licence](https://github.com/Constantin-Hentgen/Remy/blob/main/LICENSE). Each dataset keeps its own licence, listed in [`NOTICE`](https://github.com/Constantin-Hentgen/Remy/blob/main/NOTICE).

## Ciqual 2020 (ANSES)

- **What:** the French food composition table. Remy embeds a reduced extract with, per 100 g: energy (kcal), protein, carbohydrates, fat, sugars, fibre and salt.
- **Source:** ANSES, *Table de composition nutritionnelle des aliments Ciqual 2020*. See [ciqual.anses.fr](https://ciqual.anses.fr/) and the [data.gouv.fr dataset](https://www.data.gouv.fr/fr/datasets/table-de-composition-nutritionnelle-des-aliments-ciqual/).
- **Licence:** [Licence Ouverte / Open Licence 2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Reuse and redistribution are allowed, including commercially, **provided the source is credited**: "Ciqual 2020, ANSES".
- **Status:** the extract arrives with milestone 2.

## Open Food Facts (planned)

- **What:** branded products and barcodes, fetched on demand and cached locally.
- **Licence:** the database is under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), individual contents under the Database Contents License, and images under CC BY-SA 3.0. A local cache is a derivative database and stays under ODbL. Credit: "Open Food Facts contributors".
- **Status:** milestone 5. The design will be discussed in an issue first; it will use a generic User-Agent and respect the API's rate limits.

## Values are estimates

Composition tables give average values for a generic food, and the portion weights come from the client, often estimated. Treat totals as estimates good to roughly ±10–20 %. They are useful for trends and balance, not for clinical precision.
