# Meal Types and Orders

Understanding the `MealType` and `OrderType` enums is crucial for effective menu filtering and ordering.

## MealType Enum

The `MealType` enum represents the category of a meal.

### Available Types

```python
from strava_cz import MealType

MealType.SOUP      # Soups (Polévka)
MealType.MAIN      # Main dishes (Hlavní jídlo)
MealType.UNKNOWN   # Unknown type (should not appear in filtered data)
```

### Type Values

```python
print(MealType.SOUP.value)     # "Polévka"
print(MealType.MAIN.value)     # "Hlavní jídlo"
print(MealType.UNKNOWN.value)  # "Neznámý typ"
```

### Usage Examples

```python
strava.menu.fetch()

# Filter by meal type
soups = strava.menu.get_meals(meal_types=[MealType.SOUP])
main_dishes = strava.menu.get_meals(meal_types=[MealType.MAIN])

# Both types
all_meals = strava.menu.get_meals(meal_types=[MealType.SOUP, MealType.MAIN])

# Check meal type
meal = strava.menu.get_by_id(75)
if meal['type'] == MealType.SOUP:
    print("This is a soup")
elif meal['type'] == MealType.MAIN:
    print("This is a main dish")
```

### Type Detection

The library automatically detects meal types from the API response:

| API Field `druh_popis` | Detected MealType |
|------------------------|-------------------|
| "Polévka" | `MealType.SOUP` |
| "Oběd 1", "Oběd 2", etc. | `MealType.MAIN` |
| Other | `MealType.UNKNOWN` (filtered out) |

## OrderType Enum

The `OrderType` enum represents the availability status of a meal for ordering.

### Available Types

```python
from strava_cz import OrderType

OrderType.NORMAL      # Regular orderable meals
OrderType.RESTRICTED  # Cannot be ordered (too late)
OrderType.OPTIONAL    # Optional/not ordered usually
```

### Type Values

```python
print(OrderType.NORMAL.value)      # "Objednatelne"
print(OrderType.RESTRICTED.value)  # "Nelze objednat"
print(OrderType.OPTIONAL.value)    # "Volitelne"
```

### OrderType Details

#### 1. NORMAL - Regular Orderable Meals

**Characteristics:**
- Default type returned by filtering methods
- Can be ordered and canceled freely
- Most common type in the menu
- API restriction field is empty ("")

**Example:**
```python
# Get only regular orderable meals
normal_meals = strava.menu.get_meals()  # Default

# Explicitly specify
normal_meals = strava.menu.get_meals(order_types=[OrderType.NORMAL])
```

#### 2. RESTRICTED - Cannot Order/Change

**Characteristics:**
- Deadline has passed for ordering
- Cannot order new meals
- Cannot cancel existing orders
- API restriction field contains "CO"
- Still visible in menu for information

**Example:**
```python
# Get restricted meals (e.g., to see what's available but can't order)
restricted = strava.menu.get_meals(order_types=[OrderType.RESTRICTED])

for meal in restricted:
    print(f"{meal['name']} - Deadline passed")
```

**Why restricted meals exist:**
```python
# Scenario: It's Friday, looking at next Monday's menu
monday_meals = strava.menu.get_by_date("2025-11-18")

for meal in monday_meals['meals']:
    if meal['orderType'] == OrderType.RESTRICTED:
        print(f"Too late to order: {meal['name']}")
    elif meal['orderType'] == OrderType.NORMAL:
        print(f"Can still order: {meal['name']}")
```

#### 3. OPTIONAL - Special/Optional Meals

**Characteristics:**
- Not usually ordered (for some schools)
- Can be ordered but marked as optional
- API restriction field contains "T"

**Example:**
```python
# Get optional meals
optional = strava.menu.get_meals(order_types=[OrderType.OPTIONAL])

for meal in optional:
    print(f"Optional: {meal['name']}")
```

### Default Behavior

**Important:** By default, only `NORMAL` meals are returned!

```python
# These are equivalent
meals1 = strava.menu.get_meals()
meals2 = strava.menu.get_meals(order_types=[OrderType.NORMAL])

# To see all meals
all_meals = strava.menu.get_meals(order_types=None)  # ❌ This won't work
all_meals = strava.menu.get_meals(
    order_types=[OrderType.NORMAL, OrderType.RESTRICTED, OrderType.OPTIONAL]
)  # ✅ Correct
```

### Combining Order Types

```python
# Get orderable meals (NORMAL + OPTIONAL)
orderable = strava.menu.get_meals(
    order_types=[OrderType.NORMAL, OrderType.OPTIONAL]
)

# Get all meals including restricted
all_meals = strava.menu.get_meals(
    order_types=[OrderType.NORMAL, OrderType.RESTRICTED, OrderType.OPTIONAL]
)
```

## Ordering Restrictions

### Soups Cannot Be Ordered

**Important:** Only `MAIN` dishes can be ordered or canceled!

```python
from strava_cz import InvalidMealTypeError

# ❌ This will raise InvalidMealTypeError
try:
    strava.menu.order_meals(75)  # 75 is a soup
except InvalidMealTypeError as e:
    print(e)  # "Cannot order or cancel Polévka meals. Only main dishes..."
```

**Why?** The Strava.cz system doesn't support ordering soups separately - they come automatically with main dishes.

### Checking Before Ordering

