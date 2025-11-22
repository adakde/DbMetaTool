# DbMetaTool – Narzędzie do generowania i odtwarzania metadanych Firebird 5.0

DbMetaTool to aplikacja konsolowa stworzona w .NET 8.0, która umożliwia eksportowanie i odtwarzanie metadanych baz danych Firebird 5.0. Obsługuje strukturę domen, tabel oraz procedur, umożliwiając ich zapis do osobnych plików .sql, a następnie ich automatyczne wykonanie.

---

## Wymagania techniczne

Aby skorzystać z aplikacji, wymagane są:

- [.NET 8.0 SDK](https://dotnet.microsoft.com/)
- [Firebird 5.0 Server](https://firebirdsql.org/)
- Zainstalowana biblioteka `FirebirdSql.Data.FirebirdClient` (np. przez NuGet)
- Klient Firebird (np. `fbclient.dll`) dostępny lokalnie w systemie

---

## Obsługiwane operacje

### 1. Tworzenie nowej bazy danych ze skryptów

Tworzy nową pustą bazę danych i wykonuje po kolei skrypty `.sql` w odpowiedniej kolejności.

```bash
DbMetaTool build-db --db-dir "C:\sciezka\do\bazy" --scripts-dir "C:\folder\ze\skryptami"
```

- `--db-dir` – folder, w którym powstanie nowy plik `megadb.fdb`
- `--scripts-dir` – folder zawierający katalogi: `domains`, `tables`, `procedures`

---

### 2. Eksport metadanych z bazy danych

Odczytuje metadane z istniejącej bazy danych i zapisuje każdy obiekt do osobnego pliku `.sql`.

```bash
DbMetaTool export-scripts --connection-string "User=SYSDBA;Password=Qwerty123!;Database=C:\baza\test.fdb;Charset=UTF8" --output-dir "C:\out"
```

- `--connection-string` – dane połączenia do bazy Firebird
- `--output-dir` – folder, do którego zostaną wygenerowane skrypty

---

### 3. Aktualizacja istniejącej bazy danych

Wczytuje i wykonuje skrypty SQL na bazie, która już istnieje.

```bash
DbMetaTool update-db --connection-string "User=SYSDBA;Password=Qwerty123!;Database=C:\baza\test.fdb" --scripts-dir "C:\out"
```

---

## Struktura katalogu skryptów

Pliki generowane lub oczekiwane są w podziale na kategorie:

```
C:\out\
├── domains\
├── tables\
└── procedures\
```

Każdy plik to osobny obiekt, np. `CURRENCY_DOMAIN.sql`, `CUSTOMERS.sql`, `PRC_ADD_ORDER.sql`.

---

## Kolejność wykonywania skryptów

Aby zapewnić poprawność, aplikacja wykonuje skrypty w ustalonej kolejności:

1. Domeny – `CREATE DOMAIN`
2. Tabele – `CREATE TABLE`
3. Procedury – `CREATE PROCEDURE` (z `SET TERM`)

---

## Obsługiwane typy danych

DbMetaTool rozpoznaje i przetwarza następujące typy danych Firebird:

- `INTEGER` – 32-bitowa liczba całkowita (od -2 147 483 648 do 2 147 483 647)
- `BIGINT` – 64-bitowa liczba całkowita (od -9 223 372 036 854 775 808 do 9 223 372 036 854 775 807)
- `NUMERIC(p,s)` – liczba o ustalonej precyzji `p` (precision) i skalowaniu `s` (scale), np. `NUMERIC(10,2)` to liczba do 99999999.99
- `CHAR(n)` – tekst o stałej długości `n`, dopełniany spacjami, np. `CHAR(10)`
- `VARCHAR(n)` – tekst o zmiennej długości do `n` znaków, np. `VARCHAR(100)`
- `DATE` – przechowuje tylko datę (dzień, miesiąc, rok), bez godziny
- `TIME` – przechowuje tylko czas (godzina, minuta, sekunda), bez daty
- `TIMESTAMP` – połączenie daty i czasu
- `BOOLEAN` – wartość logiczna `TRUE` lub `FALSE` (lub `NULL`)

---

## Obsługa błędów i transakcji

- Każdy skrypt wykonywany jest w transakcji (z `rollback` w razie błędu)
- Błędy są wyświetlane wraz z nazwą pliku
- Raporty podsumowują liczbę udanych i błędnych operacji

---

## Uwagi dodatkowe

- Uwaga: w środowisku testowym użyto hasła `Qwerty123!` zamiast domyślnego `masterkey` dla użytkownika `SYSDBA`. Jeśli baza została założona z tym hasłem, należy je uwzględnić w `--connection-string`.

- Skrypty generowane są w kodowaniu UTF-8
- W procedurach stosowana jest składnia `SET TERM ^ ;`
- Aplikacja nie obsługuje: widoków, indeksów, kluczy obcych, triggerów ani generatorów