# Double and Triple Equalities

**Summary**: A *simple equality* in the Diophantine tradition is one formula to be made a perfect power; a *double equality* is two such conditions on the same unknowns simultaneously, and a *triple equality* three. Lagrange's Add. VI shows that every linear double equality and every linear-in-two-unknowns triple equality reduces to a simple equality solvable by his Add. V algorithm — but two simultaneous quadratics in one unknown produces a **quartic** equality with no general method.

**Sources**: additions-6.pdf

**Last updated**: 2026-05-10

---

## Terminology

| Name | Form | Number of formulas |
|------|------|---------------------|
| Simple equality | $f(x, y, \ldots) = \square$ (or cube, etc.) | 1 |
| Double equality | $f_1 = \square$ and $f_2 = \square$ | 2 |
| Triple equality | $f_1 = f_2 = f_3 = \square$ | 3 |

The **target power** is most often a square (sometimes a cube, as in [[ch2.0.10-cubic-formula-as-cube]] and [[ch2.0.15-questions-cubes]]). Lagrange treats only the square case.

---

## Reducible Cases

Any of the following double or triple equalities reduces, by elimination, to a *simple equality* solvable by [[lagrange-reduction-algorithm|Lagrange's reduction algorithm]]:

### Linear double, one unknown (Add. VI Art. 62)

$$a + bx = \square, \quad c + dx = \square \implies dbu^2 + d(ad - bc) = \square.$$

### Linear double with no constant, one unknown (Add. VI Art. 62)

$$ax^2 + bx = \square, \quad cx^2 + dx = \square \xrightarrow{x = 1/x'} a + bx' = \square, \; c + dx' = \square,$$

then as in the previous case.

### Triple linear, two unknowns (Add. VI Art. 63)

$$ax + by = \square, \quad cx + dy = \square, \quad hx + ky = \square$$

eliminates to a single simple equality

$$\frac{ak - bh}{ad - cb} z^2 - \frac{ck - dh}{ad - cb} = \square \quad \text{where } z = u/t.$$

The full $(x, y)$ solution is then read off from the original first two equations.

---

## Hard Cases

### Double quadratic, one unknown

$$a + bx + cx^2 = \square, \quad \alpha + \beta x + \gamma x^2 = \square.$$

Substituting the [[add5-rational-quadratic-surds|Art. 57 parametrization]] for the first equality into the second produces a **quartic** in the parameter $m$ — no general method.

### Triple linear, one unknown

$$ax + b = \square, \quad cx + d = \square, \quad hx + k = \square$$

(equivalently the two-unknown triple equality with $y = 1$ adjoined as a constraint) — also leads to a quartic.

The hard cases are exactly those where elimination yields a degree-4 condition. **Diophantine quartics escape the Add. V machinery** and were the subject of Add. IX (the secant-and-tangent chord method that historically anticipated elliptic-curve arithmetic).

---

## Connection to the Main Text

Several of Euler's *Questions on Squares* are double equalities in disguise:

- [[ch2.0.14-questions-squares]] §217–218: "If $a + x$ and $a - x$ are both squares, then $a$ is a sum of two squares" — a double equality with no $x^2$ terms (linear case, solvable).
- [[ch2.0.14-questions-squares]] §229–230: "$p^2 + q^2$ and $p^2 + 3q^2$ are never both squares" — double quadratic, proved impossible by infinite descent rather than by Lagrange's method.

For cubes:

- [[ch2.0.15-questions-cubes]] features problems like "find $x$ with $x + 1$ and $x^2 + 1$ both cubes" — a *cube-target* double equality, again outside Lagrange's framework (he treats only square targets).

---

## Related pages

- [[add6-double-triple-equalities]] — the full chapter exposition
- [[add5-rational-quadratic-surds]] — the simple-equality solver invoked by reductions
- [[lagrange-reduction-algorithm]] — the descent procedure applied to each reduced simple equality
- [[ch2.0.14-questions-squares]] — main-text problems that are implicit double equalities
- [[ch2.0.15-questions-cubes]] — main-text problems with cube-target equalities
- [[indeterminate-analysis]] — overarching framework
