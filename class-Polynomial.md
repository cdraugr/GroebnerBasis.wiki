##### There are instructions/comments to some functions and class Polynomial:
---
Despite the fact that `Polynomial` is a template class you can compare for equality, add, multiply and subtract it with `Monomial`.

---
`const Monomial& LeadMonom(int32_t index = 1) const;`<br>
Error if index is invalid (`index <= 0 || index > MonomialSet().size()`).

Returns `index` Monomial sorted by `Comparator`. "Numeration" starts from one.

---
`bool ReductionBy(const Polynomial& other) noexcept;`<br>
Makes one reduction by `other` if it is possible. Returns `true` if any reduction was, else `false`. Change `*this` Polynomial.

---
`friend Polynomial SPolynomial(const Polynomial& ltf, const Polynomial& rht) noexcept;`<br>
Returns S-Polynomial of `lft` and `rht`. If `lft == 0` returns `-rht`, if `rht == 0` returns `lft`.