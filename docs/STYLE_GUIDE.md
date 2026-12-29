# Ferrum Style Guide & Naming Conventions

## 1. Core Philosophy

1. **Self-documenting code first:** Code should read clearly on its own. If a piece of code needs a comment to explain *what* it is doing, treat that as a signal that the code can be structured or named better.
2. **Performance exception:** When clarity must be traded for measurable performance (e.g. bit-twiddling, lock-free or zero-copy hot paths, low-level x86-64/PE64 layout tricks), sacrificing some readability is acceptable—and **in those cases comments explaining the invariant, trade-off, or algorithm are explicitly encouraged**.
3. **Avoid cryptic abbreviations:** Prefer full, descriptive names (`source_bytes`, `current_position`, `symbol_table`, `emitInstruction`) over abbreviated ones (`src_ptr`, `cur_pos`, `sym_tbl`, `emitInst`). Only shorten a name if it becomes excessively long—and if it does, first ask whether the concept itself is poorly named or doing too much.
   - Well-established universal idioms (`id`, `len`, `cap`, `min`, `max`, `eof`, `ir`, `x64`, `pe64`, `utf8`, `ast`) are fine when unambiguous in context.

---

## 2. Naming Conventions

| Construct | Convention | Examples |
|---|---|---|
| `object`, `struct`, `enum` type | `PascalCase` | `Lexer`, `SourceSpan`, `TokenData`, `IrBuilder`, `ArenaAllocator` |
| `interface` | `I` + `PascalCase` | `IAllocator`, `IWriter`, `IReader`, `ITokenSink` |
| `enum` variants (ADT cases) | `SCREAMING_SNAKE_CASE` | `TokenData::EOF`, `TokenData::INTEGER_LITERAL`, `TokenData::IDENTIFIER` |
| Functions and methods | `camelCase` | `nextToken`, `parseExpression`, `writeByte`, `isEndOfFile`, `withCapacity` |
| Local variables (`val`/`var`), parameters, fields | `snake_case` | `val token_count`, `self.current_position`, `source_length` |
| Constants (`const`) | `SCREAMING_SNAKE_CASE` | `MAX_IDENTIFIER_LENGTH`, `TAB_WIDTH`, `PAGE_READWRITE` |
| Global variables (`global`, avoid in OOP code) | `g_snake_case` | `g_default_heap` |
| Modules | `camelCase` | `module compiler::lexer`, `module compiler::irLower`, `module std::alloc` |
| Filenames | `PascalCase` | `Lexer.fe`, `IrLower.fe`, `Pe64Writer.fe`, `Alloc.fe` |
| `extern` foreign functions (Win32 / C ABI) | Original DLL symbol name | `VirtualAlloc`, `CreateFileA` (isolated in `Std::Win`; wrapped as `camelCase` in higher modules) |
| Unused / ignored bindings | `_` or `_name` | `val _ = sink.emitToken(token)`, `_unused_context: i64` |

### Acronyms
- In `PascalCase`: treat acronyms as normal words so boundaries stay unambiguous:
  - Good: `IrBuilder`, `Pe64Writer`, `X64Emitter`, `AstNode`, `Sha256`, `IAllocator`
  - Avoid: `IRBuilder`, `PE64Writer`, `X64IREmitter`, `SHA256`
- In `camelCase`: lowercase when leading, capitalized as a word when trailing:
  - Good: `irBuilder`, `emitIr`, `writePe64`, `isEof`, `sha256File`
- In `snake_case` / `SCREAMING_SNAKE_CASE`: normal lowercase/uppercase words (`ir_builder`, `PE64_HEADER_SIZE`).

---

## 3. Lifecycle & Method Naming (Explicit, Non-RAII Model)

Ferrum uses explicit resource management without hidden RAII destructors:

- **Construction / factories (static methods on `object`):**
  - `create(...) -> Self` — primary constructor / factory (`Lexer::create(...)`, `ArenaAllocator::create(...)`).
  - `from...(...)` / `with...(...)` — alternative named constructors (`DynBuf::withCapacity(...)`, `StringSlice::fromCString(...)`).
- **Cleanup & reuse:**
  - `destroy(var self)` — release owned resources explicitly.
  - `reset(var self)` — clear state for reuse without releasing backing memory.
- **Queries & mutations:**
  - Boolean predicates: `is...`, `has...`, `can...` (`isEmpty()`, `hasErrors()`, `canAdvance()`).
  - Simple accessors without redundant `get` prefix: `length()`, `capacity()`, `position()`, `data()`.
  - Mutators: `set...` or an action verb (`push()`, `append()`, `clear()`, `advance()`).
  - Read-only vs mutating behavior is already enforced by `self` vs `var self`.

---

## 4. `object` Layout & Member Ordering

Inside every `object` declaration:
1. **`public:` block first**, then **`private:` block**.
2. Within each visibility block, declare **fields first**, then a blank line, then **methods** — keep fields and methods cleanly separated even at the same visibility level.
3. Within `public:` methods, order: factories (`create`, `with...`, `from...`) → lifecycle (`destroy`, `reset`) → main public API.
4. No `_` or `m_` prefix on private fields — mandatory `self.` already distinguishes fields from locals and parameters, and `private:` defines access.

---

## 5. Reference Example

```fe
// File: src/Lexer.fe
module compiler::lexer

import std::alloc as alloc
use alloc::IAllocator

const MAX_IDENTIFIER_LENGTH: i64 = 256
const TAB_WIDTH: i64 = 4

pub struct SourceSpan:
    line: i64
    column: i64
    byte_length: i64

pub enum TokenData:
    EOF
    NEWLINE
    IDENTIFIER(*u8, i64)
    INTEGER_LITERAL(i64)
    STRING_LITERAL(*u8, i64)

pub struct Token:
    data: TokenData
    span: SourceSpan

pub interface ITokenSink:
    func emitToken(var self, token: Token)

pub object Lexer:
    public:
        error_count: i64

        func create(source_bytes: *u8, source_length: i64, allocator: IAllocator) -> Lexer:
            return Lexer {
                error_count: 0,
                source_bytes: source_bytes,
                source_length: source_length,
                current_position: 0,
                current_line: 1,
                current_column: 1,
                allocator: allocator
            }

        func destroy(var self):
            self.current_position = self.source_length

        func isEndOfFile(self) -> bool = self.current_position >= self.source_length

        func nextToken(var self) -> Token:
            self.skipHorizontalWhitespace()
            if self.isEndOfFile():
                return self.makeToken(TokenData::EOF, 0)
            val current_byte = self.peekByte(0)
            if current_byte >= 48 && current_byte <= 57:
                return self.readIntegerLiteral()
            return self.readIdentifier()

        func tokenizeAll(var self, sink: ITokenSink):
            while !self.isEndOfFile():
                val token = self.nextToken()
                sink.emitToken(token)

    private:
        source_bytes: *u8
        source_length: i64
        current_position: i64
        current_line: i64
        current_column: i64
        allocator: IAllocator

        func peekByte(self, offset: i64) -> u8:
            val index = self.current_position + offset
            if index >= self.source_length:
                return 0 cast u8
            return *(self.source_bytes + index)

        func skipHorizontalWhitespace(var self):
            while !self.isEndOfFile() && self.peekByte(0) == 32:
                self.current_position += 1
                self.current_column += 1

        func makeToken(self, data: TokenData, byte_length: i64) -> Token:
            return Token {
                data: data,
                span: SourceSpan {
                    line: self.current_line,
                    column: self.current_column,
                    byte_length: byte_length
                }
            }

        func readIntegerLiteral(var self) -> Token: ...
        func readIdentifier(var self) -> Token: ...
```