```python
meal = strava.menu.get_by_id(75)

if meal['type'] == MealType.MAIN:
    strava.menu.order_meals(75)  # ✅ Safe
else:
    print(f"Cannot order {meal['type'].value}")
```

## Filtering Combinations

### Common Filtering Patterns

#### 1. All Orderable Main Dishes

```python
main_dishes = strava.menu.get_meals(
    meal_types=[MealType.MAIN],
    order_types=[OrderType.NORMAL]
)
```

#### 2. All Ordered Meals

```python
ordered = strava.menu.get_meals(ordered=True)
```

#### 3. Unordered Main Dishes (Ready to Order)

```python
ready_to_order = strava.menu.get_meals(
    meal_types=[MealType.MAIN],
    order_types=[OrderType.NORMAL],
    ordered=False
)
```

#### 4. Complete Menu Including Everything

```python
complete_menu = strava.menu.get_days(
    order_types=[OrderType.NORMAL, OrderType.RESTRICTED, OrderType.OPTIONAL]
)
```

#### 5. Today's Available Soups

```python
from datetime import date

today = date.today().strftime("%Y-%m-%d")
today_menu = strava.menu.get_by_date(today)

if today_menu:
    soups = [m for m in today_menu['meals'] if m['type'] == MealType.SOUP]
    for soup in soups:
        print(soup['name'])
```

## Practical Examples

### Example 1: Order First Available Main Dish Each Day

```python
# Get next 5 days with unordered main dishes
days = strava.menu.get_days(
    meal_types=[MealType.MAIN],
    ordered=False
)[:5]

# Order first meal from each day
meal_ids = []
for day in days:
    if day['meals']:
        meal_ids.append(day['meals'][0]['id'])

if meal_ids:
    strava.menu.order_meals(*meal_ids)
    print(f"Ordered {len(meal_ids)} meals")
```

### Example 2: Show What Can't Be Ordered Anymore

```python
restricted = strava.menu.get_meals(order_types=[OrderType.RESTRICTED])

if restricted:
    print("Missed deadlines for:")
    for meal in restricted:
        print(f"  - {meal['date']}: {meal['name']}")
```

### Example 3: Categorize Menu

```python
strava.menu.fetch()

# Categorize all meals
normal = strava.menu.get_meals(order_types=[OrderType.NORMAL])
restricted = strava.menu.get_meals(order_types=[OrderType.RESTRICTED])
optional = strava.menu.get_meals(order_types=[OrderType.OPTIONAL])

print(f"Can order: {len(normal)} meals")
print(f"Deadline passed: {len(restricted)} meals")
print(f"Optional: {len(optional)} meals")

# Categorize by type
soups = strava.menu.get_meals(meal_types=[MealType.SOUP])
mains = strava.menu.get_meals(meal_types=[MealType.MAIN])

print(f"\nSoups: {len(soups)}")
print(f"Main dishes: {len(mains)}")
```

### Example 4: Find Cheapest Meals

```python
# Get all orderable main dishes
meals = strava.menu.get_meals(
    meal_types=[MealType.MAIN],
    order_types=[OrderType.NORMAL]
)

# Sort by price
meals_sorted = sorted(meals, key=lambda m: m['price'])

print("Cheapest meals:")
for meal in meals_sorted[:5]:
    print(f"  {meal['date']}: {meal['name']} - {meal['price']} Kč")
```

## API to Enum Mapping

Understanding how the API data maps to enums:

### MealType Mapping

| API Field | Value | MealType |
|-----------|-------|----------|
| `druh_popis` | "Polévka" | `MealType.SOUP` |
| `druh_popis` | "Oběd 1", "Oběd 2" | `MealType.MAIN` |
| `druh_popis` | Other | `MealType.UNKNOWN` |

### OrderType Mapping

| API Field | Value | OrderType |
|-----------|-------|-----------|
| `omezeniObj.den` | "" (empty) | `OrderType.NORMAL` |
| `omezeniObj.den` | "CO" | `OrderType.RESTRICTED` |
| `omezeniObj.den` | "T" | `OrderType.OPTIONAL` |
| `omezeniObj.den` | "VP" | Filtered out (holiday) |

## Best Practices

### 1. Always Filter by MealType When Ordering

```python
# ✅ Good - Only get meals that can be ordered
orderable = strava.menu.get_meals(
    meal_types=[MealType.MAIN],
    order_types=[OrderType.NORMAL]
)

for meal in orderable:
    # Safe to order these
    pass
```

### 2. Check OrderType for User Feedback

```python
meal = strava.menu.get_by_id(123)

if meal['orderType'] == OrderType.RESTRICTED:
    print("Sorry, the deadline for this meal has passed")
elif meal['orderType'] == OrderType.OPTIONAL:
    print("This is an optional meal")
else:
    print("You can order this meal")
```

### 3. Use Type Checking

```python
from strava_cz import MealType

meal = strava.menu.get_by_id(75)

# ✅ Good - Type-safe comparison
if meal['type'] == MealType.SOUP:
    print("This is a soup")

# ❌ Bad - String comparison (fragile)
if meal['type'].value == "Polévka":
    print("This is a soup")
```

## Next Steps

- Learn about [Filtering and Queries](Filtering-and-Queries)
- Read [Ordering Meals](Ordering-Meals) guide
- Explore [Error Handling](Error-Handling) for order restrictions
