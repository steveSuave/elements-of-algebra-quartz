# Bombelli's Rule

**Summary**: Bombelli's method (16th century) reduces any quartic equation to a cubic by expressing the quartic as a difference of two perfect squares; solving the auxiliary cubic then yields the four roots via two quadratics.

**Sources**: raw/chapter-1.4.14.pdf

**Last updated**: 2026-05-03

---

## Core Idea

Given $x^4 + ax^3 + bx^2 + cx + d = 0$, Bombelli rewrites it as:

$$\left(x^2 + \tfrac{a}{2}x + p\right)^2 = (qx + r)^2$$

so the quartic becomes a **difference of two squares** equated to zero. This factors immediately:

$$\left(x^2 + \tfrac{a}{2}x + p - qx - r\right)\left(x^2 + \tfrac{a}{2}x + p + qx + r\right) = 0$$

Two quadratics, each giving two roots.

## The Auxiliary Cubic

Matching coefficients of the squared form to the original quartic forces (source: chapter-1.4.14.pdf, §767):

$$\boxed{8p^3 - 4bp^2 + (2ac - 8d)p - a^2d + 4bd - c^2 = 0}$$

This is called the **Bombelli cubic** (or resolvent cubic). It has at least one real root $p$ (since every cubic does). Any one root suffices; all three give the same four quartic roots.

Once $p$ is known:

$$q = \sqrt{\tfrac{a^2}{4} + 2p - b}, \qquad r = \frac{ap - c}{2q}$$

(If $q = 0$, use $r = \sqrt{p^2 - d}$ from the third condition.)

## Relation to Bombelli's Life and Cardan

Rafael Bombelli (c. 1526–1572) published this method in his *Algebra* (1572). Euler frames it as the natural next step after [[cardanos-rule]]: reducing degree by one. The principle—that solving degree $n$ presupposes solving degree $n-1$—drives the entire Chapter XIV (source: §765).

## Comparison with Euler's Radical Ansatz

Both Bombelli and Euler's method (Chapter XV, [[ch1.4.15-new-method-quartic]]) reduce the quartic to the same auxiliary cubic, though they arrive at it differently. Euler proves they yield identical roots (§769–770): all three roots of the Bombelli cubic produce the same four quartic roots.

## Related pages

- [[quartic-equations]]
- [[ch1.4.14-bombelli-rule]]
- [[ch1.4.15-new-method-quartic]]
- [[cubic-equations]]
- [[cardanos-rule]]
- [[quadratic-equations]]
- [[equations]]
