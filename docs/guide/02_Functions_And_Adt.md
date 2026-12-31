# 02. Funkcje, struktury i ADT (`enum` + `match`)

## 1. Funkcje

### Funkcje blokowe i definite return checking
```fe
pub func clamp(value: i64, low: i64, high: i64) -> i64:
    if value < low:
        return low
    elif value > high:
        return high
    else:
        return value
```
- Każda funkcja blokowa zwracająca typ inny niż `void` (oraz każda funkcja `void ! E`) podlega **definite return checking** — każda ścieżka wykonania musi kończyć się jawnym `return` lub `escape`.
- Parametry są domyślnie niemutowalne; aby modyfikować kopię parametru lokalnie, oznacz go przez `var`:
  ```fe
  func countDown(var remaining: i64) -> i64:
      var steps = 0
      while remaining > 0:
          remaining -= 1
          steps += 1
      return steps
  ```

### Funkcje jednolinijkowe (wyrażeniowe)
Dla krótkich funkcji można użyć formy `= expr`:
```fe
func square(value: i64) -> i64 = value * value
func isDigit(ch: u8) -> bool = ch >= '0' && ch <= '9'
```

### Funkcje jako wartości (`fn(...) -> R`)
Funkcje mogą być przekazywane jako argumenty, trzymane w zmiennych, polach struktur, tablicach i zwracane z innych funkcji:
```fe
struct Operations:
    unary: fn(i64) -> i64
    binary: fn(i64, i64) -> i64

func applyTwice(value: i64, transform: fn(i64) -> i64) -> i64:
    return transform(transform(value))
```
Wskaźniki na funkcje obsługują również zwracanie typów agregatowych (`struct`, `enum`, `T ! E`) przez ukryty parametr `sret`.

---

## 2. Struktury (`struct`)

`struct` to lekki rekord danych (POD — wszystkie pola publiczne, bez metod i vtable):
```fe
pub struct Point:
    x: i64
    y: i64

pub func translate(point: Point, dx: i64, dy: i64) -> Point:
    return Point { x: point.x + dx, y: point.y + dy }
```
- Literał struktury wymaga podania **wszystkich** pól (pominięcie lub duplikacja pola to błąd kompilacji).
- Struktury przekazywane i zwracane przez wartość są kopiowane bezpiecznie przez `sret`.
- Dostęp przez wskaźnik `*Point` automatycznie dereferencjonuje: `point_ptr.x`.

---

## 3. Typy algebraiczne (ADT `enum`)

### Prosty `enum` (skalarny, 8 bajtów)
```fe
pub enum CharKind:
    SPACE
    LOWER
    OTHER = 10
```

### `enum` z ładunkiem (ADT — tagged union)
Warianty mogą przenosić krotki dowolnych typów (również wskaźniki rekurencyjne):
```fe
pub enum Expr:
    INT(i64)
    NEG(*Expr)
    ADD(*Expr, *Expr)
    MUL(*Expr, *Expr)
```
W pamięci ADT zajmuje `alignUp(8 + max_variant_payload, 8)` bajtów (pierwsze 8 bajtów to `tag: i64`).

---

## 4. Wyczerpujący `match`

`match` jest wyrażeniem z **obowiązkową kontrolą wyczerpania przypadków (exhaustiveness checking)**:

```fe
pub func eval(expr: *Expr) -> i64:
    return match *expr:
        Expr::INT(value)       => value
        Expr::NEG(inner)       => -eval(inner)
        Expr::ADD(left, right) => eval(left) + eval(right)
        Expr::MUL(left, right) => eval(left) * eval(right)
```

### Obsługiwane wzorce i funkcje `match`
- Warianty `enum` z destrukturyzacją i pod-wzorcami (`Sign::POS(7)`, `Sign::POS(n)`, `Sign::NEG(var n)`).
- Wzorce wyników `ok(...)` / `ok()` i `err(...)` dla `T ! E` (w tym zagnieżdżone wzorce enumów, np. `err(ConfigError::IO(fe))`).
- Literały całkowite (`0`, `-1`), boolowskie (`true`, `false`), wiązania zmiennych (`x`, `var x`) i wildcard `_`.
- Strażniki `if`:
  ```fe
  match sign:
      Sign::NEG(n) if n > 10 => n + 100
      Sign::NEG(n)           => n
      Sign::ZERO             => 0
      Sign::POS(n)           => n * 2
  ```
  Gałąź ze strażnikiem `if` nie jest traktowana jako pokrywająca wariant bezwarunkowo.
- Wieloliniowe gałęzie wcięte po `=>` oraz jednolinijkowe gałęzie z `return` / `escape` (`ok(v) => return v`, `err(e) => escape e`).
- Gałąź rozbieżna (kończąca się `return` lub `escape`) nie narzuca typu pozostałym gałęziom wyrażenia `match`.

---

## 5. Generyki (`<T, ...>`) — monomorfizacja bez narzutu

Ferrum wspiera parametry typów `<T, U, ...>` dla funkcji, struktur, unii, enumów (ADT) oraz obiektów (w tym z `implements`). Specjalizacje są generowane w czasie kompilacji (zero narzutu w runtime):

```fe
pub struct Pair<A, B>:
    first: A
    second: B

pub enum Option<T>:
    NONE
    SOME(T)

pub func swap<T>(a: *T, b: *T):
    val tmp = *a
    *a = *b
    *b = tmp

// Wywołanie jawne lub z inferencją argumentu typu:
swap<i32>(&x, &y)
swap(&fx, &fy)

// Zagnieżdżone generyki (>> jest dzielone automatycznie):
val nested = Pair<i32, Pair<f32, u8>> {
    first: 1,
    second: Pair<f32, u8> { first: 2.5, second: 3 }
}

// Dopasowanie wzorca dla generycznych ADT (wnioskowane lub jawne):
val out = match opt:
    Option::SOME(v) => v
    Option::NONE    => 0
```
