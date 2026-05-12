# Rational Root Theorem

**Summary**: Any rational root of an integer-coefficient monic cubic must be an integer divisor of the constant term; Euler proves this from Vieta's product-of-roots relation and from the impossibility of fractional denominators.

**Sources**: raw/chapter-1.4.11.pdf, raw/chapter-1.4.12.pdf, raw/chapter-1.4.13.pdf

**Last updated**: 2026-05-03

---

## Statement

For a monic cubic with integer coefficients $x^3 - ax^2 + bx - c = 0$, every **rational** root must be an **integer divisor of $c$** (source: chapter-1.4.11.pdf, §722).

## Proof via Vieta (§722)

Since the constant term $c$ equals the product of all three roots $pqr$ (see [[vieta-formulas]]), any root must divide $c$. So when searching by trial, only the divisors of $c$ need be checked.

## Proof via Denominators (§734)

Suppose $x = p/q$ (in lowest terms, $q > 1$) is a root. Substituting into $x^3 - ax^2 + bx - c = 0$:

$$\frac{p^3}{q^3} - a\frac{p^2}{q^2} + b\frac{p}{q} - c = 0$$

The first term has denominator $q^3$; all other terms have denominators $q^2$, $q$, or $1$. Multiplied through by $q^3$, the first term becomes an integer while the rest still contain factors of $q$—a contradiction. Hence no fractional root can exist. If all integer divisors of $c$ fail, the roots are irrational (or imaginary) and Cardan's formula must be used.

## Practical Use

1. Factor the constant term $c$ to list its divisors.
2. Use the sign rule ([[cubic-equations]]) to decide whether to try positive or negative divisors.
3. Substitute each candidate; if one satisfies the equation, divide by $(x - r)$ to reduce to a quadratic.
4. If **no** divisor works, apply [[cardanos-rule]].

For equations with fractional or non-unit leading coefficients, first clear denominators with $x = y/n$ or use $x = 1/z$ when the constant term is 1 (source: chapter-1.4.11.pdf, §723–724).

## Extension to quartics (§756)

The same argument holds for quartics: since the constant term $d = pqrs$ (product of all four roots), any rational root of a monic integer-coefficient quartic must divide $d$ (source: chapter-1.4.13.pdf, §756). After finding a root $r$, divide the quartic by $(x-r)$ to get a cubic solvable by [[cardanos-rule]]. Use [[descartes-sign-rule]] to determine which divisors (positive or negative) to test first.

## Related pages

- [[cubic-equations]]
- [[quartic-equations]]
- [[ch1.4.11-complete-cubic-equations]]
- [[ch1.4.12-cardanos-rule]]
- [[ch1.4.13-quartic-equations]]
- [[descartes-sign-rule]]
- [[vieta-formulas]]
- [[cardanos-rule]]
- [[equations]]
