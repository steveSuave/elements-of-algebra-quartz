# Additions Chapter V — Rational Solutions of Quadratic Surds

**Summary**: Lagrange's fifth Addition gives the **first systematic decision procedure** for rationality of $\sqrt{a + bx + cx^2}$. Reducing to the canonical equation $Ap^2 + Bq^2 = z^2$, he constructs a strictly decreasing sequence $A, A', A'', \ldots$ of integer coefficients via residue substitutions $z = nq - Aq'$ with $|n| \le A/2$ and $A \mid n^2 - B$. Termination is guaranteed: either the procedure exhibits a rational solution, or it reaches an impossibility — no trial-and-error required.

**Sources**: additions-5.pdf

**Last updated**: 2026-05-10

---

## Position in the *Additions* (Appendix to Chapter IV)

This chapter occupies Articles 49–60 (pp. 470–477) and is the **centerpiece** of the *Additions*: a complete, finite, mechanical algorithm for a problem Euler treated only by isolated tricks in [[ch2.0.4-surd-rationalization]].

It is the **Appendix to Chapter IV** of the *Additions* — i.e. it depends on the residue-condition lemma of Add. IV Art. 48.

---

## Reduction to the Canonical Form (Arts. 49–51)

### Step 1 — Eliminate the linear term (Art. 49)

For $\sqrt{a + bx + cx^2} = y$, square and rearrange:

$$2cx + b = \sqrt{4cy^2 + b^2 - 4ac}.$$

So $\sqrt{a + bx + cx^2}$ is rational iff $\sqrt{4cy^2 + (b^2 - 4ac)}$ is rational. Setting $A = 4c$, $B = b^2 - 4ac$:

$$\boxed{\sqrt{Ay^2 + B} \text{ rational}}$$

with $A, B \in \mathbb{Z}$ (any signs).

### Step 2 — Strip square factors (Art. 50)

If $A = \alpha^2 A'$ and $B = \beta^2 B'$ where $A', B'$ are square-free, then

$$Ay^2 + B = \alpha^2 A' y^2 + \beta^2 B'.$$

