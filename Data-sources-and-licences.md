# Data sources and licences

The Remy code is under the [MIT licence](https://github.com/Constantin-Hentgen/Remy/blob/main/LICENSE). Each dataset keeps its own licence, listed in [`NOTICE`](https://github.com/Constantin-Hentgen/Remy/blob/main/NOTICE).

## Ciqual 2020 (ANSES)

- **What:** the French food composition table. Remy embeds a reduced extract with, per 100 g: energy (kcal), protein, carbohydrates, fat, sugars, fibre and salt, and the French and English names.
- **Source:** ANSES, *Table de composition nutritionnelle des aliments Ciqual 2020*. See [ciqual.anses.fr](https://ciqual.anses.fr/) and the [data.gouv.fr dataset](https://www.data.gouv.fr/fr/datasets/table-de-composition-nutritionnelle-des-aliments-ciqual-2020/).
- **Licence:** [Licence Ouverte / Open Licence 2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Reuse and redistribution are allowed, including commercially, **provided the source is credited**: "Ciqual 2020, ANSES".

## Open Food Facts

`[Changed in v0.7.0]` Removed. Between v0.5.0 and v0.6.0 Remy looked packaged products up by barcode and cached them (ODbL). v0.7.0 does neither; a v0.6.0 database that still holds that cache is not read.

## What leaves your server

`[Since v0.7.0]` Remy makes one kind of outbound call: **suggestions go to the Anthropic API.** Each `POST /v1/suggest` sends the request's `pantry`, `meal`, `servings`, `count`, `target`, `notes` and language, wrapped in Remy's instructions. Nothing else is sent: no identity, no history, since Remy has none. Anthropic's own terms and retention apply to those requests; see its documentation. Without `ANTHROPIC_API_KEY`, nothing leaves the server. Remy does not log the contents of requests.

## Values are estimates

Composition tables give average values for a generic food, and the weights of a suggested recipe are the model's estimates. Treat totals as estimates good to roughly ±10–20 %. They are useful for planning, not for clinical precision.
