# Cardan's Rule

**Summary**: The formula, derived by Euler following Cardano and Scipio Ferreo, that expresses one root of the depressed cubic $x^3 = fx + g$ as a sum of two nested cube roots.

**Sources**: raw/chapter-1.4.12.pdf

**Last updated**: 2026-05-03

---

## Historical Note

Euler attributes the rule to **Gerolamo Cardano** but notes that it is more properly due to **Scipio Ferreo** (§735), both of whom lived "some centuries since." The rule first appeared in Cardano's *Ars Magna* (1545).

## The Formula

For the **depressed cubic** $x^3 = fx + g$:

$$x = \sqrt[3]{\frac{g + \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}} + \sqrt[3]{\frac{g - \sqrt{g^2 - \tfrac{4}{27}f^3}}{2}}$$

Setting $\Delta = \sqrt{g^2 - \tfrac{4}{27}f^3}$, this is more compactly $x = \sqrt[3]{\tfrac{g+\Delta}{2}} + \sqrt[3]{\tfrac{g-\Delta}{2}}$.

## Derivation

Start from the identity $(a+b)^3 = a^3 + b^3 + 3ab(a+b)$. Setting $x = a + b$:

$$x^3 = (a^3 + b^3) + 3ab \cdot x$$

So $x^3 = fx + g$ is satisfied by $x = a + b$ if:

$$3ab = f \quad \Longrightarrow \quad ab = \frac{f}{3} \quad \Longrightarrow \quad pq = \frac{f^3}{27}$$
$$a^3 + b^3 = g \quad \Longrightarrow \quad p + q = g$$

where $p = a^3$, $q = b^3$. These two symmetric conditions determine $p$ and $q$ via the quadratic $t^2 - gt + f^3/27 = 0$, giving the expressions above.

## Eliminating the $x^2$ Term

Cardan's formula applies only to depressed cubics. Given a general cubic $x^3 + ax^2 + bx + c = 0$, the substitution $x = y - a/3$ removes the $x^2$ term and yields:

$$y^3 - \!\left(\tfrac{1}{3}a^2 - b\right)y + \!\left(\tfrac{2}{27}a^3 - \tfrac{1}{3}ab + c\right) = 0$$

which is then solvable by the formula.

## When the Formula Simplifies

If $\Delta^2 = g^2 - \tfrac{4}{27}f^3$ is a perfect square, the cube roots inside may still be irrational. They collapse to a rational answer only when the cubic has a **rational root**—and only by recognising that the binomials under the cube roots are themselves perfect cubes. Example: $\sqrt[3]{20 + 14\sqrt{2}} = 2 + \sqrt{2}$ (§744).

When **no rational root exists** (casus irreducibilis), the nested radicals are irreducible and are the final form of the answer. Example: $x^3 = 6x + 4 \Rightarrow x = \sqrt[3]{2 + 2\sqrt{-1}} + \sqrt[3]{2 - 2\sqrt{-1}}$ (§749).

## Relation to the Discriminant

The quantity $g^2 - \tfrac{4}{27}f^3$ inside the outer square root is the **discriminant** of the depressed cubic. When it is negative, $\Delta$ is imaginary—the *casus irreducibilis*—which paradoxically occurs precisely when all three roots are real. Compare [[discriminant]] for the quadratic analogue.

## Related pages

- [[ch1.4.12-cardanos-rule]]
- [[cubic-equations]]
- [[ch1.4.10-pure-cubic-equations]]
- [[ch1.4.11-complete-cubic-equations]]
- [[discriminant]]
- [[imaginary-numbers]]
- [[completing-the-square]]
