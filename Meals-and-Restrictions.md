# Meals and Restrictions

Two enums describe what a meal *is* and what you may *do* with it.

## `MealType`

What kind of item this is.

| value | meaning |
|---|---|
| `MealType.SOUP` | Soup |
| `MealType.MAIN` | Main dish |
| `MealType.UNKNOWN` | Anything else the canteen serves |

```python
from strava_cz import MealType

soups = strava.menu.get_meals(meal_types=[MealType.SOUP])
lunches = strava.menu.get_meals(meal_types=[MealType.MAIN])
```

The type comes from the API's short `druh` code — `"PO"` for soup, `"O1"`, `"O2"`, … for
main dishes — which stays the same whatever display language you request. The
human-readable `druh_popis` is only a fallback.

**Unknown types are kept, not dropped.** A canteen serving breakfast or dinner produces
meals the library cannot classify; they come back as `UNKNOWN` with everything else
intact, rather than disappearing from the menu. `meal.variant` still carries the
canteen's own label:

```python
for meal in strava.menu.get_meals(meal_types=[MealType.UNKNOWN]):
    print(meal.variant, meal.name)   # e.g. "Večeře", "Svíčková"
```

If your canteen serves something the library should recognise properly, please
[open an issue](https://github.com/jsem-nerad/strava-cz-python/issues) with the `druh`
code from `meal.raw`.

## `Restriction`

Why the canteen will not let you order or change a meal.

| value | meaning |
|---|---|
| `Restriction.NONE` | No restriction — go ahead |
| `Restriction.CLOSED` | The ordering deadline for that day has passed |
| `Restriction.UNAVAILABLE` | The item cannot be ordered separately (typically soup) |
| `Restriction.NO_SCHOOL` | The canteen does not cook that day |
| `Restriction.UNKNOWN` | The canteen sent a code this library does not know |

Every restriction has a `.description` for messages and an `.allowed` flag:

```python
meal.order_restriction.description   # "the ordering deadline for this day has passed"
meal.order_restriction.allowed       # False
```

## Deciding what you can order

Two booleans answer the question directly:

```python
meal.can_order    # may this be ordered now
meal.can_cancel   # may an existing order be cancelled now
```

They correspond to `order_restriction` and `cancel_restriction`, which explain a `False`.
The usual pattern:

```python
for meal in strava.menu.get_meals():
    if meal.ordered:
        print(f"{meal.name}: ordered")
    elif meal.can_order:
        print(f"{meal.name}: available")
    else:
        print(f"{meal.name}: {meal.order_restriction.description}")
```

Or let the library filter for you:

```python
available = strava.menu.get_meals(orderable=True)
blocked = strava.menu.get_meals(orderable=False)
```

## Where this comes from

The canteen reports restrictions per meal in the API's `omezeniObj` object:

| field | scope | meaning |
|---|---|---|
| `obj` | one meal | may it be ordered → `can_order` |
| `zm` | one meal | may an order be changed → `can_cancel` |
| `bur` | one meal | is it on the canteen's exchange (not modelled yet) |
| `den` | the whole day | a day-level code → `Day.day_code` |

An empty string in `obj` or `zm` means "allowed"; any other value is a single letter
naming the reason — `"C"` deadline passed, `"I"` never separately orderable, `"V"` no
cooking. Unrecognised letters become `Restriction.UNKNOWN` instead of raising, so a
change at the canteen's end cannot break your script.

The raw values are always available:

```python
print(meal.raw["omezeniObj"])   # {'den': '', 'obj': '', 'zm': '', 'bur': 'C'}
print(day.day_code)             # '' or 'VP' or 'T'
```

> **Why this matters.** Versions up to 0.2.0 read only the day-level `den` field and
> ignored `obj` and `zm`. That misjudged which meals were orderable: days carrying the
> code `"T"` were treated as unorderable and vanished from the default listing, and on
> menus where `den` was set on every meal the library returned an *empty* menu. If you
> are upgrading and your menu suddenly has more days in it, that is why. See
> [API Internals](API-Internals) for the full picture.

## Soup

In most canteens soup comes with the main dish and cannot be ordered on its own; the API
marks it `obj: "I"`, which the library reports as `Restriction.UNAVAILABLE`.

That is a fact about the canteen, not a rule in the library. Where a canteen *does* let
you order soup separately it says so, and ordering it works:

```python
soup = strava.menu.get_meals(meal_types=[MealType.SOUP])[0]
if soup.can_order:
    strava.menu.order_meals(soup.id)
```

## `Allergen`

A named tuple of `(code, name)`:

```python
for allergen in meal.allergens:
    print(allergen.code, allergen.name)   # "01", "Obiloviny obsahující lepek"

print(", ".join(str(a) for a in meal.allergens))

# Avoid something
risky = [m for m in strava.menu.get_meals() if any(a.code == "07" for a in m.allergens)]
```

Allergens are declared by the canteen and are sometimes missing on a meal that has them.
Do not rely on this field for a serious allergy.
