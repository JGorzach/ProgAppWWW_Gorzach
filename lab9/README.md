v1.8
## Zadanie 2.
Używam stylu PSR-12 we wszystkich zmienianych plikach: 4 spacje, bez wcięcia całego pliku, klamra funkcji w nastepnym wierszu, } else {.
Panel - sesja w lab8 było już sprawdzanie zalogowania i session_version było już w jednej funkcji sprawdzSesjeAdmina(). Dlatego dodałem funkcję pobierzPodstronePoId() zapytanie SELECT ... WHERE id = :id i obsługa 404/500 powtarzało się, wymagajSesjiAdmina() która sprawdza czy sesja jest admina jak nie jest to zwracała 403
## Zadanie 3.
| Żadanie | Metoda i adres | Pole wejsciowe | Sprawdzenie | Operacja | Sukces | Błąd |
|---|---|---|---|---|---|---|
| Odczyt podstrony | `GET index.php?idp=filmy` | `idp` | `index.php`: typ string i wzorzec `^[a-z0-9-]{1,20}$` | `PokazPodstrone()`: `SELECT ... WHERE alias = :alias AND status = 1 LIMIT 1` | 200, strona z filmami | 404 (zły format lub brak opublikowanego rekordu), 500 (baza) |
| Zapis edycji w CMS | `POST admin/admin.php` | `csrf_token`, `akcja=edytuj`, `id`, `tytul`, `tresc`, `status` | `sprawdzTokenCsrfFormularza('csrf_admin')` → `wymagajSesjiAdmina()` → `walidujId/Tytul/Tresc/Status` (treść przez HTML Purifier) | `pobierzPodstronePoId()` + `UPDATE page_list ... WHERE id = :id` | 303 → `admin.php?komunikat=zapisano` | 403 (CSRF/sesja), 400 (dane), 404 (brak id), 409 (szkic strony głównej), 500 |
| Formularz kontaktowy | `POST index.php?idp=kontakt` | `csrf_token`, `email`, `temat`, `tresc` | CSRF → `walidujDaneKontaktu()` → limit 30 s | `wyslijMailSmtp()`: od/do z `cfg_mail.php`, e-mail klienta tylko jako `Reply-To` | 303 → `?idp=kontakt&komunikat=wyslano`, 1 wiadomość | 403, 400 (błędy przy polach), 429, 503 (SMTP) |
| Nowe hasło | `POST reset_hasla.php` | `csrf_token`, `akcja=zmien_haslo`, `token`, `haslo1`, `haslo2` | CSRF → `walidujFormatTokenu()` (64 hex) → `walidujNoweHaslo()` (równe, ≥12 znaków, ≤72 bajty) | `ustawNoweHaslo()`: jeden `UPDATE ... WHERE reset_token_hash = :hash AND reset_expires_at > UTC_TIMESTAMP()` | 303 → `admin/admin.php?komunikat=haslo_zmienione` | 403, 400 (zły/użyty/wygasły link lub złe hasło), 500 |
## Zadanie 4
| Zapytanie | Ile wierszy | Co to zapewnia |
|---|---|---|
| `SELECT id, page_title, page_content FROM page_list WHERE alias = :alias AND status = 1 LIMIT 1` | 0 lub 1 | `alias` ma klucz `UNIQUE`, więc równość wskazuje najwyżej 1 wiersz; `LIMIT 1` dodatkowo ogranicza wynik |
| `SELECT alias, page_title FROM page_list WHERE status = 1 ORDER BY id` (menu) | wszystkie opublikowane | celowo **bez LIMIT** – menu musi pokazać każdą opublikowaną stronę, kolejność `ORDER BY id` |
| `UPDATE page_list SET ... WHERE id = :id` / `DELETE FROM page_list WHERE id = :id` | 0 lub 1 | `id` to klucz główny; o wyborze rekordu decyduje `WHERE`. Wcześniej `pobierzPodstronePoId()` zwraca 404, gdy rekordu nie ma |

EXPLAIN:
```sql
EXPLAIN SELECT id, page_title, page_content FROM page_list WHERE alias = 'filmy' AND status = 1 LIMIT 1;
```
| type | possible_keys | key | key_len | ref | rows |
|---|---|---|---|---|---|
| const | alias | **alias** | 82 | const | 1 |

## Zadanie 5
| Plik | Odpowiada za |
|---|---|
| `index.php` | **widok** strony publicznej: walidacja `idp`, menu, treść, 404/500, osadzenie formularza kontaktu |
| `includes/showpage.php` | **dostęp do bazy** dla stron publicznych: `PokazPodstrone()`, `PobierzMenu()` |
| `includes/contact.php` | formularz kontaktowy (`PokazKontakt`, `walidujDaneKontaktu`, `WyslijMailKontakt`) i prośba o link resetu (`PrzypomnijHaslo`) |
| `includes/poczta.php` | **wysyłka**: jedna wspólna funkcja SMTP `wyslijMailSmtp()` + konfiguracja z `cfg_mail.php` |
| `includes/bezpieczenstwo.php` | start sesji, tokeny CSRF, limit częstotliwości (wspólne dla wszystkich stron) |
| `admin/admin.php` | **panel CMS**: logowanie, sprawdzanie sesji, lista/dodawanie/edycja/usuwanie podstron |
| `reset_hasla.php` | sprawdzenie linku resetu (GET) i ustawienie nowego hasła (POST) |
| `lab4.php`, `includes/produkty.php`, `includes/naglowek.php` | katalog produktów z filtrem i wyborem w sesji |
| `status.php` | odpowiedź tekstowa dla AJAX (`js/lab3.js`) |
| `cfg*.example.php` | przykładowe konfiguracje; prawdziwe `cfg*.php` są w `.gitignore` |
| `sql/` | skrypty SQL: struktura, dane, tabela kont |

## Sprawdzanie działania 
| Próba | Przed | Po |
| --- | --- | --- |
| Widok i katalog | Działa | Działa |
| Edycja i dostęp do CMS | Działa | Działa |
| Kontakt i poczta | Działa, ale popsuta tresc maila "Temat klienta: Array" | Działa, temat poprawiony |
| Reset hasła i sesja | Działa | Działa |
| Błąd danych przy edycji | Działa | Działa |
| Start z czystje kopii | Nie dotyczy | Dział |
