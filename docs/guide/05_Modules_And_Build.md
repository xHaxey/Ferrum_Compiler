# 05. System modułów i natywny build system (`ferrum.proj`)

## 1. System modułów

Ferrum stosuje **logiczny model modułów** (wiele plików `.fe` może współtworzyć ten sam moduł, a kompilator automatycznie indeksuje katalogi źródłowe i buforuje nagłówki w cache `mtime`).

### Deklaracja modułu i widoczność
Zgodnie ze [STYLE_GUIDE.md](../STYLE_GUIDE.md) nazwy plików są w `PascalCase`, a nazwy modułów w `camelCase`:
```fe
// Plik: src/MathOps.fe
module util::math

pub const BASE: i64 = 10

func privateHelper(value: i64) -> i64 = value * 2

pub func compute(value: i64) -> i64:
    return privateHelper(value) + BASE
```
- Wszystko bez modyfikatora `pub` (`func`, `struct`, `object`, `interface`, `enum`, `const`, `global`, `extern`) jest **prywatne dla modułu**.
- Próba wywołania lub zaimportowania przez `use` prywatnego symbolu innego modułu jest błędem kompilacji.

### Importowanie i `use`
```fe
import std::alloc
import compiler::diagnostics as diag
import util::math

use alloc::IAllocator
use math::{BASE, compute}
use math::*
```
- `import a::b` tworzy domyślny alias równy ostatniemu segmentowi (`b`).
- `import a::b as alias` nadaje własny alias.
- Dostęp kwalifikowany przez `::`: `diag::ErrorPhase::PARSER`, `alloc::ArenaAllocator::create(...)`.
- Katalog biblioteki standardowej `std/` jest wykrywany automatycznie bez konieczności podawania `-I std`.

---

## 2. Manifest projektu `ferrum.proj`

Ferrum nie wymaga Visual Studio, MSBuild, CMake ani skryptów PowerShell. Cały projekt i jego testy opisuje plik `ferrum.proj`:

```text
project "ferrum"

deps:
    "../other_package"     // opcjonalne lokalne zależności (ładuje ich paths: tranzytywnie)

paths:
    src
    std

target ferrum:
    entry: "src/Ferrum.fe"
    out: "build/ferrum.exe"
    subsystem: "console"   // lub "gui" (bez okna konsoli)

selfhost:
    entry: "src/Ferrum.fe"
    out: "build/ferrum.exe"

tests:
    test "example_ok":
        src: "tests/example_ok.fe"
        exit: 42
        stdout: "hello"
        ir_roundtrip: true

    test "example_err":
        src: "tests/example_err.fe"
        expect_error: "if condition must have type bool"
        expect_error: "cannot assign to immutable variable"
```

### Atrybuty bloku `test`
| Atrybut | Opis |
|---|---|
| `src: "..."` | Plik źródłowy `.fe` lub `.fir` (wymagany) |
| `exit: N` | Oczekiwany kod wyjścia procesu |
| `stdout: "..."` | Oczekiwane wyjście `stdout` (po usunięciu końcowego `\r\n`) |
| `stdout_sha256_of: "path"` | Porównuje `stdout` z SHA-256 wskazanego pliku |
| `ir_roundtrip: true` | Kompiluje z `--dump-ir`, następnie kompiluje samo `.fir` i weryfikuje identyczny SHA-256 obu `.exe` |
| `setup_file: "path" => "body"` | Tworzy plik wejściowy przed uruchomieniem testu |
| `expect_file: "path" => "body"` | Weryfikuje dokładną zawartość pliku wyjściowego po teście |
| `expect_error: "..."` | Wymaga błędu kompilacji zawierającego dany podciąg (można podać wiele linii `expect_error` dla testowania wielu diagnostyk naraz!) |

---

## 3. Komendy CLI `ferrum.exe`

### Tryb build systemu
- `ferrum build [target] [--force]` — kompilacja przyrostowa (sprawdza `mtime` plików `.fe`, `.fir` i `ferrum.proj`, używa cache modułów `build\ferrum.modcache` oraz atomowej podmiany binarki `MoveFileExA`).
- `ferrum run [target] [-- args...]` — buduje (jeśli potrzeba) i uruchamia cel.
- `ferrum test [--no-selfhost]` — uruchamia weryfikację self-hostingu (fixed point + `.fir` roundtrip) oraz wszystkie testy z `ferrum.proj`.
- `ferrum selfhost` — buduje `gen1` i `gen2`, weryfikuje `sha256(gen1) == sha256(gen2)` oraz bit-exact `.fir` roundtrip i aktualizuje binarkę docelową.
- `ferrum clean` — czyści `build/` (z zachowaniem aktywnego `build\ferrum.exe`).
- `ferrum init [project_name]` — tworzy `ferrum.proj` i `src\Main.fe`.

### Tryb bezpośredniego kompilatora
```powershell
.\build\ferrum.exe <input.fe|input.fir> [-I <dir>] [--mod-cache <file>] [--dump-ir [out.fir]] [--from-ir] [--subsystem console|gui] [-o <output.exe>]
```
