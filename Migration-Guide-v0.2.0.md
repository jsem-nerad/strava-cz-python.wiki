# Migration Guide v0.2.0

Guide for upgrading from v0.1.x to v0.2.0.

> **⚠️ Breaking Changes**: Version 0.2.0 introduces significant breaking changes. This guide will help you migrate your code.

## Overview of Changes

### What Changed?

1. **Menu is now a separate class** - Access via `strava.menu` instead of methods on `StravaCZ`
2. **Simplified filtering** - Two main methods with parameters instead of many specialized methods
3. **Enum types** - `MealType` and `OrderType` replace string values
4. **`canteen_number` is required** - No default value
5. **Advanced error handling** - New parameters and exceptions
6. **Automatic duplicate detection** - Prevents ordering multiple meals from same day

### New Features

- Advanced error handling with `continue_on_error`
- Automatic duplicate meal detection
- Meal type validation (only MAIN can be ordered)
- Balance tracking
- New exceptions: `InvalidMealTypeError`, `DuplicateMealError`, `InsufficientBalanceError`

## Quick Migration Checklist

- [ ] Update import statements to include `MealType`, `OrderType`
- [ ] Change `strava.get_menu()` to `strava.menu.fetch()`
- [ ] Change `strava.print_menu()` to `strava.menu.print()`
- [ ] Update menu method calls to use `strava.menu.*`
- [ ] Add `canteen_number` parameter to `StravaCZ` initialization
- [ ] Replace direct access to meal types with enum values
- [ ] Update filtering logic to use new methods
- [ ] Add error handling for new exception types

## Detailed Migration

### 1. Imports

#### Old (v0.1.x)

```python
from strava_cz import StravaCZ
```

#### New (v0.2.0)

```python
from strava_cz import StravaCZ, MealType, OrderType

# Also import new exceptions if needed
from strava_cz import (
    InvalidMealTypeError,
    InsufficientBalanceError,
    DuplicateMealError
)
```

### 2. Initialization

#### Old (v0.1.x)

```python
# Default canteen number was "3753"
strava = StravaCZ(username="...", password="...")
```

#### New (v0.2.0)

```python
# canteen_number is required
strava = StravaCZ(
    username="...",
    password="...",
    canteen_number="3753"  # REQUIRED!
)
```

### 3. Fetching Menu

#### Old (v0.1.x)

```python
# With parameters
menu = strava.get_menu(include_soup=True)
```

#### New (v0.2.0)

```python
# No parameters - everything is fetched
strava.menu.fetch()

# Then filter as needed
soups = strava.menu.get_meals(meal_types=[MealType.SOUP])
```

### 4. Printing Menu

#### Old (v0.1.x)

```python
strava.print_menu()
```

#### New (v0.2.0)

```python
strava.menu.print()
```

### 5. Accessing Menu Data

#### Old (v0.1.x)

```python
# Various specialized methods
all_meals = strava.menu.get_all()
main_only = strava.menu.main_only
orderable = strava.menu.orderable
```

#### New (v0.2.0)

```python
# Two main methods with filtering parameters

# Get all orderable meals (default)
meals = strava.menu.get_meals()

# Get only main dishes
main_meals = strava.menu.get_meals(meal_types=[MealType.MAIN])

# Get meals by day
days = strava.menu.get_days()

# Get all types including restricted
all_meals = strava.menu.get_meals(
    order_types=[OrderType.NORMAL, OrderType.RESTRICTED, OrderType.OPTIONAL]
)
```

### 6. Ordering Meals

#### Old (v0.1.x)

```python
strava.order_meals(3, 6)
```

#### New (v0.2.0)

```python
strava.menu.order_meals(3, 6)

# With new error handling options
strava.menu.order_meals(
    3, 6,
    continue_on_error=True,
    strict_duplicates=False
)
```

### 7. Canceling Meals

#### Old (v0.1.x)

```python
strava.cancel_meals(3, 6)
```

#### New (v0.2.0)

