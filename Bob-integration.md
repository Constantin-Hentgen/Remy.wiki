# Bob integration

`[Since v0.4.0]` How the Telegram bot **Bob** (formerly Running Coach) hands its nutrition to Remy: what replaces each tool and command, how to deploy both in the same stack, and how to move the existing history over.

Bob keeps what only a conversation can do: understanding free text, picking foods, estimating portions, deciding when to ask, and phrasing advice. Remy takes over the **numbers**: food lookup, nutrient arithmetic, the meal log, the profile, daily needs and balance, duplicates, and anomalies. Nothing about the stock, the shopping list, recipes or the calendar moves: that remains Bob's (groceries are out of Remy's scope).

All calls below are `/v1` routes with `Authorization: Bearer <the bot's API key>`. Details of each call are in [[HTTP API|HTTP-API]]. With the Python client (`pip install "remy[client]"`), each call is one `RemyClient` method.

## 1. Tool by tool

| Bob today | With Remy |
|---|---|
| `find_food(queries)` | `GET /v1/foods?q=<query>&limit=6` for each query (`remy.foods(q, limit=6)`). Same Ciqual table, same codes; each food comes with its values per 100 g. |
| `log_meal(description, time, items, kcal…, again)` | `POST /v1/me/meals` with `{"text": description, "at": time, "items": [{"food_code": code, "food_query": food, "grams": grams}], "repeat": again, "source": "bob", "external_id": <optional>}`. Without usable `items`, `{"nutrients": {"kcal": …, "protein_g": …, "carbs_g": …}}` is used as an estimate. The response gives `meal`, `warnings` (replacing `unmatched`) and `possible_duplicate`. |
| `remove_meal(id)` | `DELETE /v1/me/meals/{id}`. Ids are Remy's; the `#` numbers Bob shows come from `GET /v1/me/meals`. |
| `propose_meal(title, items…)`: macros of a proposed dish | `POST /v1/nutrients` with the same `items`: it computes and stores nothing. Only when the athlete presses "eaten" does Bob call `POST /v1/me/meals`. |
| `set_profile(weight_kg, height_cm, birth_year, sex)` | `PATCH /v1/me/profile` with the fields given (`remy.patch_profile(weight_kg=71)`). `sex` accepts `homme` and `femme`. Out-of-range values come back as `422` with the reason, as Bob's checks did. |

### What changes in `log_meal`

