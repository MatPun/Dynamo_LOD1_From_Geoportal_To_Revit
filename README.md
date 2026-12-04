# Budynki otoczenia na podstawie LoD1 (GUGiK) – skrypt Dynamo

## Co robi skrypt
Skrypt tworzy w Autodesk Revit model budynków otoczenia działki na podstawie otwartych danych GUGiK – modeli 3D budynków w standardzie CityGML 2.0 LoD1, pobieranych z Geoportalu.

Na podstawie współrzędnych działki skrypt:
1. **wyszukuje plik GML** z budynkami dla danego terenu – nazwy plików GUGiK zawierają godło arkusza mapy 1:5000 w układzie PL-1992, które skrypt wylicza ze współrzędnych,
2. **odczytuje budynki** z pliku: obrys podstawy, rzędną podstawy i wysokość,
3. **wybiera budynki w zadanym zasięgu** od działki,
4. **przelicza współrzędne** z układu PL-1992 (EPSG:2180) do wybranej strefy PL-2000 (EPSG:2176–2179, domyślnie dobieranej automatycznie wg położenia działki) i do lokalnego układu projektu Revit, z uwzględnieniem obrotu projektu,
5. **tworzy budynki** jako ściany wybranego typu o wysokości budynku oraz strop na ich szczycie.

Przeliczenia między układami współrzędnych są zaimplementowane bezpośrednio w Pythonie (biblioteka standardowa) – skrypt nie wymaga instalowania dodatkowych pakietów.

## Wymagania
- Autodesk Revit 2026
- Dynamo 3.6 (Python: CPython 3)
- pliki GML z modelami 3D budynków LoD1 pobrane z Geoportalu (patrz niżej)

## Dane wejściowe – pliki GML
Modele 3D budynków LoD1 są udostępniane na Geoportalu w paczkach powiatowych: *Dane do pobrania → Topografia → Modele 3D budynków*.

Paczki należy rozpakować do wspólnego folderu bazowego, np.:
```
GML/
├── 1465/                          paczka powiatu (TERYT 1465 – Warszawa)
│   ├── 1465_N-34-139-a-c-1-3.gml  <TERYT>_<godło arkusza 1:5000>.gml
│   └── ...
└── 1432/                          kolejne powiaty
```
Skrypt przeszukuje folder bazowy razem z podfolderami.

## Jak uruchomić
1. Otwórz model Revit z ustawionymi współrzędnymi współdzielonymi i obrotem projektu.
2. Otwórz `BudynkiOtoczeniaNaPodstawieLoD1.dyn` w Dynamo.
3. Ustaw parametry (tabela niżej).
4. Uruchom skrypt (tryb *Manual* → *Run*).

## Parametry

| Parametr | Gdzie | Opis |
|---|---|---|
| Współrzędne działki | Code Block `x1 = …; y1 = …;` | `x1` = **X**, `y1` = **Y** z Geoportalu (PUWG 1992) – wpisywane wprost, bez zamiany miejscami |
| Bazowy folder z danymi | Code Block | ścieżka do folderu z rozpakowanymi paczkami GML |
| Bufor [m] | suwak | promień otoczenia działki przy wyszukiwaniu plików GML |
| Zasięg od działki [m] | suwak | maksymalna odległość budynku od działki |
| Układ PL-2000 [EPSG] (0 = auto) | liczba | strefa PL-2000, w której są współrzędne współdzielone modelu: 2176 (15°E), 2177 (18°E), 2178 (21°E), 2179 (24°E); 0 = automatyczny wybór wg długości geograficznej działki (np. Warszawa → 2178, Katowice → 2177) |
| Poziom parteru budynku | liczba | rzędna ±0,00 projektu w metrach nad poziomem morza; rzędne budynków są liczone względem niej |
| Wall Types / Floor Types / Levels | listy | typ ścian i stropów oraz poziom, na którym powstają budynki |
| Tolerancja (Number Slider przy `Point.PruneDuplicates`) | suwak | odległość, poniżej której sąsiednie punkty obrysu są łączone – usuwa bardzo krótkie odcinki, których Revit nie przyjmuje |

**Konwencja współrzędnych:** Geoportal podaje współrzędne w konwencji geodezyjnej – **X to współrzędna północna, Y wschodnia**. Skrypt zamienia je na kolejność [wschodnia, północna], w której zapisane są również pliki GML.

## Ograniczenia
- Wczytywany jest **tylko pierwszy** z odnalezionych plików GML. Jeśli działka leży blisko granicy arkusza, budynki z sąsiednich arkuszy nie zostaną wczytane.
- Grupa *Filter for clarity* (`List.TakeItems`) ogranicza liczbę tworzonych budynków – służy do testów; przy pełnym imporcie należy zwiększyć wartość lub usunąć węzeł.
- Odległość budynku od działki jest liczona do **pierwszego wierzchołka** jego obrysu, nie do najbliższego punktu.
- Budynki są modelowane w uproszczeniu: ściany + strop, bez rozróżnienia kondygnacji.

## Kierunki rozwoju
- wczytywanie wszystkich odnalezionych plików GML,
- przeniesienie skryptu do pyRevit i tworzenie budynków jako brył (mas),
- import terenu (NMT GUGiK).

## Przykład zastosowania

![Przed](img/Before.png)
![After](img/After.png)