```python
strava.menu.cancel_meals(3, 6)

# With error handling
strava.menu.cancel_meals(3, 6, continue_on_error=True)
```

### 8. Checking Order Status

#### Old (v0.1.x)

```python
is_ordered = strava.is_meal_ordered(4)
```

#### New (v0.2.0)

```python
is_ordered = strava.menu.is_ordered(4)
```

### 9. Finding Meals

#### Old (v0.1.x)

```python
meal = strava.find_meal_by_id(4)
```

#### New (v0.2.0)

```python
meal = strava.menu.get_by_id(4)
```

### 10. Meal Data Structure

#### Old (v0.1.x)

```python
meal = {
    'id': 75,
    'type': 'Polévka',  # String
    'name': 'Vývar s kuskusem',
    'price': 0.0,
    'ordered': False,
    'alergens': '...',
    'local_id': 0  # Now removed
}
```

#### New (v0.2.0)

```python
meal = {
    'id': 75,
    'type': MealType.SOUP,  # Enum
    'orderType': OrderType.NORMAL,  # New field
    'name': 'Vývar s kuskusem',
    'price': 0.0,
    'ordered': False,
    'alergens': '...',
    'forbiddenAlergens': '',
    'date': '2025-11-15'  # Now included
}
```

### 11. Filtering by Price (Removed)

#### Old (v0.1.x)

```python
meals = strava.filter_by_price_range(min_price=30, max_price=50)
```

#### New (v0.2.0)

```python
# Manually filter using list comprehension
meals = strava.menu.get_meals()
filtered = [m for m in meals if 30 <= m['price'] <= 50]
```

## Common Migration Patterns

### Pattern 1: Simple Menu Display

#### Old (v0.1.x)

```python
strava = StravaCZ(username="...", password="...")
menu = strava.get_menu()
strava.print_menu()
```

#### New (v0.2.0)

```python
strava = StravaCZ(username="...", password="...", canteen_number="3753")
strava.menu.fetch()
strava.menu.print()
```

### Pattern 2: Order Main Dishes

#### Old (v0.1.x)

```python
strava = StravaCZ(username="...", password="...")
menu = strava.get_menu(include_soup=False)

meal_ids = []
for day in menu:
    for meal in day['meals']:
        if meal['type'] == 'Hlavní jídlo':
            meal_ids.append(meal['id'])

strava.order_meals(*meal_ids[:5])
```

#### New (v0.2.0)

```python
strava = StravaCZ(username="...", password="...", canteen_number="3753")
strava.menu.fetch()

# Get first 5 unordered main dishes
meals = strava.menu.get_meals(
    meal_types=[MealType.MAIN],
    ordered=False
)[:5]

meal_ids = [m['id'] for m in meals]
strava.menu.order_meals(*meal_ids)
```

### Pattern 3: Check Ordered Meals

#### Old (v0.1.x)

```python
strava = StravaCZ(username="...", password="...")
menu = strava.get_menu()

for day in menu:
    for meal in day['meals']:
        if meal['ordered']:
            print(f"{meal['name']} is ordered")
```

#### New (v0.2.0)

```python
strava = StravaCZ(username="...", password="...", canteen_number="3753")
strava.menu.fetch()

# Get only ordered meals
ordered = strava.menu.get_meals(ordered=True)

for meal in ordered:
    print(f"{meal['date']}: {meal['name']} is ordered")
```

### Pattern 4: Error Handling

#### Old (v0.1.x)

```python
from strava_cz import AuthenticationError, StravaAPIError

try:
    strava = StravaCZ(username="...", password="...")
    strava.order_meals(3, 6)
except AuthenticationError as e:
    print(f"Auth error: {e}")
except StravaAPIError as e:
    print(f"API error: {e}")
```

#### New (v0.2.0)

