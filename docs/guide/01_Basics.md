# 01. Podstawy i składnia Ferrum

## 1. Struktura bloków (wcięcia) i komentarze

Ferrum używa **wcięć zamiast nawiasów klamrowych** do definiowania bloków kodu (`func`, `if`, `elif`, `else`, `while`, `for`, `match`, `struct`, `object`, `interface`, `enum`, `public:`, `private:`, `catch`).

- **Spacje i tabulatory są równoprawne:** tabulator przesuwa kolumnę do następnej wielokrotności 4 (`(col + 4) & ~3`).
- **Wewnątrz `()`, `[]` i `{}` wcięcia są ignorowane**, dzięki czemu długie wyrażenia, listy argumentów i literały struktur można dowolnie łamać na wiele linii.
- Średnik `;` jest opcjonalnym separatorem instrukcji w tej samej linii.

### Komentarze
```fe
// Komentarz jednolinijkowy

/* Komentarz blokowy
   /* Komentarze blokowe mogą być zagnieżdżane! */
   nadal wewnątrz zewnętrznego komentarza */
```

---

## 2. Zmienne, stałe i zmienne globalne

| Deklaracja | Mutowalność | Opis |
|---|---|---|
| `val name = expr` | Niemutowalna | Wymaga inicjalizatora; typ może być wywnioskowany lub podany jawnie (`val x: u32 = 10`) |
| `var name: T = expr` | Mutowalna | Wymaga typu, inicjalizatora lub obu (`var count = 0`, `var buf: [u8; 64]`) |
| `const NAME: T = expr` | Stała czasu kompilacji | Wyliczana w czasie kompilacji; dozwolona m.in. jako rozmiar tablicy `[u8; MAX_LEN]` |
| `global g_name: T = expr` | Globalna w sekcji `.data` | Unikaj w kodzie obiektowym (preferuj pola obiektów i `IAllocator`) |

> **Zasada:** Próba przypisania do `val` jest błędem kompilacji.

---

## 3. System typów (wyłącznie 64-bitowy)

Wszystkie wskaźniki i natywne słowa mają **zawsze 64 bity (8 bajtów)**.

### Typy prymitywne
| Typ | Rozmiar | Opis |
|---|---|---|
| `i64` | 8 B | 64-bitowa liczba całkowita ze znakiem (domyślny typ literałów całkowitych) |
| `i32` | 4 B | 32-bitowa liczba całkowita ze znakiem |
| `i16` | 2 B | 16-bitowa liczba całkowita ze znakiem |
| `i8` | 1 B | 8-bitowa liczba całkowita ze znakiem |
| `u64` | 8 B | 64-bitowa liczba całkowita bez znaku |
| `u32` | 4 B | 32-bitowa liczba całkowita bez znaku |
| `u16` | 2 B | 16-bitowa liczba całkowita bez znaku |
| `u8` | 1 B | Bajt (8 bitów bez znaku) |
| `f64` | 8 B | 64-bitowa liczba zmiennoprzecinkowa IEEE-754 (domyślny typ literałów zmiennoprzecinkowych) |
| `f32` | 4 B | 32-bitowa liczba zmiennoprzecinkowa IEEE-754 |
| `bool` | 1 B | `true` lub `false` |
| `void` | 0 B | Brak wartości zwrotnej |

### Typy złożone i pochodne
- **Wskaźniki:** `*T` (`&x` pobiera adres l-wartości, `*p` dereferencjonuje, `p[i]` indeksuje, `null` pasuje do dowolnego `*T`).
- **Tablice o stałym rozmiarze:** `[T; N]` (np. `var scratch: [u8; 256]`; można rzutować na wskaźnik: `scratch cast *u8`).
- **Slice'y (`[]T`):** 16-bajtowy widok `{ ptr: *T, len: i64 }` bez alokacji (`arr[..]`, `arr[1..4]`, `s[..3]`, `s[2..]`, `ptr[0..n]`). Pola `.ptr` i `.len` są tylko do odczytu; indeksowanie `s[i]` oraz krojenie `s[a..b]` posiadają domyślny runtime bounds check (wyjście poza zakres kończy program z `panic`, kod `101`).
- **Struktury, unie, obiekty, interfejsy, enumy (ADT) i generyki `<T, ...>`:** patrz rozdziały [02](02_Functions_And_Adt.md) i [03](03_Oop_And_Interfaces.md).
- **Wskaźniki na funkcje:** `fn(T0, T1) -> R`.
- **Typy wyników z błędem:** `T ! E` oraz `void ! E` (patrz rozdział [04](04_Error_Handling.md)).

