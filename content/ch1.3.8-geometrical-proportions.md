# Ch1.3.8 — Of Geometrical Proportions

**Summary**: Defines a geometrical proportion as the equality of two geometrical ratios, proves that the product of extremes equals the product of means, derives the Rule of Three, and establishes how proportions may be transposed, combined, and scaled.

**Sources**: chapter-1.3.8.pdf

**Last updated**: 2026-05-01

---

## Definition (§461–462)

A **geometrical proportion** is an equality of two geometrical ratios:

$$a : b :: c : d \quad \iff \quad \frac{a}{b} = \frac{c}{d}.$$

Read: "*$a$ is to $b$ as $c$ is to $d$*". Here $a, d$ are the **extremes** and $b, c$ the **means**.

**Example**: $8:4::12:6$, since both ratios equal $2$.

## Product of extremes equals product of means (§463–465)

**Theorem**: $a:b::c:d \iff ad = bc$.

*Proof (→)*: From $\tfrac{a}{b}=\tfrac{c}{d}$, multiply both sides by $b$: $a = \tfrac{bc}{d}$. Multiply by $d$: $ad = bc$.

*Proof (←)*: From $ad = bc$, divide by $bd$: $\tfrac{a}{b} = \tfrac{c}{d}$.

This is the central computational tool for all work with proportions.

## Transpositions (§466)

From $ad = bc$ any of the following proportions are equally valid:

| | |
|---|---|
| $b : a :: d : c$ | invert both ratios |
| $a : c :: b : d$ | swap inner pair |
| $d : b :: c : a$ | swap outer pair |
| $d : c :: b : a$ | fully reverse |

## Derived proportions (§467–468)

Starting from $a:b::c:d$, i.e. $ad = bc$:

$$a + b : a :: c + d : c, \qquad a - b : a :: c - d : c,$$
$$a + b : b :: c + d : d, \qquad a - b : b :: c - d : d.$$

These generalise to: for any integers $m,n,p,q$,

$$ma + nb : pa + qb :: mc + nd : pc + qd.$$

*Proof*: the product of the extremes and of the means both simplify to $mpac + (np+mq)bc + nqbd$ after substituting $ad = bc$.

## Finding the fourth term — Rule of Three (§470–471)

Given $a:b::c:d$ with $d$ unknown:

$$d = \frac{bc}{a}.$$

This is the basis of the **Rule of Three**: given three quantities in proportion, compute the fourth by multiplying the second by the third and dividing by the first.

**Example**: $24:15::40:d$ gives $d = \tfrac{15 \times 40}{24} = 25$.

## Properties when proportions share terms (§472–473)

- If $a:b::c:d$ and $a:f::c:g$ (same first and third terms), then $b:d::f:g$.
- If $a:b::c:d$ and $f:b::c:g$ (same mean terms), then $a:f::g:d$.

## Multiplying two proportions (§474–476)

If $a:b::c:d$ and $e:f::g:h$, then multiplying term-by-term:

$$ae : bf :: cg : dh.$$

*Proof*: $ad = bc$ and $eh = fg$ imply $adeh = bcfg$, which is exactly $ae \cdot dh = bf \cdot cg$.

Conversely, any product equality $ad = bc$ yields valid proportions such as $a:c::b:d$ or $a:b::c:d$.

## Related pages

- [[geometrical-proportion]]
- [[ch1.3.6-geometrical-ratio]]
- [[ch1.3.7-greatest-common-divisor]]
- [[ch1.3.9-observations-proportion-utility]]
- [[ratios]]
- [[ch1.3.2-arithmetical-proportion]]
