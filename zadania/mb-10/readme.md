# Klub gier - MB10

Formularz dodawania nowej gry do katalogu zbudowany w oparciu o siatkę oraz walidację Bootstrapa.

## Formularz i walidacja

Formularz korzysta z układu kolumnowego (`row g-3`, klasy `col-*`) oraz natywnej walidacji HTML5 połączonej z klasami Bootstrapa.

| Element | Klasy Bootstrapa | Działanie |
|---|---|---|
| pole tekstowe / liczbowe | `form-control` | standardowe pola formularza |
| lista rozwijana | `form-select` | wybór kategorii gry |
| pole z jednostką | `input-group has-validation` | pole ceny z dopiskiem `zł` |
| pole wyboru | `form-check`, `form-check-input` | potwierdzenie poprawności danych |
| walidacja | `needs-validation`, `was-validated`, `invalid-feedback` | wyświetlanie komunikatów przy błędnych polach |

## Zrzuty ekranu

![Widok formularza](docs/zrzuty/formularz.png)
*Widok formularza dodawania gry w układzie siatki.*

![Błędy walidacji](docs/zrzuty/bledy.png)
*Formularz po próbie wysłania z pustymi lub niepoprawnymi polami.*
