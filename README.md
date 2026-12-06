# Parametrická kuchařka

[Spustit kalkulačku](https://doupov.github.io/kucharka/)

Recept není jen seznam surovin, ale parametrický model. Zadej dostupné zásoby a kalkulačka najde limitující surovinu a přepočítá zbytek. Recepty lze sdílet jako jednoduché JSON soubory nezávislé na aplikaci.

Každá složka obsahuje původní technologický postup v `README.md` a strojově čitelné množství surovin v `recipe.json`. Katalog je v `recipes.json`; společná kalkulačka v `index.html` a `calculator.js`.

## Formát recipe.json (verze 1)

Příklad funkčního minimalistického receptu – těsto na pizzu:

```json
{
  "version": 1,
  "name": "Pizza – těsto",
  "base": "2 porce",
  "ingredients": [
    {"name": "Mouka", "unit": "g", "mode": "linear", "amount": 240},
    {"name": "Voda", "unit": "g", "mode": "linear", "amount": 200},
    {"name": "Instantní droždí", "unit": "g", "mode": "linear", "amount": 2.5},
    {"name": "Sůl", "unit": "g", "mode": "linear", "amount": 5}
  ]
}
```

| Pole | Význam |
|---|---|
| version | Verze datového formátu, nyní 1 |
| name | Název receptu nebo suroviny podle kontextu |
| base | Textový popis základní dávky; všechna množství odpovídají právě této dávce |
| ingredients | Pole objektů popisujících jednotlivé suroviny |
| unit | Jednotka množství (g, ml, ks, lžíce apod.); u neurčené dávky může být prázdná |
| mode | Pravidlo přepočtu |
| amount | Množství v základní dávce pro příslušné režimy |
| min, max | Dolní a horní množství pro rozsah |
| whole | Volitelné true u rozsahu počítaného v celých kusech |
| note | Volitelná poznámka k surovině |
| notes | Volitelná poznámka k celému receptu |

### Režimy přepočtu

| mode | Příklad objektu (bez názvu a jednotky) | Chování |
|---|---|---|
| linear | `{"mode":"linear","amount":650}` | Množství přímo úměrné dávce |
| range | `{"mode":"range","min":750,"max":1000}` | Interval; při výpočtu ze zásob rozhoduje dolní hranice, horní se omezí dostupností |
| discrete | `{"mode":"discrete","amount":1}` | Celé kusy, zaokrouhlení nahoru |
| maximum | `{"mode":"maximum","amount":100}` | Nejvýše uvedené množství krát faktor dávky; neomezuje velikost dávky |
| adjustable | `{"mode":"adjustable","amount":1000}` | Orientační množství, např. voda podle hladiny; neomezuje dávku |
| constant | `{"mode":"constant","amount":1}` | Stejné množství pro každou nenulovou dávku; neomezuje výpočet |
| to_taste | `{"mode":"to_taste","note":"Dle chuti"}` | Dochucení bez pevné dávky |
| process_only | `{"mode":"process_only","note":"Podle potřeby"}` | Technologická pomůcka nebo fritovací olej |
| unknown | `{"mode":"unknown","note":"Množství nezaznamenáno"}` | Množství zatím neznáme a nevymýšlíme ho |

### Matematický model

Pro zásobu suroviny S a množství Q v základní dávce je maximální faktor dávky f = min(Sᵢ / Qᵢ) přes všechny zadané tvrdé limity. U rozsahů se používá minimum, u celých kusů dostupný celý počet. Prázdné pole znamená neomezenou zásobu.

Například při 200 g celeru a základním množství 280 g vychází faktor 200 / 280 = 0,7143. Kilogram masa v základní dávce svíčkové se tedy přepočítá na přibližně 714 g.

Časy a teploty se neškálují. Technologický postup zůstává v README receptu.

## Sdílení a přidání receptu

1. Vytvoř složku s názvem receptu a soubory README.md a recipe.json.
2. Zapiš množství pro jednu jasně definovanou základní dávku a vyber odpovídající režimy.
3. Přidej do kořenového recipes.json položku ve tvaru `{"path":"nazev_slozky","name":"Název receptu"}`.
4. Kalkulačka recept načte bez změny výpočetního jádra.

Samotný recipe.json je přenositelný mezi aplikacemi a lze jej sdílet přímo. Pro kompletní reprodukci pokrmu sdílej také technologický postup v README. Formát je dokumentovaný projektový formát v1, nikoliv zatím formální mezinárodní standard nebo validační JSON Schema.

## Existující recepty

| Recept | Parametrická data | Postup |
|---|---|---|
| Guláš | [JSON](Gul%C3%A1%C5%A1/recipe.json) | [README](Gul%C3%A1%C5%A1/README.md) |
| Svíčková | [JSON](Sv%C3%AD%C4%8Dkov%C3%A1/recipe.json) | [README](Sv%C3%AD%C4%8Dkov%C3%A1/README.md) |
| Shibari Papagayo | [JSON](shibari_papagayo/recipe.json) | [README](shibari_papagayo/README.md) |
| Pizza | [JSON](pizza/recipe.json) | [README](pizza/README.md) |
| Buffalo wings | [JSON](Buffalowings/recipe.json) | [README](Buffalowings/README.md) |
| Kachna pěti vůní | [JSON](KVKachna/recipe.json) | [README](KVKachna/README.md) |
| Pepřová omáčka ke steaku | [JSON](PeprovaOmacka/recipe.json) | [README](PeprovaOmacka/README.md) |
| Sous vide steak s lanýžovými hranolky a pepřovou omáčkou | [JSON](Steak/recipe.json) | [README](Steak/README.md) |

Kachna: předpoklad jedné základní porce aromat a omáčky není potvrzen. Buffalo wings: základ je šest křídel. Pizza: dvě porce.

## Lokální spuštění

```sh
python3 -m http.server 8000
```

Otevřít http://localhost:8000.

## Laboratorní protokoly

Alternativní pseudovědecké zpracování stejných receptů:

- [GUL-001 – Hovězí guláš](Gul%C3%A1%C5%A1/LABORATORNI_PROTOKOL.md)
- [SVC-001 – Svíčková](Sv%C3%AD%C4%8Dkov%C3%A1/LABORATORNI_PROTOKOL.md)
- [SHP-001 – Shibari Papagayo](shibari_papagayo/LABORATORNI_PROTOKOL.md)
- [PEP-001 – Pepřová omáčka ke steaku](PeprovaOmacka/LABORATORNI_PROTOKOL.md)
