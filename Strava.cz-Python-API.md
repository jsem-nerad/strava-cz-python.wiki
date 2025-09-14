#### High level API pro interakci s webovou aplikaci Strava.cz udelane v Pythonu ciste pomoci request knihovny.

### Features
* Prihlaseni/odhlaseni
* Vypsani prefiltrovaneho jidelnicku
* Objednavani jidel podle ID jidla


## Instalace

```bash
pip install strava-cz
```

## Zakladni pouziti

```python
from strava_cz import StravaCZ

# vytvoreni objektu strava a prihlaseni uzivatele
strava = StravaCZ(
    username="your.username", 
    password="YourPassword123", 
    canteen_number="3753"
    )

# vypsani informaci o uzivateli
print(strava.user)

# ziskani jidelnicku; ulozi list do strava.menu
print(strava.get_menu_list())
```

# *class* `StravaCZ`(*username=None, password=None, canteen_number=None*)

Objekt pro pripojeni k API. Pokud je vyplnene uzivatelske jmeno a heslo, automaticky se prihlasi.

Parameters: 
- username (*str*) - uzivatelske jmeno pouzite pro automaticke prihlaseni
- password (*str*) - heslo pouzite pro automaticke prihlaseni
- canteen_number (*int*) - cislo jidelny pouzite pro automaticke prihlaseni

## *class* `user`

Objekt s informacemi o uzivateli. Vetsina techto informaci se doplni az po uspesnem prihlaseni

`username` (*str*) - uzivatelske jmeno

`password` (*str*) - heslo uzivatele

`canteen_number` (*int*) - cislo jidelny

`sid` (*str*) - session identifier, slouzi k identifikaci uzivatele, musi byt u kazdeho autorizovaneho requestu

`s5url` (*str*) - SOAP Web Service Endpoint URL

`full_name` (*str*) - jmeno a prijmeni uzivatele

`email` (*str*) - emailova adresa uzivatele

`balance` (*float*) - nabite penize na uctu

`id` (*str*) - unikatni jmeno uzivatele; vetsinou stejne jako uzivatelske jmeno

`currency` (*str*) - mena uctu uzivatele

`canteen_name` (*str*) - nazev jidelny

`is_logged_in` (*bool*) - stav prihlaseni uzivatele

`__repr__`() - vrati zformatovane vypsane informace


## `login`(*username, password, canteen_number=None*)

Funkce pro prihlaseni uzivatele. Lze pouzit pokud nebyl prihlasen automaticky pri inicializaci `StravaCZ` objektu.

Parameters: 
- username (*str*) - uzivatelske jmeno pouzite pro prihlaseni
- password (*str*) - heslo pouzite pro prihlaseni
- canteen_number (*int*) - cislo jidelny; pokud nevyplneno, pouzije se vychozi cislo `3753`

Returns: Pokud se prihlaseni povede, vrati `user` objekt s vyplnenymi informacemi o uzivateli

Return type: StravaCZ.User


## `get_menu_list`()

Funkce pro ziskani prefiltrovaneho jidelnicku uzivatele a ulozeni do `StravaCZ.menu`. Uzivatel musi byt prihlasen.

**Returns:** Vrati list vypsanych dnu s jidly na dany den v nasledujicim formatu:

```python
[
    {
        'date': str,
        'meals': [
            {
                'local_id': int,
                'type': str,
                'name': str,
                'forbiddenAlergens': list,
                'alergens': [
                    [alergen_number: str, alergen_name: str],
                    [alergen_number: str, alergen_name: str],
                ],
                'ordered': bool,
                'meal_id': int
            },
            ...more meals
        ]
    },
    ...more days
]
```

**Return type:** list


## `is_ordered`(*meal_id*)

Zjisti z aktualniho jidelnicku ulozeneho v `StravaCZ.menu`, zda je dane jidlo objednano ci nikoliv.

**Parameters:**
- meal_id (*int*) - unikatni cislo jidla `meal_id`

**Returns:** 
- Pokud je jidlo v jidelnicku a je objednano, vrati `True`
- Pokud je jidlo v jidelnicku a neni objednano, vrati `False`
- Pokud jidlo v jidelnicku neni, vrati `False`

**Return type:** bool