Setting $y' = \alpha y / \beta$ reduces the problem to making $A' y'^2 + B'$ a square (and afterwards $y = (\beta/\alpha) y'$).

**Henceforth assume** $A, B$ square-free.

### Step 3 — Clear denominators (Art. 51)

Write $y = p/q$ with $\gcd(p, q) = 1$. The condition becomes

$$Ap^2 + Bq^2 = z^2$$

for integers $p, q, z$.

**Coprimality lemma**: $\gcd(q, A) = 1$ and $\gcd(p, B) = 1$.

*Proof*: If a prime $\ell$ divided both $q$ and $A$, then $\ell^2 \mid Ap^2$ (since $A$ is square-free, $\ell \mid A$ to the first power; combined with $\ell^2 \mid q^2$, we get $\ell^2 \mid Bq^2 = z^2 - Ap^2$, but $\ell$ divides $Ap^2$ only to the first power — contradiction). Similarly for $\gcd(p, B)$.

---

## Lagrange's Reduction Algorithm (Arts. 52–55)

WLOG $A > B$ in absolute value. The algorithm produces a strictly decreasing sequence $|A|, |A'|, |A''|, \ldots$ until either a square coefficient appears (success) or no valid residue exists (failure).

### Single Reduction Step (Arts. 52–53)

Rewrite $Ap^2 = z^2 - Bq^2$. Since $\gcd(q, A) = 1$, the [[add4-integer-method-linear-y|Add. IV Art. 48 lemma]] gives $z = nq - Aq'$ with $n, q' \in \mathbb{Z}$ and $|n| \le A/2$. Substituting:

$$Ap^2 = (nq - Aq')^2 - Bq^2 = (n^2 - B)q^2 - 2nAqq' + A^2 q'^2.$$

For this to be divisible by $A$, the constant term $n^2 - B$ must be divisible by $A$. Writing $n^2 - B = AA'$ and dividing through by $A$:

$$\boxed{p^2 = A' q^2 - 2nqq' + A q'^2}$$

with

$$A' = \frac{n^2 - B}{A}.$$

### Why $|A'| < |A|$

Since $|n| \le A/2$ and $|B| < |A|$:

$$|A'| = \frac{|n^2 - B|}{|A|} \le \frac{(A/2)^2 + |B|}{|A|} \le \frac{A/4 + 1}{1} \cdot \text{something}$$

— more carefully, $|A'| \le \max(|n^2/A|, |B/A|) < |A|$. So **the new leading coefficient is strictly smaller**.

### Three Outcomes (Art. 53)

After one reduction step, examine $A'$:

1. **$A'$ is a square** → solved by inspection: take $q' = 0$, $q = 1$, $p = \sqrt{A'}$.

2. **$|A'| < |B|$** (or becomes so after stripping square factors) → multiply the equation by $A'$ and use $AA' - n^2 = -B$:

   $$A'p^2 = (A'q - nq')^2 - Bq'^2$$

   so $\sqrt{Bp'^2 + A'} \cdot \sqrt{?}$... rearranging: $By'^2 + C$ must be a square (with $C = A'$, $y' = q'/p$). The roles of "$A$" and "$B$" have **swapped**, with smaller integers. Recurse.

3. **$|A'| \ge |B|$** → set $q = vq' + q''$ with $v$ chosen so $|n - vA'| \le A'/2$, get

   $$p^2 = A' q''^2 - 2n' q'' q' + A'' q'^2$$

   where $n' = n - vA'$, $A'' = (n'^2 - B)/A'$, and again $|A''| < |A'|$. Iterate inside the same problem until reaching outcome 1 or 2.

### Termination (Art. 55)

The descent forces a strictly decreasing sequence of positive integers

$$|A| > |A'| > |A''| > \cdots > |B|,$$

then (after a swap) $|B| > |C| > |D| > \cdots$, and so on. By **infinite descent**, the procedure terminates in finitely many steps with one of:

- A square coefficient (problem solvable, root explicitly constructed by back-substitution)
- An impossibility: at some step no valid $n$ with $|n| \le A^{(k)}/2$ and $A^{(k)} \mid n^2 - B^{(k)}$ exists.

This is the **first complete decision procedure** for rationality of $\sqrt{a + bx + cx^2}$ — see [[lagrange-reduction-algorithm]].

---

## Worked Example 1 — $7 + 15x + 13x^2 = \square$ (Art. 56)

**Setup**: $a = 7$, $b = 15$, $c = 13$. Then $4c = 52$ and $b^2 - 4ac = 225 - 364 = -139$. Need $52y^2 - 139 = \square$.

**Strip square factor**: $A = 52 = 4 \cdot 13$, so reduce to $A = 13$ (and remember to divide final $y$ by 2).

**Setup**: $13p^2 - 139q^2 = z^2$. Since $|139| > |13|$, swap roles: $-139p^2 + 13q^2 = z^2$, i.e. $-139p^2 = z^2 - 13q^2$.

**First reduction**: Need $n$ with $|n| \le 139/2 < 70$ and $139 \mid n^2 - 13$.
- Try $n = 41$: $n^2 - 13 = 1681 - 13 = 1668 = 139 \cdot 12$. ✓
- New equation (divide by $-139$): $p^2 = -12 q^2 + 82 q q' - 139 q'^2$.

$A' = -12$, not a square; $|-12| < |-13|$, so swap. Multiply by $-12$:

$$-12 p^2 = (-12q + 41 q')^2 - 13 q'^2.$$

Setting $y' = q'/p$, need $13 y'^2 - 12 = \square$. Strip square factor of $12 = 4 \cdot 3$: reduce to $13 r^2 - 3 = \square$ (and remember to multiply final $y'$ by 2).

**Second reduction**: $13 r^2 - 3 s^2 = z'^2$. Need $m$ with $|m| \le 13/2 < 7$ and $13 \mid m^2 + 3$.
- Try $m = 6$: $36 + 3 = 39 = 13 \cdot 3$. ✓
- New equation: $r^2 = 3s^2 - 12 s s' + 13 s'^2$.

$A'' = 3$, not a square. Apply Art. 54: set $s = \mu s' + s''$ with $\mu$ chosen so that $|6 - 3\mu| \le 3/2$. Take $\mu = 2$: $6 - 3 \cdot 2 = 0$. New equation:

$$r^2 = 3 s''^2 + s'^2.$$

The coefficient of $s'^2$ is $1 = 1^2$ — a square! **Solved**.

**Simplest solution**: $s'' = 0$, $s' = 1$, $r = 1$, hence $s = \mu = 2$, so $y' = r/s = 1/2$. Doubling for the stripped factor: $y' = 1$.

**Back-substitution**: $q'/p = 1$, so $q' = p$. From $-12 p^2 = (-12q + 41 p)^2 - 13 p^2$ we get $(-12q + 41p)^2 = p^2$, i.e. $-12q + 41p = \pm p$.

- **Case $+$**: $12q = 40p$, so $y = q/p = 10/3$. Halving (for the original square strip): $y = 5/3$.
- **Case $-$**: $12q = 42p$, so $y = q/p = 7/2$. Halving: $y = 7/4$ — but we need to recompute: actually $y = 21/12 = 7/4$, but the chapter writes $y = 21/12$ and then directly substitutes.

Setting $7 + 15x + 13x^2 = (5/3)^2 = 25/9$: $13x^2 + 15x + 7 - 25/9 = 0$, i.e. $117 x^2 + 135 x + 38 = 0$. By the quadratic formula: $x = \frac{-135 \pm 21}{234}$, giving $\boxed{x = -19/39}$ or $\boxed{x = -2/3}$.

The Case $-$ root yields $x = -21/52$ or $x = -3/4$.

### General Parametrization (Art. 57 Scholium)

Once one rational $x = f$ is known with $a + bf + cf^2 = g^2$, **all** rational $x$ making the form a square are given by

$$\boxed{x = \frac{fm^2 - 2gm + b + cf}{m^2 - c}}$$

with $m \in \mathbb{Q}$ a free parameter.

**Proof sketch**: Set $\sqrt{a + bx + cx^2} = g + m(x - f)$ and use $a + bf + cf^2 = g^2$ to eliminate the constants; solving for $x$ gives the formula. This is a chord-method argument: given one rational point on the conic, intersect with a line of variable rational slope $m$ to sweep out all other rational points.

For Example 1 with $f = -2/3$, $g = 5/3$:

$$x = \frac{-(2/3)m^2 - (10/3)m + 15 + 13 \cdot (-2/3)}{m^2 - 13} = \frac{19 - 10m - 2m^2}{3(m^2 - 13)}.$$

This is the general rational expression for all $x$ making $7 + 15x + 13x^2$ a square.

---

## Worked Example 2 — $23y^2 - 5 = \square$ Impossible (Art. 58)

$A = 23$, $B = -5$, both square-free. So $23p^2 - 5q^2 = z^2$.

**First reduction**: Need $n$ with $|n| \le 23/2 < 12$ and $23 \mid n^2 + 5$. Try $n = 0, \pm 1, \ldots, \pm 11$:

$n^2 + 5 \pmod{23}$: $5, 6, 9, 14, 21, 7, 18, 8, 0, \ldots$ — at $n = 8$: $64 + 5 = 69 = 23 \cdot 3$. ✓

(Lagrange notes this is the **only** value.) New equation: $p^2 = 3q^2 - 16 q q' + 23 q'^2$.

$A' = 3$, less than $|B| = 5$. Multiply by $3$ and rearrange:

$$3 p^2 = (3q - 8q')^2 + 5 q'^2.$$

Setting $y' = q'/p$, need $-5 y'^2 + 3 = \square$. Square-free $A_{\text{new}} = 5$, $B_{\text{new}} = 3$.

**Second reduction**: $-5 r^2 + 3 s^2 = z'^2$, i.e. $-5 r^2 = z'^2 - 3 s^2$. Need $m$ with $|m| \le 5/2 < 3$ and $5 \mid m^2 - 3$.

Try $m = 0, 1, 2$: $m^2 - 3 = -3, -2, 1$ — **none divisible by $5$**.

**Conclusion**: The procedure terminates with no valid residue. The original equation $23y^2 - 5 = \square$ has **no rational solution** — proved by exhaustive descent.

This is a remarkable result: **certifying impossibility** in finitely many steps, without ad-hoc tricks. Compare the residue-class arguments of [[ch2.0.5-impossibility-quadratic-squares]] which are typically tailored case-by-case.

---

## Corollary — General Quadratic in Two Unknowns (Art. 59)

If $a + bx + cy + dx^2 + exy + fy^2 = 0$ should be made to admit rational $(x, y)$, solve for $y$:

$$2fy + ex + c = \pm\sqrt{(c - ex)^2 - 4f(a + bx + dx^2)} = \pm\sqrt{\alpha + \beta x + \gamma x^2}$$

where $\alpha = c^2 - 4af$, $\beta = 2ce - 4bf$, $\gamma = e^2 - 4df$. Apply Lagrange's algorithm to $\sqrt{\alpha + \beta x + \gamma x^2}$ — every rational quadratic in two unknowns reduces to the canonical problem.

---

## Forward References (Art. 60 Scholium)

Lagrange points the reader to:

- *Mémoires de l'Académie de Berlin*, **1767**: "Nouvelle Méthode pour résoudre les Problèmes Indéterminés" — the original presentation; **first direct method, no trial**.
- *Mémoires*, **1770** and following: theory of the **form of divisors of $z^2 - Bq^2$** — a precursor to genus theory and quadratic reciprocity. By inspecting the *form* of $A$ alone, one can sometimes certify $Ap^2 = z^2 - Bq^2$ unsolvable without running the full descent.

This connects to the [[brahmagupta-fibonacci-identity|composition law]] developed in Add. II via [[pell-equation|Pell's equation]] and the proto-genus phenomena Euler observed in [[ch2.0.11-quadratic-form-factorization]].

---

## Related pages

- [[lagrange-reduction-algorithm]] — concept page on the descending $A, A', A'', \ldots$ procedure
- [[add4-integer-method-linear-y]] — Art. 48 lemma that justifies $z = nq - Aq'$
- [[ch2.0.4-surd-rationalization]] — Euler's case-by-case rationalization rules (the problem this chapter systematizes)
- [[ch2.0.5-impossibility-quadratic-squares]] — Euler's residue-class impossibility arguments
- [[rationalization]] — concept page on radical elimination
- [[indeterminate-analysis]] — overarching framework
- [[pythagorean-triples]] — Art. 57 parametrization is the chord-method analog for the unit circle
- [[pell-equation]] — Art. 60 forward references
- [[binary-quadratic-forms]] — the form-divisor theory mentioned in Art. 60
- [[infinite-descent]] — the proof technique underlying termination
