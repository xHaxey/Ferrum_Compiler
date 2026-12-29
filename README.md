# Ferrum

**Ferrum** (`.fe`) to wyłącznie **64-bitowy**, statycznie typowany język systemowo-funkcyjno-obiektowy kompilujący się natywnie do plików **Windows x86-64 PE64 (`.exe`)** bez zewnętrznego asemblera ani linkera (`nasm`, `masm`, `link.exe`, `lld`). Kompilator jest w pełni **self-hosted** i posiada własny natywny system budowania (`ferrum.proj`).

---

## Szybki start

### 1. Utworzenie i zbudowanie projektu
```powershell
.\build\ferrum.exe init hello_ferrum
.\build\ferrum.exe run
```

### 2. Przykładowy program w Ferrum
```fe
import std::io

pub enum ParseError:
    EMPTY_INPUT
    NEGATIVE_VALUE(i64)

pub func parsePositive(value: i64) -> i64 ! ParseError:
    if value == 0:
        escape ParseError::EMPTY_INPUT
    if value < 0:
        escape ParseError::NEGATIVE_VALUE(value)
    return value * 2

func double(value: i64) -> i64 = value * 2

func main() -> i64:
    val result = parsePositive(21) catch error:
        match error:
            ParseError::EMPTY_INPUT       => io::printErrorLine("empty input")
            ParseError::NEGATIVE_VALUE(v) => io::printErrorI64(v)
        return 1

    val answer = result |> double
    io::print("Result: ")
    io::printI64(answer)
    io::print("\n")
    return 0
```

### 3. Komendy narzędzia `ferrum.exe`
```powershell
.\build\ferrum.exe build [--force]        # kompilacja przyrostowa projektu z ferrum.proj
.\build\ferrum.exe run [target] [-- args] # zbuduj i uruchom cel
.\build\ferrum.exe test [--no-selfhost]   # self-host fixed-point + .fir roundtrip + testy
.\build\ferrum.exe selfhost               # weryfikacja sha256(gen1) == sha256(gen2) + aktualizacja binarki
.\build\ferrum.exe clean                  # czyszczenie artefaktów build/ (z zachowaniem ferrum.exe)
.\build\ferrum.exe init [project_name]    # utworzenie szkieletu nowego projektu
```

---

## Przewodnik po języku (`docs/guide/`)

| Rozdział | Zakres |
|---|---|
| [01. Podstawy i składnia](docs/guide/01_Basics.md) | Wcięcia, komentarze, `val`/`var`, typy prymitywne, wskaźniki `*T`, tablice, `cast`, operatory, `|>`, pętle, `if`/`elif`/`else`, `?:` |
| [02. Funkcje, struktury i ADT](docs/guide/02_Functions_And_Adt.md) | `func`, funkcje wyrażeniowe `= expr`, definite return, wskaźniki na funkcje `fn(...)`, `struct`, `enum` (ADT) i wyczerpujący `match` |
| [03. OOP, interfejsy i pamięć](docs/guide/03_Oop_And_Interfaces.md) | `object`, `public:`/`private:`, `self`/`var self`, jawne `create`/`destroy`, `interface` (fat pointers + PIC-safe vtables), `extends` i `override` |
| [04. Obsługa błędów](docs/guide/04_Error_Handling.md) | `T ! E`, `void ! E`, `return` vs `escape`, `? escape` (3 formy), `catch`, `match ok/err`, `must_use` |
| [05. Moduły i build system](docs/guide/05_Modules_And_Build.md) | `module`, `import`, `use`, `pub`, manifest `ferrum.proj`, cache modułów i CLI kompilatora |
| [06. Biblioteka standardowa (`std/`)](docs/guide/06_Stdlib.md) | `std::alloc`, `std::fs`, `std::str`, `std::io`, `std::proc`, `std::hash`, `std::mem`, `std::win` |
| [07. IR (`.fir`) i architektura kompilatora](docs/guide/07_Ir_And_Architecture.md) | Modułowy potok OOP, `DiagnosticBag`, 3-adresowy IR `.fir`, alokator rejestrów Linear Scan i emitter x86-64 / PE64 |

## Konwencje kodu
- [STYLE_GUIDE.md](docs/STYLE_GUIDE.md) — oficjalne zasady nazewnictwa, filozofia czytelnego kodu i układ obiektów.
