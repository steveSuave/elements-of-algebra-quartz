# Ch 1.4.10 — Of Pure Equations of the Third Degree

**Summary**: Defines pure (incomplete) cubic equations $x^3 = a$, shows by polynomial division that every cubic has three roots, and derives the two imaginary cube roots alongside the real one.

**Sources**: raw/chapter-1.4.10.pdf

**Last updated**: 2026-05-03

---

## Definition (§706)

A cubic equation is **pure** when it contains only the cube of the unknown—no $x^2$ or $x$ term:

$$x^3 = a, \qquad x^3 = \frac{a}{b}, \quad \text{etc.}$$

## Basic Solution (§707)

Extract the cube root of both sides:

$$x^3 = a \implies x = \sqrt[3]{a}, \qquad x^3 = \frac{a}{b} \implies x = \frac{\sqrt[3]{a}}{\sqrt[3]{b}}$$

This gives one value immediately, but Euler asks whether more roots exist.

## Three Roots of a Pure Cubic (§708–713)

By analogy with quadratics (which always have two roots), Euler investigates how many roots a cubic has.

**Example (§709–711).** For $x^3 = 8$, the real root $x = 2$ means $x - 2$ divides $x^3 - 8$:

$$x^3 - 8 = (x - 2)(x^2 + 2x + 4) = 0$$

Setting the quadratic factor to zero:

$$x^2 + 2x + 4 = 0 \implies x = -1 \pm \sqrt{-3}$$

These two additional roots are imaginary, but Euler verifies directly that $(-1 \pm \sqrt{-3})^3 = 8$.

**General case (§712–713).** Let $c = \sqrt[3]{a}$, so $a = c^3$. Then:

$$x^3 - c^3 = (x - c)(x^2 + cx + c^2) = 0$$

The quadratic factor gives:

$$x = \frac{-c \pm \sqrt{-3c^2}}{2} = \frac{-1 \pm \sqrt{-3}}{2} \cdot c$$

Every pure cubic $x^3 = a$ therefore has **three roots**:

| # | Root |
|---|------|
| 1 | $x = \sqrt[3]{a}$ |
| 2 | $x = \dfrac{-1 + \sqrt{-3}}{2} \cdot \sqrt[3]{a}$ |
| 3 | $x = \dfrac{-1 - \sqrt{-3}}{2} \cdot \sqrt[3]{a}$ |

Only the first is real; the other two are [[imaginary-numbers]]. This pattern generalises: an $n$th root has $n$ distinct values (§713 remark).

## Worked Problems (§714–718)

Five word problems reduce to $x^3 = k$:

| § | Problem | Equation | Answer |
|---|---------|----------|--------|
| 714 | Square times quarter-part = 432 | $\tfrac{1}{4}x^3 = 432$ | $x = 12$ |
| 715 | Fourth power ÷ half + 14¼ = 100 | $x^3 = \tfrac{343}{8}$ | $x = \tfrac{7}{2}$ |
| 716 | Officers, horsemen, foot-soldiers; total pay 13000 fl | $13x^3 = 13000$ | $x = 10$ officers |
| 717 | Merchants' partnership; profit 2662 sequins | $2x^3 = 2662$ | $x = 11$ partners |
| 718 | Cheeses exchanged for egg-laying hens; revenue 72 sous | $\tfrac{1}{24}x^3 = 72$ | $x = 12$ cheeses |

## Related pages

- [[ch1.4.11-complete-cubic-equations]]
- [[ch1.4.12-cardanos-rule]]
- [[cubic-equations]]
- [[imaginary-numbers]]
- [[ch1.4.9-nature-quadratic-equations]]
- [[cube-roots]]
