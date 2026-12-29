# 07. Architektura kompilatora i 3-adresowy IR (`.fir`)

Kompilator Ferrum jest w pełni **self-hosted**, napisany w architekturze obiektowej bez zewnętrznych zależności (zero `link.exe`, `lld`, `nasm`, `masm`).

---

## 1. Potok kompilacji (`src/`)

```text
Ferrum.fe (CompilerDriver + 1 ArenaAllocator + DiagnosticBag)
  ├── BuildSystem.fe (compiler::buildSystem)  -> build / run / test / selfhost / clean / init
  └── Kompilacja:
       1. Lexer.fe        (compiler::lexer)        -> tokenizacja wcięć (INDENT/DEDENT/NEWLINE), ADT TokenData
       2. Parser.fe       (compiler::parser)       -> Pratt parser + synchronizacja po błędach
       3. ModuleLoader.fe (compiler::moduleLoader) -> ładowanie modułów + mtime cache + auto std/
       4. TypeChecker.fe  (compiler::typeChecker)  -> analiza typów, OOP/vtable, T ! E, definite return,
                                                      zbieranie wielu błędów (TypeKind::ERROR recovery)
       5. IrLower.fe      (compiler::irLower)      -> obniżanie AST -> 3-adresowy IR (IrProgram)
       6. Ir.fe           (compiler::ir)           -> IrProgram + IrOptimizer (constant folding, AddImm, DCE)
       7. IrCodec.fe      (compiler::irCodec)      -> IrWriter (--dump-ir) i IrReader (standalone .fir)
       8. RegAlloc.fe     (compiler::regAlloc)     -> RegisterAllocator (Linear Scan z rozszerzaniem pętli)
       9. X64Emitter.fe   (compiler::x64Emitter)   -> obniżanie IR -> kod maszynowy x86-64 + fixupy
      10. X64Assembler.fe (compiler::x64Assembler) -> koder instrukcji x86-64 (r0..r15 + 4 KB stack probes)
      11. Pe64Writer.fe   (compiler::pe64Writer)   -> bezpośrednia emisja pliku PE64 (.exe: .text/.rdata/.idata/.data)
```

### Wielobłędowa diagnostyka (`Diagnostics.fe`)
- `DiagnosticBag` kolekcjonuje wszystkie błędy w obrębie danej fazy (`LEXER`, `PARSER`, `MODULE_LOADER`, `TYPE_CHECKER`, `IR_LOWER`, `IR_CODEC`, `BACKEND`).
- Dopiero na granicy fazy `CompilerDriver` zatrzymuje potok (przez `T ! CompilerError` i `? escape`) i wypisuje wszystkie zebrane błędy naraz na `stderr`.

---

## 2. Format tekstowy IR (`.fir`)

Kompilator potrafi zrzucić pośrednią reprezentację (3-adresowy IR z wirtualnymi rejestrami `vN` i etykietami `LN`) przez `--dump-ir` oraz skompilować plik `.fir` samodzielnie do bit-exact identycznego `.exe`:

```fir
; Ferrum 3-Address IR (.fir)
extern @e0 "kernel32.dll" "ExitProcess"
rdata @r0 "Hello from standalone .fir!\n\0"
vtable @vt0 [@f1, @f2]
entry @f0

fn @f0 "main" (params=0, stack=0) {
  v0 = const 42
  ret v0
}
```

### Najważniejsze instrukcje `.fir`
- **Stałe i rejestry:** `const N`, `mov vA`, `param I`, `trunc1/2/4 vA`.
- **Adresy i pamięć:** `addr_local OFF`, `addr_global @gN`, `addr_rdata @rN`, `addr_fn @fN`, `addr_vtable @vtN`, `load1/2/4/8 vPtr`, `store1/2/4/8 vPtr, vVal`, `copy vDst, vSrc, LEN`, `zero vDst, LEN`.
- **Arytmetyka i bity:** `add`, `add_imm`, `sub`, `mul`, `idiv`, `imod`, `udiv`, `umod`, `and`, `or`, `xor`, `shl`, `shr`, `sar`, `neg`, `not`, `lnot`, `tobool`.
- **Porównania i sterowanie:** `cmp_eq/ne/lt/le/gt/ge/ult/ule/ugt/uge`, `LN:`, `jmp LN`, `brz vCond, LN`, `brnz vCond, LN`, `call @fN(...)`, `call_ext @eN(...)`, `call_ind vFn(...)`, `ret vVal`.

---

## 3. Alokacja rejestrów i konwencja wywołań (Win64 ABI)

- **Pula rejestrów Linear Scan (`RegAlloc.fe`):**
  - 3 rejestry caller-saved (`r8`, `r9`, `r10`) — dla wartości nieprzekraczających wywołań funkcji.
  - 7 rejestrów callee-saved (`rbx`, `rsi`, `rdi`, `r12`..`r15`) — dla wartości żywych przez wywołania funkcji.
  - Rejestry robocze emitera (`rax`, `rcx`, `rdx`, `r11`) oraz wskaźniki ramki (`rsp`, `rbp`).
- **Ramka stosu (Win64):** stały obszar argumentów wyjściowych (min. 32 B shadow space), zawsze wyrównany do 16 bajtów, z automatycznymi sondami stron stosu co 4 KB dla dużych ramek.
- **Self-hosting fixed point:** każda zmiana w kompilatorze weryfikowana jest przez `sha256(gen1) == sha256(gen2)` oraz bit-exact zgodność `.fe -> .exe` i `.fe -> .fir -> .exe`.
