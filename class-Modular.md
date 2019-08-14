### class Modular

```
template <u64 TBase>
class Modular;
```
Class realise ring of integers modulo `Tbase`. `Tbase` must be prime.

---
`const i64& GetNumber() const noexcept;`<br>
Returns number modular `TBase`.

---
Operators `<`, `>`, `<=`, `>=`, `==`, `!=`, `+=`, `+`, `-=`, `-`, `*=`, `*`, `/=`, `/`, `<<` are working like classic operators for integers but modular `TBase`.

---
`friend Modular<OtherBase> InverseElement(const Modular<TBase>& num);`<br>
Returns `num^(-1)` for non-zero numbers. Else error.