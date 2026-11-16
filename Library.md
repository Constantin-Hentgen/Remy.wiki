# Library

`[Since v0.2.0]` The `remy` package is the pure computation core. It imports no web or database code and depends only on pydantic, so a client can embed it directly. The HTTP service is built on top of it.

```sh
uv add "remy @ git+https://github.com/Constantin-Hentgen/Remy"
```

## Modules

| Module | What it does |
|---|---|
| `remy.foods` | The Ciqual 2020 table (2,298 foods, values per 100 g) and food search. |
| `remy.nutrients` | Nutrients of a meal from `[{food_code \| food_query, grams}]`. |
| `remy.slots` | Which meal a time of day belongs to, and when each main meal is over. |
| `remy.energy` | Profile, basal metabolism, workouts, daily needs, reference ranges. |
| `remy.checks` | Meals, duplicate detection, log issues and anomalies. |
| `remy.summary` | Day and week summaries. |

## Example

```python
import datetime
from remy import foods, summary
from remy.checks import Meal
from remy.energy import Profile, Workout
from remy.nutrients import compute

foods.search("riz blanc cuit", limit=3)          # candidates, best first

meal = compute([
    {"food_query": "pâtes cuites", "grams": 250},
    {"food_code": "26039", "grams": 100},         # a code wins over a query
])
meal.totals.kcal                                   # 426
meal.warnings                                      # unknown foods, invalid weights

day = datetime.date(2026, 11, 14)
profile = Profile(weight_kg=70, height_cm=178, birth_year=1996, sex="male")
meals = [Meal(id=1, date=day, time=datetime.time(12, 30), text="Pâtes au thon", nutrients=meal.totals)]
workouts = [Workout(date=day, km=10, kcal=650)]

s = summary.day(meals, workouts, profile, day)
s.needs.total_kcal                                 # 2984.5 = 1667.5 × 1.4 + 650
s.balance_kcal                                     # intake minus needs
[f.message("en") for f in s.anomalies]             # ['no breakfast logged', 'no dinner logged']
```

## Food search

Search ignores case, accents and simple plurals, treats « œ » as « oe », and drops stopwords. Foods whose name starts with the main word come first, because Ciqual names put the food first and its preparation after ("Riz blanc, cuit, non salé"). `lang` is `fr` or `en`. `[Since v0.6.0]` Every Ciqual food has an English name, searched and returned with `lang=en` (before, English fell back to French). English word order is not handled specially, so "boiled egg" may rank worse than "egg boiled". `[Since v0.6.0]` Search also ranks a plain food above a compound that merely starts with the same word ("pomme" finds an apple before "Pomme de terre"), prefers Ciqual's "aliment moyen" entries on ties, and rewrites "jambon blanc" and "fromage râpé" to Ciqual's wording.

Remy returns candidates and the client picks one. Send short, generic descriptions ("blanc de poulet cuit"), then pass the chosen `code` back.

## Meal nutrients

- A `food_code` wins over a `food_query`. A query alone takes the best search match.
- Each item must weigh more than 0 g and at most **2,000 g**, so a mistaken weight can't inflate the day.
- A problem with one item becomes a warning and the rest of the meal is still computed: `unknown_food_code`, `no_match` or `invalid_grams`.
- An unknown value in Ciqual stays unknown (`null`) for the item and counts as zero in totals.
- `[Since v0.5.0]` An item can give `portions` instead of `grams`, for a food that has a portion size (`portion_g`, set for recipes): grams = portions × `portion_g`. Otherwise the item gets the `no_portion` warning. When both are given, `grams` wins.
- `[Since v0.5.0]` `compute(items, lang, table=None, resolver=None)`: codes the table does not know (`off:…`, `recipe:…`) are passed to `resolver(code)`, which returns a `Food` or `None`, or raises `FoodUnavailable` (the item then gets `source_unavailable`). The HTTP service uses it for Open Food Facts and recipes; the library alone knows only Ciqual. `remy.off` parses an Open Food Facts product into a `Food` without any network call. See [[Foods]].

## Meal slots

| Slot | Local time | Main meal over at |
|---|---|---|
| `breakfast` | 04:00–10:30 | 10:30 |
| `lunch` | 10:30–15:30 | 15:30 |
| `snack` | 15:30–17:30 | — |
| `dinner` | 17:30–04:00 | 22:30 |

## Energy needs

- **Basal metabolism (BMR):** Mifflin–St Jeor, `10 × kg + 6.25 × cm − 5 × age + 5` for men, `− 161` for women. An incomplete profile gives no needs rather than a guess.
- **Daily life:** BMR × activity factor, **1.4** by default (office work with some walking, training excluded). A profile can override it.
- **Workouts:** the device's calories when given; otherwise 1 kcal per kg per km. A workout with only a duration adds nothing.
- **Reference ranges for endurance athletes:** protein 1.4–1.8 g/kg per day; carbohydrates 5–7 g/kg on training days.

## Findings

Log issues and anomalies are returned as data: a stable `code`, the date, the slot, the meals involved and the numbers behind it. `message("fr")` and `message("en")` give a ready-made sentence; clients are free to phrase their own.

**Log issues** (the log is probably wrong):

| Code | Rule |
|---|---|
| `duplicate_meal` | The same dish logged twice within 3 hours, unless the second is marked `repeat`. |
| `two_full_meals` | Two meals of at least 400 kcal in the same main slot. |
| `no_trace` | A main meal with no entry once its slot is over. |

**Anomalies** (the day's eating is off). Nothing is reported for a day with no entry at all.

| Code | Rule |
|---|---|
| `missing_meal` | A main meal with no entry. |
| `skipped_meal` | A main meal logged as skipped. |
| `light_meal` | A main meal under 250 kcal. |
| `low_intake` / `high_intake` | Intake under 75 % or over 140 % of needs, once two meals are logged. |
| `low_protein` | Under 1.2 g/kg, once two meals are logged. |
| `low_carbs_workout_day` | Under 4 g/kg on a day with a workout. |

"Same dish" compares the meaningful words of two descriptions: they match when at least 75 % of the shorter one's words appear in the longer one.

## Summaries

- `summary.day(meals, workouts, profile, date, now)` gives totals, needs, balance, protein and carbs in g/kg against their ranges, log issues and anomalies. `now` is the user's local time and decides which slots are over.
- `summary.week(meals, workouts, profile, end)` covers the 7 days ending on `end`. Averages only count days with at least two meals logged.
