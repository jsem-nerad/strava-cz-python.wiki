# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

No unreleased changes yet.

---

## [0.2.0] - 2025-11-11

### Added

- **`Menu` class** as independent component for menu operations
  - `Menu.fetch()` - Fetch menu from API
  - `Menu.get_days()` - Get meals grouped by days with filtering
  - `Menu.get_meals()` - Get meals as flat list with filtering
  - `Menu.get_by_id()` - Find meal by ID
  - `Menu.get_by_date()` - Find meals by date
  - `Menu.is_ordered()` - Check meal order status
  - `Menu.order_meals()` - Order meals
  - `Menu.cancel_meals()` - Cancel meal orders
  - `Menu.print()` - Print formatted menu
  
- **`MealType` enum** for meal types
  - `MealType.SOUP` - Soup meals
  - `MealType.MAIN` - Main dishes
  - `MealType.UNKNOWN` - Unknown types (filtered out)
  
- **`OrderType` enum** for order availability
  - `OrderType.NORMAL` - Regular orderable meals
  - `OrderType.RESTRICTED` - Cannot be ordered (deadline passed)
  - `OrderType.OPTIONAL` - Optional/special meals
  
- **New exception types**
  - `InvalidMealTypeError` - When trying to order non-MAIN meals (e.g., soups)
  - `DuplicateMealError` - When ordering multiple meals from same day (strict mode)
  - `InsufficientBalanceError` - When account balance is too low
  
- **Advanced error handling parameters**
  - `continue_on_error` in `order_meals()` and `cancel_meals()`
  - `strict_duplicates` in `order_meals()`
  
- **Automatic duplicate detection** - Prevents ordering multiple meals from same day
- **Meal type validation** - Only MAIN dishes can be ordered
- **Balance tracking** - Automatic balance updates after operations
- **Rollback mechanism** - Automatic rollback on errors using `nactiVlastnostiPA` endpoint
- **Magic methods** for Menu class
  - `__repr__`, `__str__` - String representation
  - `__iter__` - Iteration over days
  - `__len__` - Number of orderable days
  - `__getitem__` - Index/slice access to days
  
- **Comprehensive filtering**
  - Filter by `meal_types` (list of MealType)
  - Filter by `order_types` (list of OrderType)
  - Filter by `ordered` status (True/False/None)
  
- **Automatic filtering of invalid meals**
  - "VP" (vacation/holiday) meals skipped
  - Empty meals filtered out
  - Unknown meal types filtered out
  
- **Each meal now includes `orderType` field** - Indicates order availability
- **MIGRATION_GUIDE.md** - Detailed migration instructions from v0.1.x
- **Comprehensive test coverage** - 16 tests covering 75% of code

### Changed

- **Menu is now accessed via `strava.menu`** instead of direct methods on `StravaCZ`
- **User interacts with Menu object** instead of calling menu methods on StravaCZ
- **`fetch()` has no parameters** - Everything is fetched, then filtered
- **`meal["type"]` is now MealType enum** instead of string
- **`meal["orderType"]` is now OrderType enum** - New field
- **`find_meal_by_id()` renamed to `get_by_id()`**
- **`is_meal_ordered()` renamed to `is_ordered()`**
- **Search methods now search all order types** automatically
- **Filtering uses parameters** instead of specialized methods
- **Default behavior: `order_types=None` returns only `OrderType.NORMAL`**
- **Magic method `__str__` returns** `"Menu(days=X, meals=Y)"` format
- **`canteen_number` is now required** - No default value
- **`order_meals()` automatically detects duplicates**
  - Default: Orders first meal, warns about others
  - Strict mode: Raises `DuplicateMealError`
- **Error handling improved**
  - Default: Stops at first error, rolls back
  - With `continue_on_error=True`: Attempts all, collects errors
- **Balance tracking automated** - `user.balance` updated from API responses
- **Date field included in each meal** - Easy to identify meal date

### Removed

- **`StravaCZ.get_menu()`** - Replaced by `strava.menu.fetch()`
- **`StravaCZ.print_menu()`** - Replaced by `strava.menu.print()`
- **`StravaCZ.is_ordered()`** - Replaced by `strava.menu.is_ordered()`
- **`StravaCZ.order_meals()`** - Replaced by `strava.menu.order_meals()`
- **`StravaCZ.cancel_meals()`** - Replaced by `strava.menu.cancel_meals()`
- **`StravaCZ.filter_by_price_range()`** - Price filtering removed
- **`Menu.filter_by_price_range()`** - Price filtering function removed
- **`Menu.get_all()`** - Replaced by filtering parameters
- **`Menu.processed_data`** - Replaced by filtering methods
- **`local_id` field from meal data** - Unused field removed
- **Parameters from `fetch()`** - `include_soup` and `include_empty` removed
- **Default canteen number** - "3753" default removed

### Fixed

- **`ordered` value** for each day now accurately reflects if any meal is ordered
- **`price` field** in meal data now correctly parsed as float
- **Order/cancel verification** - Properly checks operation success
- **Empty meal filtering** - Improved filtering including holidays and empty slots
- **"VP" meals automatically skipped** - No longer appear in menu
- **Duplicate error messages** - Each meal reported only once
- **Missing meal type validation** - Prevents ordering soups
- **Missing balance check** - Validates before ordering
- **Missing rollback mechanism** - Automatic rollback on errors

---

## [0.1.3] - 2025-09-24

### Added

- **`print_menu()` function** - Display formatted menu
- **Filtering options** in `get_menu()`:
  - `include_soup` parameter to filter soups
  - `include_empty` parameter to filter empty meals

### Changed

- **Date format** in `_parse_menu_response()` - Changed to YYYY-MM-DD

---

## [0.1.2] - Earlier release

Initial public release with basic functionality.

### Features

- Basic authentication (login/logout)
- Menu fetching and parsing
- Meal ordering and cancellation
- Balance tracking
- Error handling

---

## Version History Summary

| Version | Date | Key Changes |
|---------|------|-------------|
| **0.2.0** | 2025-11-11 | Menu class refactoring, enums, advanced error handling |
| **0.1.3** | 2025-09-24 | Print menu function, filtering options |
| **0.1.2** | Earlier | Initial release |

---

## Migration Guides

- [Migration to v0.2.0](Migration-Guide-v0.2.0) - Breaking changes and how to update

---

## Semantic Versioning

This project follows [Semantic Versioning](https://semver.org/):

- **MAJOR** version (X.0.0) - Incompatible API changes
- **MINOR** version (0.X.0) - New functionality, backwards compatible
- **PATCH** version (0.0.X) - Backwards compatible bug fixes

---

## Keeping Up to Date

The CHANGELOG is updated with every release. To stay informed:

1. **Watch the repository** on GitHub for release notifications
2. **Check this page** before updating
3. **Read migration guides** for major version updates
4. **Review breaking changes** in release notes

---

## Contributing to CHANGELOG

When contributing, please update this file with your changes:

### Format

```markdown
## [Version] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes to existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security fixes
```

### Example Entry

```markdown
## [0.3.0] - 2025-12-01

### Added
- New feature X that does Y
- Support for Z functionality

### Changed
- Improved performance of menu fetching

### Fixed
- Bug in order verification
- Memory leak in session management
```

---

For detailed information about specific versions, see the [Releases page](https://github.com/jsem-nerad/strava-cz-python/releases) on GitHub.
