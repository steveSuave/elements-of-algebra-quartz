# Ch 1.4.12 — Of the Rule of Cardan, or of Scipio Ferreo

**Summary**: Derives the Cardan–Ferreo formula for solving the depressed cubic $x^3 = fx + g$, shows how to eliminate the $x^2$ term from a general cubic by a linear substitution, and applies both techniques with examples including the casus irreducibilis.

**Sources**: raw/chapter-1.4.12.pdf

**Last updated**: 2026-05-03

---

## When Rational Roots Fail (§734–735)

If an integer-coefficient cubic has no divisor of its constant term as a root, it has **no rational root at all**—not even a fraction. The argument: substituting $x = p/q$ (in lowest terms) into $x^3 - ax^2 + bx - c = 0$ forces the first term to have denominator $q^3$ while all others have smaller denominators, so they cannot sum to zero.

In this case the roots are irrational (or imaginary), and a different method is needed: **Cardan's Rule**, attributed to Gerolamo Cardano but credited more accurately to **Scipio Ferreo** (§735).

## Structure of a Binomial Cube (§736–737)

The key identity:

$$(a + b)^3 = a^3 + b^3 + 3ab(a + b)$$

Setting $x = a + b$ yields:

$$x^3 = a^3 + b^3 + 3abx$$

So any equation of the form $x^3 = 3abx + (a^3 + b^3)$ has the known root $x = a + b$.

## Reducing to Two Conditions (§738–740)

Let $a^3 = p$ and $b^3 = q$, so $ab = \sqrt[3]{pq}$. The equation $x^3 = fx + g$ matches this form when:

$$3\sqrt[3]{pq} = f \quad \text{and} \quad p + q = g$$

From the first condition: $pq = f^3/27$. From the second, squaring: $p^2 + 2pq + q^2 = g^2$. Subtracting $4pq$:

$$(p - q)^2 = g^2 - \frac{4}{27}f^3 \implies p - q = \sqrt{g^2 - \frac{4}{27}f^3}$$

Combined with $p + q = g$:

$$p = \frac{g + \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}, \qquad q = \frac{g - \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}$$

## Cardan's Formula (§741)

For the **depressed cubic** $x^3 = fx + g$, one root is:

$$\boxed{x = \sqrt[3]{\frac{g + \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}} + \sqrt[3]{\frac{g - \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}}}$$

The expression involves nested square and cube roots. See [[cardanos-rule]] for the general concept page.

## Worked Examples (§742–744)

**§742.** $x^3 = 6x + 9$: $f=6$, $g=9$, $g^2 - \tfrac{4}{27}f^3 = 81 - 32 = 49$. Then $x = \sqrt[3]{8} + \sqrt[3]{1} = 2 + 1 = 3$.

**§743.** $x^3 = 3x + 2$: $g^2 - \tfrac{4}{27}f^3 = 4 - 4 = 0$. Then $x = \sqrt[3]{1} + \sqrt[3]{1} = 2$.

**§744.** $x^3 = 6x + 40$ (known root $x = 4$): the formula gives $x = \sqrt[3]{20 + 14\sqrt{2}} + \sqrt[3]{20 - 14\sqrt{2}}$, which looks irrational but simplifies because $(2 + \sqrt{2})^3 = 20 + 14\sqrt{2}$, so $x = (2+\sqrt{2}) + (2-\sqrt{2}) = 4$.

This illustrates a key subtlety: the formula always gives the correct root, but recognising that the nested radicals collapse to a rational number requires further work—and is only possible when a rational root exists.

## Eliminating the $x^2$ Term (§745–746)

Cardan's formula applies directly only to the **depressed cubic** (no $x^2$ term). For a complete cubic $x^3 + ax^2 + bx + c = 0$, substitute:

$$x = y - \frac{a}{3}$$

This kills the quadratic term. Working through the algebra (§746):

$$y^3 - \!\left(\tfrac{1}{3}a^2 - b\right)y + \!\left(\tfrac{2}{27}a^3 - \tfrac{1}{3}ab + c\right) = 0$$

which is now of the form $y^3 = fy + g$ and can be attacked with Cardan's formula.

## Full Example (§747–748)

$x^3 - 6x^2 + 13x - 12 = 0$. Substitute $x = y + 2$:

$$y^3 + y - 2 = 0 \implies y^3 = -y + 2$$

Apply Cardan with $f = -1$, $g = 2$: after simplification, $y = 1$, so $x = 3$. Dividing by $(x-3)$ gives $x^2 - 3x + 4 = 0$, with roots $x = \tfrac{3 \pm \sqrt{-7}}{2}$ (imaginary).

The step of recognising $\sqrt[3]{27 \pm 6\sqrt{21}} = \tfrac{3 \pm \sqrt{21}}{2}$ is possible only because a rational root exists (§748).

## Casus Irreducibilis (§749)

When the equation has **no rational root**, the cube roots in Cardan's formula cannot be simplified further. Example: $x^3 = 6x + 4$ gives $x = \sqrt[3]{2 + 2\sqrt{-1}} + \sqrt[3]{2 - 2\sqrt{-1}}$, which cannot be reduced. (Euler does not use the term *casus irreducibilis*, but this is the phenomenon.) In such cases the preceding chapter's divisor-trial method fails and Cardan's formula is the only recourse.

## Questions for Practice (§749, end)

Eleven practice problems, including $y^3 + 30y = 117$ ($y=3$), $y^3 - 36y = 91$ ($y=7$), and $y^6 - 3y^4 - 2y^2 - 8 = 0$ ($y=2$, treated as a cubic in $y^2$).

## Related pages

- [[cardanos-rule]]
- [[ch1.4.10-pure-cubic-equations]]
- [[ch1.4.11-complete-cubic-equations]]
- [[cubic-equations]]
- [[imaginary-numbers]]
- [[completing-the-square]]
- [[quadratic-equations]]
