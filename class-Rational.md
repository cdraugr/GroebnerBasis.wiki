### class Rational

Rational number (fraction) is always stored in a simplified form.

---
`Rational(const i64& = 0, const i64& = 1);`<br>
Default zero. Also you can use it like common `i64`. But basically it's rational numbers.

---
`bool IsInteger() const noexcept;`<br>
Returns `true` if denominator equals one otherwise returns `false`.

---
Operators `<`, `>`, `<=`, `>=`, `==`, `!=`, `+=`, `+`, `-=`, `-`, `*=`, `*`, `/=`, `/` are working like classic operators for integers.

---
`friend std::ostream& operator<<(std::ostream& out, const Rational& rational) noexcept;`<br>
If `rational.IsInteger()` is `true` it will out it like integer otherwise `(numerator / denominator)` (with parentheses). If `rational` less than zero sign minus (`-`) will be before parentheses.

**Example**:
```
int main() {
    Rational num(2, 4);
    std::cout << num << ", " << -num << ", " << num * 2 << '\n';
}
```
Output:
```
(1 / 2), -(1 / 2), 1 
```