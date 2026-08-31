# Changelog

The full changelog lives in the repository:
**[CHANGELOG.md](https://github.com/jsem-nerad/strava-cz-python/blob/main/CHANGELOG.md)**

## 0.3.0

A large fix-up and rewrite, with breaking changes: meals and days are proper objects
instead of dictionaries, and filtering has different defaults.

**The headline fix.** Orderability was being read from the wrong field. The library
looked only at the day-level `omezeniObj.den` code and ignored `obj` and `zm`, which are
the per-meal fields that actually decide it. Days carrying the code `"T"` were treated as
unorderable and vanished from the default listing — four of twenty usable days on the
account used for verification — and on menus where `den` was set on every meal,
`get_days()` returned an *empty* list. See
[Meals and Restrictions](Meals-and-Restrictions) and [API Internals](API-Internals).

Also fixed: soups reported as freely orderable despite the API marking them otherwise;
`user.balance` arriving as a string you could not do arithmetic on; `cancel_meals()`
reporting success for ids that did not exist; requests sent when there was nothing to
change; `continue_on_error=True` raising anyway; a missing field in the API response
taking down the whole fetch; no request timeouts; network I/O in the constructor; and
three tests that sent real traffic to app.strava.cz on every CI run.

**New**: `Meal`, `Day`, `Allergen` and `OrderResult` dataclasses; the `Restriction` enum;
`can_order` / `can_cancel`; `orderable`, `date_from`, `date_to` and `include_no_school`
filters; context-manager support; configurable timeout, retries and HTTP client; a
richer exception hierarchy; `py.typed`.

**Changed**: `requests` → `httpx`; attribute access instead of dictionary keys
(`meal.name`, not `meal["name"]`); `meal.date` is a `datetime.date`; `OrderType` replaced
by `Restriction`; filters no longer hide anything by default; Python 3.10+.

## 0.2.0

Introduced the `Menu` class, the `MealType` and `OrderType` enums, filtering by meal and
order type, duplicate detection, balance tracking and rollback on failure.

## 0.1.x

First public releases: login, menu listing, ordering, PyPI packaging and CI.
