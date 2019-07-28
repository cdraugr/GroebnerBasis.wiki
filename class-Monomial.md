##### There are instructions/comments to some functions and class Monomial:
---
If you will use `std::map` to creating Monomial, remember that numeration of variables starts from zero.<br>
So, `std::map = {{0, 2}}` equals `x_(1)^{2}`.

---
`int32_t GetDegree(int32_t index) const noexcept;`<br>
Member function, which returns degree of `index` variable (numeration starts from zero).

---
`Monomial& operator/=(const Monomial& other);`<br>
`friend Monomial operator/(Monomial this, const monomial& other);`

Returns calculated result if `this.IsDividedBy(other) == true` else throw the runtime error.