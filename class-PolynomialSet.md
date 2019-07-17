##### There are instructions/comments to some functions and class PolynomialSet:
---
`bool OneReductionByMe(Polynomial<Comp>&) const noexcept;`<br>
Makes one reduction by current set (starts from greatest in `Lex-Coef Compare`) if it's possible. Returns `true` if any reduction was, else `false`. 

---
`bool ReductionToResByMe(Polynomial<Comp>& poly) const noexcept;`<br>
Reduction `poly` by `*this` to any res. Returns `true` if any reduction was, else `false`. 

---
`friend bool IsGroebnerBasis(const PolynomialSet<OtherComp>& poly_set) noexcept;`<br>
Returns `true` if `poly_set` is Groebner Basis, else `false`. (unpredictable)

---
`bool IsPolynomialInMe(const Polynomial<Comp>& poly) const noexcept;`<br>
Returns `true` if we consider current system as ideal and `poly` in it, else `false`.

---
`PolynomialSet<Comp>& MakeGroebnerBasis() noexcept;`<br>
Using Buchberger Algorithm creates Groebner Basis on current system.