```python
from strava_cz import (
    StravaCZ,
    AuthenticationError,
    InvalidMealTypeError,
    InsufficientBalanceError,
    StravaAPIError
)

try:
    strava = StravaCZ(username="...", password="...", canteen_number="3753")
    strava.menu.fetch()
    strava.menu.order_meals(3, 6)
except AuthenticationError as e:
    print(f"Auth error: {e}")
except InvalidMealTypeError as e:
    print(f"Invalid meal type: {e}")
except InsufficientBalanceError as e:
    print(f"Insufficient balance: {e}")
except StravaAPIError as e:
    print(f"API error: {e}")
```

## New Features You Should Use

### 1. Duplicate Detection

```python
# Automatically detects and handles duplicate days
strava.menu.order_meals(3, 6)  # If both from same day, warns and orders only first

# Or use strict mode
try:
    strava.menu.order_meals(3, 6, strict_duplicates=True)
except DuplicateMealError as e:
    print(f"Duplicate detected: {e}")
```

### 2. Continue on Error

```python
# Attempt all orders even if some fail
try:
    strava.menu.order_meals(3, 6, 9, continue_on_error=True)
except StravaAPIError as e:
    print(f"Some failed: {e}")
    # Other orders still succeeded
```

### 3. Type Validation

```python
# Automatically validates meal types
try:
    strava.menu.order_meals(soup_id)  # soup_id is a soup
except InvalidMealTypeError as e:
    print(f"Cannot order soups: {e}")
```

### 4. Balance Tracking

```python
print(f"Initial: {strava.user.balance} Kč")

strava.menu.order_meals(3)

print(f"After order: {strava.user.balance} Kč")  # Automatically updated
```

### 5. OrderType Filtering

```python
# See what you can't order anymore
restricted = strava.menu.get_meals(order_types=[OrderType.RESTRICTED])

# See optional meals
optional = strava.menu.get_meals(order_types=[OrderType.OPTIONAL])
```

## Testing Your Migration

### Test Script

```python
from strava_cz import StravaCZ, MealType, OrderType

def test_migration():
    """Test that migration is working."""
    try:
        # Test initialization with canteen_number
        strava = StravaCZ(
            username="your.username",
            password="your.password",
            canteen_number="3753"
        )
        print("✅ Initialization OK")
        
        # Test menu fetch
        strava.menu.fetch()
        print("✅ Menu fetch OK")
        
        # Test filtering with enums
        main_meals = strava.menu.get_meals(meal_types=[MealType.MAIN])
        print(f"✅ Filtering OK - Found {len(main_meals)} main meals")
        
        # Test menu print
        strava.menu.print()
        print("✅ Print OK")
        
        # Test logout
        strava.logout()
        print("✅ Logout OK")
        
        print("\n✅ Migration successful!")
        
    except Exception as e:
        print(f"\n❌ Migration failed: {e}")
        import traceback
        traceback.print_exc()

if __name__ == "__main__":
    test_migration()
```

## Breaking Changes Summary

| Feature | v0.1.x | v0.2.0 |
|---------|--------|--------|
| Menu access | `strava.get_menu()` | `strava.menu.fetch()` |
| Print menu | `strava.print_menu()` | `strava.menu.print()` |
| Order meals | `strava.order_meals()` | `strava.menu.order_meals()` |
| Cancel meals | `strava.cancel_meals()` | `strava.menu.cancel_meals()` |
| Check ordered | `strava.is_meal_ordered()` | `strava.menu.is_ordered()` |
| Find meal | `strava.find_meal_by_id()` | `strava.menu.get_by_id()` |
| Meal type | String value | `MealType` enum |
| Order type | N/A | `OrderType` enum |
| Canteen number | Default "3753" | Required parameter |
| Price filtering | `filter_by_price_range()` | Manual filtering |

## Getting Help

If you encounter issues during migration:

1. Check the [API Reference](StravaCZ-Class) for detailed method signatures
2. Review [examples](https://github.com/jsem-nerad/strava-cz-python/tree/main/examples)
3. Open an [issue on GitHub](https://github.com/jsem-nerad/strava-cz-python/issues)

## Next Steps

- Read the [Quick Start Guide](Quick-Start) to learn the new API
- Explore [Menu System](Menu-System) documentation
- Learn about [Error Handling](Error-Handling) improvements