### Literały
- Całkowite: dziesiętne (`1_000_000`), szesnastkowe (`0xFF_00`), binarne (`0b1010_0101`).
- Zmiennoprzecinkowe (IEEE-754 `f64` lub koercja do `f32`): `3.14`, `1_000.25`, `1.5e-2`, `2.5E+3`.
- Znakowe (wartość `i64`): `'a'`, `'\n'`, `'\r'`, `'\t'`, `'\0'`, `'\\'`, `'\''`, `'\"'`.
- Napisowe (`*u8`, zakończone zerem `\0`, przechowywane w `.rdata`): `"Hello, Ferrum!\n"`.

### Rzutowanie, `sizeof` oraz dyrektywy czasu kompilacji
```fe
val wide: i64 = -1
val unsigned_val = wide cast u64
val byte_ptr = buffer cast *u8
val pointer_size = sizeof(*u8)   // zawsze 8

// Wbudowywanie plików binarnych (shadery SPIR-V/DXIL, fonty) bezpośrednio do .rdata:
const SHADER_BYTES: *u8 = @embedBytes("shaders/ui.spv")
const SHADER_SIZE: i64  = @embedSize("shaders/ui.spv")
```

### Kontrola layoutu C-ABI: `union`, `@packed`, `@align(N)`
```fe
pub union ColorValue:
    f4: [f32; 4]
    u4: [u32; 4]

@packed
pub struct BmpHeader:
    magic: u16
    file_size: u32

@align(16)
pub struct UniformBuffer:
    color: [f32; 4]
    scale: f32
```
- Wszystkie pola `union` mają offset `0`; literał unii wymaga dokładnie jednego pola (pozostałe bajty są zerowane).
- `@packed` usuwa padding między polami; `@align(N)` (`N` będące potęgą dwójki) wymusza wyrównanie typu i zmiennych lokalnych (do 16 B na stosie).

---

## 4. Operatory i pipeline `|>`

- **Arytmetyczne:** `+`, `-`, `*`, `/`, `%`, unarne `-`, `+`.
- **Bitowe:** `&`, `|`, `^`, `~`, `<<`, `>>` (arytmetyczne dla `i64`, logiczne dla `u*`).
- **Porównania:** `==`, `!=`, `<`, `<=`, `>`, `>=` (uwzględniają znak typu!).
- **Logiczne (short-circuit, wymagają `bool`):** `&&`, `||`, `!`.
- **Przypisania złożone:** `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`.
- **Dostęp do pól i elementów statycznych:** `.` (pola i metody instancji, z automatyczną dereferencją `*Struct` / `*Object`) vs `::` (moduły, warianty `enum`, metody statyczne `Obj::create(...)`).
- **Operator trójargumentowy:** `condition ? value_if_true : value_if_false`.
- **Pipeline `|>`:** przekazuje lewą stronę jako pierwszy argument wywołania po prawej:
  ```fe
  val answer = -15 |> abs |> double |> add(10)
  // równoważne: add(double(abs(-15)), 10)
  ```

---

## 5. Sterowanie przepływem

### `if` / `elif` / `else` (zarówno instrukcja, jak i wyrażenie)
```fe
val sign = if value < 0:
    -1
elif value == 0:
    0
else:
    1
```
Warunek musi mieć dokładnie typ `bool` (brak niejawnej konwersji `i64 -> bool`).

### Pętla `while` oraz `for` po zakresach
```fe
var index = 0
while index < 10:
    index += 1

// Zakres półotwarty 0..count (0, 1, ..., count - 1)
for i in 0..count:
    if i == 2:
        continue
    if i == 8:
        break

// Zakres domknięty 1..=4 (1, 2, 3, 4)
for step in 1..=4:
    total += step

// Iterowanie bezpośrednio po slice'ach []T i tablicach [T; N]
for item in my_slice:
    total += item
```
Zmienna pętli `for` jest niemutowalna w obrębie ciała pętli.
