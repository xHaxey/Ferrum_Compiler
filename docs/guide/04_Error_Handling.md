# 04. Obsługa błędów (`T ! E`, `return` / `escape`, `? escape`, `catch`)

Ferrum nie używa ukrytych wyjątków ze stack unwindingiem (SEH) ani ukrytego RAII. Zamiast tego posiada wbudowany, bezkosztowy typ wyniku `T ! E` oraz jawny podział na dwa słowa kluczowe wyjścia: **`return`** (sukces) i **`escape`** (błąd).

---

## 1. Sygnatury funkcji: bezbłędność domyślna vs `T ! E`

- **Funkcja bez `!` nie może zwrócić błędu** (gwarantowane statycznie przez kompilator — bez potrzeby pisania `noexcept`):
  ```fe
  func add(left: i64, right: i64) -> i64:
      return left + right
  ```
  Użycie `escape` lub `? escape` w takiej funkcji jest **błędem kompilacji**.

- **Funkcja z `-> T ! E` lub `-> void ! E`** jawnie deklaruje w sygnaturze dokładny typ błędu `E`:
  ```fe
  pub func readFile(path: *u8) -> FileContent ! IoError
  pub func writeFile(path: *u8, data: *u8, byte_length: i64) -> void ! IoError
  ```
- Typ błędu `E` może być **dowolnym typem niebędącym `void`**:
  - `enum` (zamknięty, wyczerpująco sprawdzany zbiór wariantów błędów),
  - `object` (z polami, kodem, opisem i metodami pomocniczymi),
  - `struct`,
  - `interface` (np. `IError` dla polimorficznych błędów),
  - wskaźnik lub typ prymitywny.

---

## 2. `return` vs `escape`

```fe
pub object FileError:
    public:
        func create(code: i64, fatal: bool) -> FileError:
            return FileError { code: code, fatal: fatal }

        func errorCode(self) -> i64 = self.code

    private:
        code: i64
        fatal: bool

pub func parsePositive(value: i64) -> i64 ! FileError:
    if value <= 0:
        escape FileError::create(100 - value, true)
    return value * 2

pub func validateNonZero(value: i64) -> void ! FileError:
    if value == 0:
        escape FileError::create(7, false)
    return
```

- `return expr` (lub gołe `return` w funkcji `void ! E`) kończy funkcję ścieżką sukcesu (`tag = 0`).
- `return fallibleCall()` potrafi też bezpośrednio przekazać dalej już gotową wartość `T ! E` tego samego typu.
- `escape error_expr` kończy funkcję ścieżką błędu (`tag = 1`).
- Brak jest jakiejkolwiek niejednoznaczności nawet wtedy, gdy `T` i `E` mają ten sam typ (np. `i64 ! i64`).

---

## 3. Propagacja błędów: `? escape` (3 formy)

Operator `? escape` ma priorytet postfiksowy (nie koliduje z operatorem trójargumentowym `cond ? a : b`) i rozpakowuje `T` w ścieżce sukcesu, a przy błędzie natychmiast wykonuje `escape`:

```fe
// 1) Bezpośrednia propagacja (ten sam lub koercyjny typ błędu, np. *FileError -> IError):
func sumTwoPositive(first: i64, second: i64) -> i64 ! FileError:
    validateNonZero(first)? escape
    return parsePositive(first)? escape + parsePositive(second)? escape

// 2) Propagacja z podmianą na inny błąd:
val workers = parsePositive(raw_workers)? escape ConfigError::MISSING_KEY

// 3) Propagacja z opakowaniem oryginalnego błędu:
val port = parsePositive(raw_port)? escape file_error => ConfigError::IO(file_error)
```

---

## 4. Lokalna obsługa błędów: `catch`

```fe
// Wieloliniowy blok catch z logowaniem i propagacją lub wczesnym return:
val config = loadConfig(mode) catch error:
    logFailure(error)
    escape error

// Jednolinijkowa wartość zapasowa (fallback):
val port = parsePort(text) catch _ => 8080

// Jednolinijkowe wyjście przez escape lub return:
val content = fs::readFile(path) catch _ => return 1

// Lokalna obsługa `void ! E` (bez propagacji):
validateNonZero(value) catch error:
    last_error_code = error.errorCode()
```
Jeśli ciało `catch` rozbiega się na wszystkich ścieżkach (`return` / `escape`), całe wyrażenie zachowuje typ `T`. W przeciwnym razie ciało `catch` musi zwrócić wartość zgodną z `T`.

---

## 5. Dopasowanie wzorców: `match` z `ok(...)` i `err(...)`

Wzorce `ok(...)` (dla `void ! E`: `ok()`) oraz `err(...)` są kontekstowe i wspierają zagnieżdżone wzorce (np. warianty `enum` błędu) z pełną kontrolą wyczerpania:

```fe
val score = match loadConfig(mode):
    ok(cfg)                           => cfg.port
    err(ConfigError::IO(file_error))  => file_error.errorCode()
    err(ConfigError::PARSE_ERROR(ln)) => ln
    err(ConfigError::MISSING_KEY)     => 0
```

Można też łączyć dopasowanie z bezpośrednim `return` lub `escape` w gałęziach:
```fe
val checked = match parsePositive(value):
    ok(v)   => v
    err(fe) => escape ConfigError::IO(fe)
```

---

## 6. Statyczne gwarancje kompilatora

1. **`must_use` dla `T ! E`:** kompilator odrzuci zignorowanie wyniku typu `T ! E` (w tym `void ! E`) w gołej instrukcji, pętli czy gałęzi `if`. Wynik musi zostać obsłużony (`? escape`, `catch`, `match`) albo przypisany do zmiennej.
2. **Definite return checking:** każda ścieżka funkcji blokowej `-> T ! E` lub `-> void ! E` musi kończyć się przez `return` lub `escape`.
3. **Reprezentacja w pamięci:** tagged union `{ tag: i64, payload }` o rozmiarze `alignUp(8 + max(sizeof(T), sizeof(E)), 8)`, obniżany do standardowego IR (100% zgodny z `.fir` roundtrip).