- **Duplicates.** Bob refused to add a dish already logged within 3 hours unless `again=true`. Remy **always stores** the meal and returns `possible_duplicate` instead. If it is set, ask the athlete: if it really is the same dish, `DELETE` the new meal; if they ate it again, `PATCH /v1/me/meals/{id}` with `{"repeat": true}` (or send `repeat: true` up front). `GET /v1/me/meals` before logging works too.
- **Future meals.** Both refuse them; Remy answers `422`.
- **Slots.** Remy names them `breakfast`, `lunch`, `snack`, `dinner` (Bob's *petit-déjeuner, déjeuner, collation, dîner*), with the same boundaries (10:30, 15:30, 17:30).
- **Retries.** Pass an `external_id` (for instance the Telegram message id) and a retried call returns the stored meal instead of adding a second one.
- **Retention.** Bob purged meals after 30 days; Remy keeps them.

### Packaged products and recipes

`[Since v0.5.0]` Two new options, both optional for Bob:

- **Barcodes.** When the athlete sends a barcode (or a photo Bob reads one from), `GET /v1/foods/barcode/{barcode}` (`remy.barcode(…)`) returns the product; log it with `{"food_code": "off:<barcode>", "grams": …}`. Show the product's `attribution` with it. `find_food` can also search products already looked up with `source=all`.
- **Recipes.** A dish cooked for several meals can be saved once with `POST /v1/me/recipes` (ingredients and portions), then logged as `{"food_code": "recipe:<id>", "portions": 1}`. The `external_id` lets the recipe's owner (for example the groceries manager) push it again without duplicating it. Groceries themselves stay out of Remy.

See [[Foods]].

### Skipped meals ("Sauté" button)

Bob logged an entry `rien (déjeuner sauté)` with zero values. With Remy, log `{"text": "skipped lunch", "at": <end of the window>, "skipped": true}`, then mark the check answered (below). The imported history converts the old `rien (…` entries the same way.

## 2. Workouts: push them before asking for a summary

Remy talks to no tracker. When Bob reads activities from Dreeve, it pushes them to Remy so that the day's needs include them:

| Bob's run (Dreeve) | Remy workout field |
|---|---|
| `startDateLocal[:10]` | `date` |
| `calories` | `kcal` (preferred when present) |
| `distanceInMeter / 1000` | `km` (used as 1 kcal/kg/km when there is no `kcal`) |
| duration | `minutes` (informative) |
| the activity id | `external_id` |

`POST /v1/me/workouts` with an `external_id` updates the workout if it already exists, so Bob can re-push the last few days before each recap without creating duplicates.

## 3. Commands and automatic messages

| Bob feature | With Remy |
|---|---|
| **`/nutrition`** (today meal by meal, then the last 7 days) | `GET /v1/me/days/today` for today: `meals_logged`, `totals`, `needs`, `balance_kcal`, `protein` and `carbs` against their g/kg range. `GET /v1/me/weeks/today` for the 7 days ending today, with averages over the well-logged days. Use `yesterday` for a week of complete days. |
| **Evening recap** (`NUTRITION_CHECK_TIME`) | `GET /v1/me/slot-checks/today/day`: if a status is set, stop. Otherwise `PUT` it as `checked`, push the workouts, then `GET /v1/me/days/today`. The day's `log_issues` and `anomalies` replace `nutrition.log_issues` and `nutrition.anomalies`, and each has a `code`, `values` and a ready-made `message` in the user's language. |
| **"What did you eat?" checks** (`MEAL_CHECK_TIMES`) | `GET /v1/me/slot-checks/today/{slot}` replaces `meal_check(key)`; `PUT` with `asked`, `answered`, `skipped` or `checked` replaces `set_meal_check`. To know whether a meal already has a trace in the window, `GET /v1/me/meals?from=today` and look at `time`. |
| **Duplicates, anomalies and thresholds** | Computed by Remy (the same rules as Bob; see [[Library]]). Bob only decides when to speak and how to say it. |

The keys Bob stored (`"2026-11-12 déjeuner"`, `"2026-11-12 nutrition"`) become `date` + `slot` (`lunch`, `day`…).

### Differences to expect in the numbers

- Findings are data (`code`, `values`), not sentences: show the `message` as is, or word it yourself.
- A skipped meal is a flag (`skipped`), not a text convention.
- "Low carbs" is flagged on any day with a workout, as Bob did on any run day, using the workout list Bob pushes.
- `weeks/{date}` ends **on** the date given. Bob's `/nutrition` showed the 7 days up to today; `weeks/today` is the same view.

## 4. Deploying both in the same Portainer stack

`[Since v0.4.0]` Pin the Remy image to a version. Remy needs no published port: Bob reaches it on the stack's network.

```yaml
services:
  remy:
    image: ghcr.io/constantin-hentgen/remy:0.4.0
    container_name: remy
    restart: unless-stopped
    environment:
      REMY_ADMIN_KEY: ${REMY_ADMIN_KEY:-}
      LOG_LEVEL: ${REMY_LOG_LEVEL:-}
      # DATABASE_URL: postgresql+psycopg://remy:password@db:5432/remy   # default: SQLite in /data
    volumes:
      - remy-data:/data

  bob:
    # …Bob's existing service, unchanged except for these two variables…
    environment:
      REMY_URL: http://remy:8000
      REMY_API_KEY: ${REMY_API_KEY:-}
    depends_on:
      - remy

volumes:
  remy-data:
  coach-data:
```

| Variable | Service | Meaning |
|---|---|---|
| `REMY_ADMIN_KEY` | remy | Only needed to manage accounts through the HTTP admin API; the `remy` command works without it. Leave it empty to disable admin access. |
| `DATABASE_URL`, `LOG_LEVEL`, `REMY_AUTO_MIGRATE` | remy | See [[Configuration]]. |
| `REMY_URL` | bob | Where Remy answers inside the stack: `http://remy:8000`. |
| `REMY_API_KEY` | bob | The bot's API key (next section). |

`REMY_URL` and `REMY_API_KEY` are the names suggested here; Bob decides the names it reads. Remy itself reads neither.

The `bob` service and container keep their names, and Bob's state file stays at `/data/coach_state.json` in the `coach-data` volume.

## 5. Creating the bot's account and key

Create one Remy user per athlete, with their time zone and language (the same values as Bob's `COACH_TZ` and `BOT_LANGUAGE`). In Portainer, open the `remy` container's console, or from a shell:

```sh
docker exec remy remy user create athlete --timezone Europe/Paris --lang fr --label bob
```

It prints `API key (shown once): remy_…`. Put it in the stack variable `REMY_API_KEY` and redeploy `bob`. Lost it? `remy key create athlete --label bob` makes another, and `remy key revoke <id>` retires the old one. See [[Administration]].

## 6. One-shot import of Bob's history

Bob's `meals`, `profile` and `meal_checks` move over; everything else in the state file (memories, goals, stock, shopping lists…) stays with Bob and is ignored.

1. Create the user and key (section 5) **before** switching Bob to Remy.
2. **Preview** with a dry run, which writes nothing:

   ```sh
   docker exec bob cat /data/coach_state.json \
     | docker exec -i remy remy import bob /dev/stdin --user athlete --dry-run
   ```

3. Run it for real, without `--dry-run`. The output counts the meals, meal checks and profile fields imported, and lists whatever could not be read (a bad date, an empty text, an unknown slot); the rest is imported regardless.
4. Check the result: `GET /v1/me/days/yesterday`, or `/nutrition` once Bob uses Remy.

The same import is available over HTTP: `POST /v1/me/import/bob` with the file as the body (and `?dry_run=true`), or `remy.import_bob(state)` in Python.

**It is safe to repeat.** Each Bob meal is stored once, under the id `bob:meal:<id>`, so running the import again (for instance right after the switch, to catch the last meals) adds nothing twice. Profile fields already set in Remy and existing slot checks are never overwritten.

How entries are converted:

- Dates and times are Bob's local ones and are stored as they are; the totals and per-food values are kept exactly as Bob computed them.
- Slots become `breakfast`, `lunch`, `snack`, `dinner`; an entry without a slot gets the slot of its time.
- `rien (… sauté)` entries become skipped meals.
- The `nutrition` check becomes the `day` slot.
- Meals import with `source` `conversation` or `bouton` as Bob stored them; a repeated dish keeps its `repeat` flag.

## 7. Switching over

1. Deploy the stack with Remy next to Bob (Bob still using its own log).
2. Create the user and key; dry run, then import.
3. Release the Bob version that calls Remy, with `REMY_URL` and `REMY_API_KEY` set.
4. Import once more to catch meals logged during the switch.
5. Keep `coach-data` as it is: the old meals stay in `coach_state.json` as a backup, and nothing there is deleted.
