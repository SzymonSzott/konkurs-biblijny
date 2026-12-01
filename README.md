# „Z Dobrą Nowiną przez życie – przypowieści ewangeliczne” — test przed etapem szkolnym i rejonowym

Interaktywny test dla uczniów szkół podstawowych, który przygotowuje do Biblijnego Konkursu Tematycznego
**„Z Dobrą Nowiną przez życie – przypowieści ewangeliczne”** 2026/2027 (Kuratorium Oświaty w Krakowie).

- Etap szkolny: **18 listopada 2026, godz. 9:30** (próg 75%)
- Etap rejonowy: **21 stycznia 2027, godz. 9:30** (próg 80%, czyli 32 z 40 pkt)

Etap wybiera się na ekranie startowym albo w adresie: `index.html?etap=szkolny` / `index.html?etap=rejonowy`.
Po 18 listopada 2026 domyślnie włącza się etap rejonowy.

## Zakres

Zadania ułożono według
[zakresu wiedzy i umiejętności 2026/2027](https://kuratorium.krakow.pl/wp-content/uploads/2026/07/zakres-wiedzy-i-umiejetnosci-oraz-wykaz-literatury.pdf)
(Biblia Tysiąclecia, wyd. V). Styl naśladuje arkusze z poprzednich edycji:
etap szkolny ([2024/2025](https://kuratorium.krakow.pl/wp-content/uploads/2024/07/etap-szkolny-zadania-7.pdf),
[2025/2026](https://kuratorium.krakow.pl/wp-content/uploads/2025/08/z-dobra-nowina-arkusz-z-pytaniami-etap-szkolny.pdf))
i etap rejonowy ([2023/2024](https://kuratorium.krakow.pl/wp-content/uploads/2024/03/etap-rejonowy-zadania.pdf),
[2025/2026](https://kuratorium.krakow.pl/wp-content/uploads/2025/08/z-dobra-nowina-arkusz-z-pytaniami-etap-rejonowy.pdf)).
Każde zadanie ma odniesienie do wersetu, tak jak w kluczu odpowiedzi.

Etap rejonowy obejmuje cały materiał etapu szkolnego (te same 43 przypowieści). Dochodzą do niego:
J 10,1-21, J 15,1-11, przypisy i Słownik Biblii Tysiąclecia oraz lektura
A. Jankowski OSB, *Królestwo Boże w przypowieściach*, s. 7-40.

| # | Temat | szkolny a–d | szkolny P/F | rejonowy a–d | rejonowy P/F |
|---|---|---:|---:|---:|---:|
| 1 | Ewangelia wg św. Mateusza (16 przypowieści) | 82 | 6 | 117 | 8 |
| 2 | Ewangelia wg św. Marka (6 przypowieści) | 19 | 4 | 31 | 4 |
| 3 | Ewangelia wg św. Łukasza (21 przypowieści) | 94 | 8 | 154 | 11 |
| 4 | Przegląd, porównania, chronologia, słownictwo | 32 | 4 | 52 | 4 |
| 5 | Ewangelia wg św. Jana: J 10,1-21 i J 15,1-11 | – | – | 39 | 5 |
| 6 | Realia i słownictwo (przypisy, Słownik) | – | – | 44 | 2 |
| | | **227** | **22** | **437** | **34** |

Na etapie rejonowym pula to zadania etapu szkolnego plus 208 nowych zadań z pliku `dane-rejonowy.js`
(w aplikacji mają oznaczenie „poziom rejonowy”).

**Czego test nie obejmuje:** pytań z lektury Jankowskiego. W arkuszach rejonowych z poprzednich lat
było ich zwykle 8–9 z 40. Zadania z tematu 6 opierają się na ogólnej wiedzy o realiach biblijnych,
a nie na dosłownym brzmieniu przypisów BT wyd. V, więc warto je sprawdzić w przypisach i Słowniku.

> **Uwaga:** nie są to oficjalne zadania konkursowe. W razie rozbieżności rozstrzyga tekst
> *Pisma Świętego Starego i Nowego Testamentu – Biblii Tysiąclecia* (wyd. V, wersja drukowana).

## Funkcje

- wybór etapu, tematów, rodzaju zadań (a–d / prawda-fałsz), liczby pytań (10 / 20 / 40 / wszystkie) i trybu
- losowa kolejność pytań **i** odpowiedzi przy każdym podejściu
- dwa tryby: sprawdzanie po każdym pytaniu (z wersetem i wyjaśnieniem) albo wynik na końcu
- opcjonalny limit czasu: 1,5 min na zadanie, więc 40 zadań to 60 minut, jak na konkursie
- wynik odniesiony do progu z regulaminu (75% na etapie szkolnym, 80% na rejonowym), z rozbiciem na tematy
- lista błędnych odpowiedzi z wersetami i tryb „Powtórz błędne”

## Struktura

```
index.html         aplikacja (HTML + CSS + logika)
dane-szkolny.js    zadania etapu szkolnego (263, w tym 14 z Ewangelii św. Jana)
dane-rejonowy.js   dodatkowe zadania etapu rejonowego (208)
```

## Źródło

[Strona konkursu 2026/2027](https://kuratorium.krakow.pl/biblijny-konkurs-tematyczny-z-dobra-nowina-przez-zycie-przypowiesci-ewangeliczne-dla-uczniow-szkol-podstawowych-wojewodztwa-malopolskiego-w-roku-szkolnym-2026-2027/)
na stronie Kuratorium Oświaty w Krakowie (regulamin, harmonogram, zakres wymagań).
