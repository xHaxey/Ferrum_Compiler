# 06. Biblioteka standardowa (`std/`)

Biblioteka standardowa leży w katalogu `std/` i jest wykrywana automatycznie przez kompilator. Wszystkie moduły mają nazwy `camelCase` (`std::alloc`, `std::fs`, ...) i pliki `PascalCase` (`Alloc.fe`, `Fs.fe`, ...).

---

## 1. `std::alloc` (`std/Alloc.fe`) — Alokatory pamięci i `ByteBuffer`

Wspólny interfejs alokatora:
```fe
pub interface IAllocator:
    func allocate(var self, byte_count: i64) -> *u8
    func reallocate(var self, memory_ptr: *u8, old_size: i64, new_size: i64) -> *u8
    func free(var self, memory_ptr: *u8)
```

### Dostępne implementacje
- **`ArenaAllocator`** — szybki bump allocator na `VirtualAlloc` (wyrównanie 8 B). Metody: `create(capacity_bytes)`, `destroy()`, `reset()`, `usedBytes()`, `capacityBytes()`.
- **`HeapAllocator`** — alokator ogólnego przeznaczenia na WinAPI (`HeapAlloc`/`HeapReAlloc`/`HeapFree`) ze śledzeniem aktywnych alokacji `liveAllocationCount()`.
- **`PoolAllocator`** — alokator bloków stałego rozmiaru z intruzywną free-listą O(1) (zwracane bloki są zerowane). Metody: `create(block_size, block_capacity)`, `destroy()`, `usedBlockCount()`, `freeBlockCount()`.
- **`DefaultArenaAllocator`** — adapter delegujący do globalnej areny roboczej `std::mem`.

### `ByteBuffer` (kompozycja na dowolnym `IAllocator`)
```fe
var arena = alloc::ArenaAllocator::create(65536)
var buffer = alloc::ByteBuffer::create(&arena, 256)
buffer.writeCString("value=")
buffer.writeI64Decimal(42)
val text = buffer.asCString()
buffer.destroy()
arena.destroy()
```
Dostępne metody: `create`, `destroy`, `clear`, `reserve`, `alignTo`, `writeByte`, `writeU16`, `writeU32`, `writeU64`, `writeBytes`, `writeZeros`, `writeCString`, `writeU64Decimal`, `writeI64Decimal`, `writeHexByte`, `patchByte`, `patchU32`, `patchU64`, `asCString`, `data`, `length`, `capacity`.

---

## 2. `std::fs` (`std/Fs.fe`) — Pliki, katalogi i `IoError`

```fe
pub enum IoError:
    OPEN_FAILED
    STAT_FAILED
    READ_FAILED
    WRITE_FAILED
    ALLOCATION_FAILED

pub struct FileContent:
    data: *u8
    length: i64
```
- Odczyt i zapis z jawną obsługą błędów:
  - `readFile(path: *u8) -> FileContent ! IoError`
  - `readFileWith(allocator: alloc::IAllocator, path: *u8) -> FileContent ! IoError`
  - `writeFile(path: *u8, data: *u8, byte_length: i64) -> void ! IoError`
- Operacje plikowe i katalogowe:
  - `fileExists`, `directoryExists`, `fileModifiedTime` (64-bitowy Windows `FILETIME`)
  - `copyFile`, `deleteFile`, `replaceFileAtomic` (obsługuje bezpieczną podmianę uruchomionego `.exe` na Windows)
  - `pathDirectoryName`, `pathJoin`
  - `createDirectoryRecursive`, `removeDirectoryRecursive`, `walkDirectory(dir, callback: fn(*u8, bool))`

---

## 3. `std::str` (`std/Str.fe`) — Napisy C (`*u8`)

- Porównania i wyszukiwanie: `length`, `equals`, `equalsIgnoreCase`, `toLowerAscii`, `toUpperAscii`, `startsWith`, `endsWith`, `contains`.
- Alokacja i transformacje: `duplicateSlice`, `duplicateSliceWith(allocator, ...)`, `duplicate`, `concat`, `joinWithSeparator`, `replaceExtension`, `trimTrailingLineEndings`.

---

## 4. `std::io` (`std/Io.fe`) — Konsola (`stdout` / `stderr`)

- Wyjście standardowe: `print`, `printLine`, `printBytes`, `printI64`, `printU64`.
- Wyjście błędów: `printError`, `printErrorLine`, `printErrorBytes`, `printErrorI64`, `printErrorU64`.
- Błędy krytyczne: `panic(message)`, `panicAt(file_path, line, message)`.

---

## 5. `std::proc`, `std::hash`, `std::mem`, `std::win`

- **`std::proc` (`Proc.fe`):** `runProcess(cmd) -> i64`, `runProcessCapture(cmd, output_buffer: *alloc::ByteBuffer) -> i64` (przechwytuje `stdout`+`stderr` przez `CreatePipe`).
- **`std::hash` (`Hash.fe`):** kryptograficzny FIPS 180-4 SHA-256: `sha256Bytes(data, len) -> *u8` oraz `sha256File(path) -> *u8 ! fs::IoError` (64-znakowy wielkoliterowy hex).
- **`std::mem` (`Mem.fe`):** `alignUp`, `copyMemory`, `fillMemory`, `compareMemory`, `initDefaultArena`, `arenaAlloc`, `arenaUsedBytes`.
- **`std::win` (`Win.fe`):** bezpośrednie deklaracje `extern "kernel32.dll"` i stałe WinAPI.

