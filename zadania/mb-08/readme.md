# Katalog gier - MB8

Prosta strona katalogu gier zrobiona na Bootstrapie (siatka i klasy pomocnicze).

## Użyte klasy

| Element | Klasy | Po co |
|---|---|---|
| kontener | `container` | wyśrodkowanie strony i ograniczenie szerokości |
| główny układ | `row g-4` | podział na menu boczne i gry |
| menu kategorii | `col-12 col-lg-3` | pełna szerokość na telefonie, pasek z lewej od `lg` |
| lista gier | `col-12 col-lg-9` | reszta miejsca obok menu |
| siatka gier | `row g-3` | rząd na kafelki z odstępem |
| kafelek (kolumna) | `col-12 col-md-6 col-xl-4` | 1, 2 albo 3 gry w rzędzie |
| wygląd kafelka | `border rounded p-3 h-100 bg-body-tertiary shadow-sm` | ramka, odstęp w środku, tło i równa wysokość |

## Zrzuty ekranu

![Widok 400 px](docs/zrzuty/waski.png)
*400 px - wszystko w jednej kolumnie.*

![Widok 800 px](docs/zrzuty/sredni.png)
*800 px - menu u góry, gry w 2 kolumnach.*

![Widok 1400 px](docs/zrzuty/szeroki.png)
*1400 px - menu po lewej, gry w 3 kolumnach.*
