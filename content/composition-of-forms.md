# Composition of Forms

**Summary**: A bilinear law $\mathbf X = \mathbf x \star \mathbf x'$ on the indeterminates of a [[norm-forms|norm form]] $N_f$ such that $N_f(\mathbf x) \cdot N_f(\mathbf x') = N_f(\mathbf X)$. For the quadratic form $x^2 + axy + by^2$ this is the [[brahmagupta-fibonacci-identity]]; for higher-degree norm forms Lagrange gives the explicit formulas in terms of the coefficients of the underlying polynomial.

**Sources**: additions-9.pdf (Articles 89, 91), additions-7.pdf (Article 75 for the Pell composition).

**Last updated**: 2026-05-10.

---

## Quadratic case

For the form $\Phi(x,y) = x^2 + axy + by^2$ associated to $s^2 - as + b = 0$:
$$\Phi(x,y) \cdot \Phi(x',y') = \Phi(X,Y),\quad X = xx' - byy',\ Y = xy' + yx' + ayy'.$$
With $a = 0$ this is the classical [[brahmagupta-fibonacci-identity]]
$$(x^2 + by^2)(x'^2 + by'^2) = (xx' - byy')^2 + b(xy' + yx')^2.$$
Iterating the law gives the squaring formula
$$\Phi(x,y)^2 = \Phi(x^2 - by^2,\ 2xy + ay^2)$$
and, for general $m$, formulas via the recurrence $\alpha^k = A^{(k)}\alpha - B^{(k)}$ with $A^{(k+1)} = aA^{(k)} - bA^{(k-1)}$ (additions-9.pdf, Art. 90).

## Pell composition

The quadratic composition specialises in two important ways:

**Pell case** ($a = 0$, $b = -A$): for $\Phi(p,q) = p^2 - Aq^2$,
$$(p^2 - Aq^2)(p'^2 - Aq'^2) = (pp' + Aqq')^2 - A(pq' + p'q)^2.$$
This is the engine behind the Pell composition $t \pm u\sqrt A = (T \pm V\sqrt A)^m$ of additions-7.pdf, Art. 75: each multiplication of a unit-norm element by $T + V\sqrt A$ produces another unit-norm element.

**Cyclotomic case** ($a = -1$, $b = 1$): for $\Phi(x,y) = x^2 - xy + y^2$ (norm form of $\mathbb Z[\zeta_6]$).

## Cubic case

For $\Phi(x,y,z)$ associated to $s^3 - as^2 + bs - c = 0$ (the ten-term form of [[add9-norm-forms-composition]]):
$$\Phi(x,y,z)\cdot \Phi(x',y',z') = \Phi(X,Y,Z)$$
with
- $X = xx' - c(yz' + zy') + aczz'$
- $Y = xy' + yx' - b(yz' + zy') - (ab-c)zz'$
- $Z = xz' + zx' + yy' + a(yz' + zy') + (a^2-b)zz'$

The composition is *associative* and *commutative*, since it descends from polynomial multiplication in $\mathbb Z[\alpha,\beta,\gamma]/\langle s^3 - as^2 + bs - c\rangle$ followed by symmetrisation over the Galois action permuting $\alpha,\beta,\gamma$.

## Higher degrees

The Article 94 sketch indicates the same construction works for any degree $n$: compose by polynomial multiplication mod the defining equation. In modern terms, this is multiplication in the ring $\mathbb Z[s]/(f(s))$, and the norm-multiplicativity is the determinant-multiplicativity of multiplication-by-$\xi$ as a $\mathbb Z$-linear endomorphism of $\mathbb Z[s]/(f(s))$.

## Use as solution machine

Composition laws give a one-shot procedure to convert *one* solution of $N_f(\mathbf x) = N$ into infinitely many: compose with any element of norm $1$ (a "unit"). This is the principle behind:

- The [[pell-equation]] solution generator: from $(t_1, u_1)$ with $t_1^2 - Au_1^2 = 1$, all $(t_m, u_m)$ are obtained by composition.
- The infinite families of [[ch2.0.6-integer-solutions-quadratic-squares]]: seed solution composed with Pell solutions.
- Lagrange's parametric solution of $X^3 + aX^2Y + bXY^2 + cY^3 = V^2$ (additions-9.pdf, Art. 92).

## Related pages

- [[norm-forms]]
- [[brahmagupta-fibonacci-identity]]
- [[binary-quadratic-forms]]
- [[pell-equation]]
- [[add9-norm-forms-composition]]
- [[add7-integer-quadratic-method]]
- [[ch2.0.11-quadratic-form-factorization]]
- [[ch2.0.12-quadratic-form-as-power]]