---

## 6. `std::utf`, `std::time` i `std::math`

- **`std::utf` (`std/Utf.fe`):** kodowanie i dekodowanie UTF-8 (`decodeUtf8`, `encodeUtf8`, `utf8CharLength`, `isUtf8Continuation`, `utf8NextCharOffset`, `utf8PrevCharOffset`, `utf8CodepointCount`, `REPLACEMENT_CHAR = 0xFFFD`) oraz konwersje UTF-8 ↔ UTF-16 z obsługą par surogatów pod Win32 `W`-API (`utf8ToUtf16`, `cstrToUtf16`, `utf16ToUtf8`, `utf16Length`).
- **`std::time` (`std/Time.fe`):** monotoniczny zegar wysokiej rozdzielczości na `QueryPerformanceCounter` (`monotonicTicks`, `tickFrequency`, `monotonicSeconds`, `monotonicMillis`, `sleepMillis`) oraz obiekt `Instant` (`Instant::now()`, `ticksSince`, `secondsSince`, `millisSince`, `microsSince`, `elapsedSeconds`, `elapsedMillis`, `elapsedMicros`).
- **`std::math` (`std/Math.fe`):** matematyka skalarna IEEE-754 w czystym Ferrum (bez `msvcrt`): stałe (`PI`, `TAU`, `HALF_PI`, `QUARTER_PI`, `E`, `LN2`, `SQRT2`, `DEG_TO_RAD`, `RAD_TO_DEG` + warianty `*_F32`), klasyfikacja (`isNaN`, `isInfinite`, `isFinite`), podstawowe (`abs`, `min`, `max`, `clamp`, `sign`, `lerp`, `inverseLerp`, `smoothstep`), zaokrąglenia (`floor`, `ceil`, `round`, `trunc`, `fract`, `fmod`), analityczne (`sqrt`, `sin`, `cos`, `tan`, `atan`, `atan2`, `exp`, `ln`, `pow` + warianty `*F32`) oraz całkowite (`absI64`, `minI64`, `maxI64`, `clampI64`, `absI32`, `minI32`, `maxI32`, `clampI32`).

---

## 7. Kolekcje generyczne (`std::option`, `std::vec`, `std::string`, `std::map`)

Wszystkie kolekcje przyjmują jawny `alloc::IAllocator` i udostępniają widok `[]T`:

- **`std::option` (`std/Option.fe`):** `Option<T>` (`NONE`, `SOME(T)`).
- **`std::vec` (`std/Vec.fe`):** dynamiczna tablica `Vec<T>` (`create`, `destroy`, `clear`, `reserve`, `push`, `pop`, `get`, `getPtr`, `set`, `insert`, `remove`, `swapRemove`, `asSlice`, `len`, `capacity`, `isEmpty`, `data`).
- **`std::string` (`std/String.fe`):** własnościowy napis UTF-8 `String` zawsze zakończony `\0` (`create`, `fromSlice`, `fromCString`, `destroy`, `clear`, `reserve`, `pushByte`, `pushCodepoint`, `pushSlice`, `pushCString`, `pushI64`, `insertSlice`, `removeRange`, `asSlice`, `asCString`, `byteAt`, `equalsSlice`, `equalsCString`, `len`, `capacity`, `isEmpty`).
- **`std::map` (`std/Map.fe`):**
  - `HashMap<K, V>` (open addressing + FNV-1a dla kluczy wartościowych i struktur: `create`, `destroy`, `clear`, `insert`, `get`, `getPtr`, `contains`, `remove`, `len`, `capacity`, `isEmpty`).
  - `StringMap<V>` (mapa po zawartości kluczy tekstowych `[]u8` / `*u8` z własnością kopii kluczy: `create`, `destroy`, `clear`, `insert`, `insertSlice`, `get`, `getSlice`, `getPtr`, `getPtrSlice`, `contains`, `containsSlice`, `remove`, `removeSlice`, `len`, `capacity`, `isEmpty`).

---

## 8. Wielowątkowość, synchronizacja i diagnostyka runtime (`std::sync`, `std::thread`)

- **`std::sync` (`std/Sync.fe`):**
  - `Mutex` na WinAPI `SRWLOCK` (`create`, `lock`, `unlock`, `tryLock`).
  - `CondVar` na WinAPI `CONDITION_VARIABLE` (`create`, `wait`, `waitTimeout`, `notifyOne`, `notifyAll`).
  - `AtomicI64` i `AtomicU32` oparte o sprzętowe instrukcje x86-64 (`mfence`, `xchg`, `lock xadd`, `lock cmpxchg`): `create`, `load`, `store`, `fetchAdd`, `fetchSub`, `compareExchange`.
- **`std::thread` (`std/Thread.fe`):** `Thread::spawn(entry: fn(*u8) -> u32, arg: *u8) -> Thread ! ThreadError`, `join`, `detach`, `id`, `currentThreadId`, `hardwareConcurrency`.
- **Dyrektywy diagnostyczne:** `@file` (`*u8`), `@line` (`i64`), `@func` (`*u8`), `@assert(cond[, "msg"])`.
