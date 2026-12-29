# 03. OOP, interfejsy i zarządzanie pamięcią

System obiektowy Ferrum stawia na **enkapsulację, kompozycję i interfejsy** oraz **jawny cykl życia bez ukrytego RAII**.

---

## 1. Obiekty (`object`), `public:` i `private:`

```fe
pub object Counter:
    public:
        func create(initial_value: i64) -> Counter:
            return Counter { value: initial_value }

        func destroy(var self):
            self.value = 0

        func current(self) -> i64 = self.value

        func add(var self, delta: i64):
            self.value += delta

    private:
        value: i64
```

### Najważniejsze zasady
- **Domyślna widoczność to `private`**, a bloki `public:` i `private:` działają jak w C++ (zgodnie ze [STYLE_GUIDE.md](../STYLE_GUIDE.md) umieszczamy najpierw `public:`, potem `private:`, a w ramach każdej sekcji najpierw pola, potem metody).
- **Ścisła enkapsulacja:** pola i metody `private:` są niedostępne z zewnątrz obiektu (zarówno przy odczycie `obj.field`, wywołaniu `obj.helper()`, jak i w literale `Obj { ... }`).
- **Kontrola mutowalności `self`:**
  - `func read(self)` — niemutowalne `self` (próba zapisu do pola lub wywołania metody `var self` to błąd kompilacji).
  - `func write(var self)` — mutowalne `self` (można wywołać tylko na zmiennej `var` lub mutowalnym wskaźniku `*Obj`).
- **Metody statyczne** (bez `self`) wywołuje się przez `::`, np. `Counter::create(10)`.
- **Jawny cykl życia (bez RAII):** konwencja fabryk `create(...)` / `with...(...)` oraz jawnego zwalniania `destroy(var self)`. Brak ukrytych destruktorów na wyjściu ze scope'a.

---

## 2. Interfejsy (`interface`) — Fat Pointers i PIC-safe VTables

```fe
pub interface IWriter:
    func writeValue(var self, value: i64) -> i64

pub object SumWriter implements IWriter:
    public:
        func create() -> SumWriter:
            return SumWriter { total: 0 }

        func writeValue(var self, value: i64) -> i64:
            self.total += value
            return self.total

    private:
        total: i64

func feed(writer: IWriter, amount: i64) -> i64:
    return writer.writeValue(amount)
```

### Jak działają interfejsy w runtime
- **0 bajtów narzutu na obiekcie:** konkretny `SumWriter` nie przechowuje ukrytego wskaźnika `vptr`.
- **16-bajtowy fat pointer:** wartość typu `IWriter` składa się z `{ data: *u8, vtable: *u8 }`.
- **Automatyczne pakowanie (boxing):** przekazanie `*SumWriter` (np. `&writer`) w miejsce parametru, zwrotu lub zmiennej typu `IWriter` automatycznie tworzy fat pointer z właściwym vtable.
- **PIC-safe vtables:** tablice metod w sekcji `.rdata` przechowują 64-bitowe przesunięcia relatywne (`fn_rva - vtable_rva`), więc binarki PE64 działają pod ASLR bez relokacji bazowych i są w pełni serializowane w `.fir` (`vtable @vtN [...]`).
- Obiekt może implementować wiele interfejsów: `object Buffer implements IReader, IWriter:`.

---

## 3. Minimalne pojedyncze dziedziczenie (`extends` + `override`)

```fe
pub object BaseWriter implements IWriter:
    public:
        func create() -> BaseWriter = BaseWriter { total: 0 }

        func writeValue(var self, value: i64) -> i64:
            self.total += value
            return self.total

    private:
        total: i64

pub object DoubleWriter extends BaseWriter:
    public:
        func create(multiplier: i64) -> DoubleWriter:
            return DoubleWriter { total: 0, multiplier: multiplier }

        override func writeValue(var self, value: i64) -> i64:
            return BaseWriter::writeValue(self, value * self.multiplier)

    private:
        multiplier: i64
```

- **Prefiksowy układ pamięci:** pola klasy bazowej leżą na offsecie `0`, co umożliwia bezkosztowy upcast `*DoubleWriter -> *BaseWriter`.
- **Jawne `override`:** nadpisanie metody instancji klasy bazowej wymaga słowa kluczowego `override` i dokładnie zgodnej sygnatury (`self`/`var self`, parametry, typ zwrotny).
- **Jawne wywołanie bazowe:** `BaseWriter::writeValue(self, ...)`.
- Interfejsy zaimplementowane przez klasę bazową są dziedziczone, a vtable klasy pochodnej automatycznie wskazuje na nadpisane metody `override`.
