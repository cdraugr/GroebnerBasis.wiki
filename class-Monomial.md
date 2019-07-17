##### There are instructions/comments to some functions and class Monomial:
---
If you will use `std::map` to creating Monomial, remember that numeration of variables starts from zero.<br>
So, `std::map = {{0, 2}}` equals `x_(1)^{2}`.

For `type_name` (coefficient) I use `class Rational`, I think that you can do the same things with it like if you use `int32_t`, but if you find bugs, report me, please.

---
`int32_t GetDegree(int32_t index) const noexcept;`<br>
Member function, which returns degree of `index` variable (numeration starts from zero).

---
`Monomial& operator/=(const Monomial& other);`<br>
`friend Monomial operator/(Monomial this, const monomial& other);`

Throw the runtime error if `other == 0`.<br>
Returns calculated result if `this.IsDividedBy(other) == true` else `0`.

---
`friend Monomial operator,(const Monomial& lft, const Monomial& rht);`<br>
Returns gcd of `lft` and `rht`. `coefficient()` of result equals gcd of two Rationals' (`1` if their `denominators != 1`, else gcd of two numerators).

---
`friend Monomial lcm(const Monomial& lft, const Monomial& rht);`<br>
Returns lcm of `lft` and `rht`. `coefficient()` of result equals lcm of two Rationals' (`lft.coefficient() * rht.coefficient()` if their `denominators != 1`, else lcm of two numerators).