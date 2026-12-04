# Parametrická kuchařka

[Spustit kalkulačku (po zapnutí GitHub Pages)](https://doupov.github.io/kucharka/)

Původní postupy zůstávají v README jednotlivých složek. Každý recept má strojově čitelný `recipe.json`, seznam je v `recipes.json`. Společná kalkulačka je v `index.html` a `calculator.js`.

## Výpočet

Množství jsou uvedena pro základní dávku `base`. Faktor dávky je minimum podílů dostupné zásoby a požadovaného množství. U rozsahu rozhoduje spodní hranice, u celých kusů dostupný celý počet. Prázdná zásoba neomezuje dávku. Režimy: linear, range (volitelně whole), discrete (zaokrouhlení nahoru), maximum, adjustable, constant, to_taste, process_only, unknown. Maximum a adjustable nejsou tvrdé limity. Neznámé dávky nejsou domýšleny. Konstanty zůstávají stejné pro nenulovou dávku a neomezují výpočet. Časy ani teploty se neškálují.

Kachna: předpoklad jedné základní porce aromat a omáčky není potvrzen. Buffalo wings: základ je šest křídel. Pizza: dvě porce.

## Lokální spuštění

```sh
python3 -m http.server 8000
```

Otevřít http://localhost:8000. Pro veřejný provoz v Settings → Pages zvolit Deploy from a branch, main, / (root).
