# strava-cz-python

A Python client for **[Strava.cz](https://app.strava.cz)**, the ordering system used by
Czech school canteens. It talks directly to the web app's internal JSON API — no browser,
no HTML scraping.

```bash
pip install strava-cz          # the library
pip install "strava-cz[cli]"   # ...plus secure password storage for the command
```

```bash
strava-cz profile add skola --username your.username --canteen 3753
strava-cz menu --week
strava-cz order 2026-09-21:O1
```

```python
from strava_cz import StravaCZ

with StravaCZ("your.username", "YourPassword123", "3753") as strava:
    strava.menu.fetch()
    strava.menu.print()
    strava.menu.order_meals(5, 9)
```

## Documentation

### Getting started
- **[Installation Guide](Installation-Guide)** — installing and setting up
- **[Quick Start](Quick-Start)** — up and running in five minutes
- **[Authentication](Authentication)** — logging in, sessions and account data
- **[Profiles](Profiles)** — stored logins, and where the password is kept

### Core concepts
- **[Menu System](Menu-System)** — the `Menu`, `Day` and `Meal` objects, and filtering
- **[Meals and Restrictions](Meals-and-Restrictions)** — `MealType`, `Restriction`, and
  how the canteen decides what you may order

### Using it
- **[Command Line](CLI)** — the `strava-cz` command, its filters, JSON output and exit codes
- **[Ordering Meals](Ordering-Meals)** — ordering, cancelling, and reading the result
- **[Error Handling](Error-Handling)** — the exception hierarchy and how to recover

### Development
- **[API Internals](API-Internals)** — the Strava.cz endpoints, reverse engineered
- **[Contributing](Contributing)** — how to work on the library
- **[Changelog](https://github.com/jsem-nerad/strava-cz-python/blob/main/CHANGELOG.md)**

## What it does

- Login and logout, with session handling
- Fetching and filtering the menu by meal type, date and orderability
- Ordering and cancelling meals as one transaction, with the result verified
- Telling you *why* a meal cannot be ordered — deadline passed, no school, and so on
- Marking the days the canteen does *not* order for you, which are still orderable by hand
- Account balance tracking
- A `strava-cz` command with readable output for people and JSON for scripts
- Profiles, so credentials are typed once and the password lives in the OS keyring — or
  encrypted in the profile file, on a server that has no keyring
- Full type annotations, shipped with `py.typed`

## Links

- **GitHub**: [jsem-nerad/strava-cz-python](https://github.com/jsem-nerad/strava-cz-python)
- **PyPI**: [strava-cz](https://pypi.org/project/strava-cz/)
- **Issues**: [bug reports and feature requests](https://github.com/jsem-nerad/strava-cz-python/issues)

## Licence

[GPL-3.0-or-later](https://github.com/jsem-nerad/strava-cz-python/blob/main/LICENSE)

## AI usage

Parts of this documentation were written with the help of an LLM, and reviewed before
publishing.
