# Ch 1.4.9 – Of the Nature of Equations of the Second Degree

**Summary**: Explains why quadratics always have exactly two solutions by factoring into linear factors, derives Vieta's formulas relating roots to coefficients, determines when roots are real vs. imaginary via the discriminant, and shows how a known root yields the second by polynomial division.

**Sources**: raw/chapter-1.4.9.pdf

**Last updated**: 2026-05-03

---

## The fundamental principle

Any product of factors equals zero if and only if at least one factor is zero (source: chapter-1.4.9.pdf, §692). This is the key that unlocks the double solution.

**Example**: $x^2 - 12x + 35 = 0$ factors as $(x-5)(x-7) = 0$. The two solutions $x=5$ and $x=7$ arise because each factor can be set to zero independently.

## Every quadratic has exactly two solutions

A degree-2 polynomial always factors into exactly **two** linear factors $(x-p)(x-q)$. Three factors would give degree 3; one factor degree 1. Therefore every quadratic has exactly two roots — no more, no less (§703). The roots may be:

- Two distinct real values
- A repeated real value ($p = q$)
- Two complex conjugate values

## Vieta's formulas (§695)

Expanding $(x-p)(x-q) = x^2 - (p+q)x + pq$ and comparing with $x^2 - ax + b = 0$:

$$p + q = a \qquad (\text{sum of roots} = \text{coefficient of } x)$$
$$p \cdot q = b \qquad (\text{product of roots} = \text{constant term})$$

These hold even when the roots are imaginary. For example, $x^2 - 6x + 10 = 0$ has roots $3 + \sqrt{-1}$ and $3 - \sqrt{-1}$; their sum is $6$ and their product is $10$ (§701).

See [[vieta-formulas]].

## Sign rules for roots (§696–697)

For the equation $x^2 \pm ax \pm b = 0$:

| Signs of $ax$ term and $b$ | Nature of roots |
|---------------------------|-----------------|
| $-ax$, $+b$ (i.e. $x^2 - ax + b$) | Both roots positive |
| $+ax$, $-b$ (i.e. $x^2 + ax - b$) | One positive, one negative |
| $+ax$, $+b$ (i.e. $x^2 + ax + b$) | Both roots negative |

## Constructing a quadratic from given roots (§698)

To form an equation with roots $p$ and $q$: write $(x-p)(x-q) = 0$. Example: roots $7$ and $-3$ give $(x-7)(x+3) = x^2 - 4x - 21 = 0$.

## Equal roots (§699)

When both roots are equal ($p = q$), the quadratic is a perfect square: $(x-p)^2 = x^2 - 2px + p^2 = 0$. Solving gives $x = p \pm \sqrt{0} = p$ twice.

## The discriminant — real vs. imaginary roots (§700–702)

For $x^2 - ax + b = 0$, the solution is $x = \tfrac{a}{2} \pm \sqrt{\tfrac{a^2}{4} - b}$.

- If $b < \tfrac{a^2}{4}$: two distinct real roots.
- If $b = \tfrac{a^2}{4}$: two equal real roots.
- If $b > \tfrac{a^2}{4}$ (equivalently $4b > a^2$): both roots are imaginary — the equation is **impossible**.

For the general form $fx^2 - gx + h = 0$, the roots are imaginary when $4fh > g^2$, i.e., four times the product of the leading and constant coefficients exceeds the square of the linear coefficient (§702). See [[discriminant]].

**Key remark** (§702): imaginary roots admit no approximation (unlike irrational real roots), since no real number can be made arbitrarily close to $\sqrt{-5}$.

## Finding the second root from the first (§704–705)

If $x = p$ is one root of the quadratic $x^2 + ax + b = 0$, then $(x-p)$ is a factor. Polynomial long division gives the other linear factor $(x-q)$, and hence the second root.

**Example**: knowing $x = 3$ is a root of $x^2 + 4x - 21 = 0$, divide by $(x-3)$ to obtain $(x+7)$, giving the second root $x = -7$.

## Related pages

- [[quadratic-equations]]
- [[vieta-formulas]]
- [[discriminant]]
- [[completing-the-square]]
- [[ch1.4.5-pure-quadratic-equations]]
- [[ch1.4.6-mixt-quadratic-equations]]
- [[imaginary-numbers]]
- [[equations]]
