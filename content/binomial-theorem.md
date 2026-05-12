# Binomial Theorem

**Summary**: The formula expressing $(a+b)^n$ as a sum of terms with binomial coefficients; valid for all integer $n$ as a finite sum and extended to fractional and negative $n$ as an infinite series.

**Sources**: chapter-1.2.10.pdf, chapter-1.2.11.pdf, chapter-1.2.12.pdf, chapter-1.2.13.pdf

**Last updated**: 2026-04-29

---

## Integer Exponents (finite form)

For a non-negative integer $n$:

$$
(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k
$$

where the binomial coefficient is

$$
\binom{n}{k} = \frac{n(n-1)(n-2)\cdots(n-k+1)}{k!} = \frac{n!}{k!(n-k)!}
$$

Each term $\binom{n}{k}a^{n-k}b^k$ has exponents summing to $n$. The coefficients form row $n$ of [[pascal-triangle]]. (source: chapter-1.2.10.pdf)

For $(a-b)^n$, the same formula applies with the signs of odd-position terms negated. (source: chapter-1.2.10.pdf)

## Coefficient Formula (Euler's fractions)

Euler writes the coefficients of the $n$th power using the fraction sequence $\tfrac{n}{1},\tfrac{n-1}{2},\ldots,\tfrac{1}{n}$:

- 1st coefficient = 1
- 2nd coefficient = $\tfrac{n}{1}$
- $k$th coefficient = product of the first $k-1$ fractions

This is numerically identical to $\binom{n}{k-1}$ and allows any coefficient to be computed without Pascal's triangle. (source: chapter-1.2.10.pdf)

## Combinatorial Proof

The coefficient $\binom{n}{k}$ counts the number of distinct orderings of $k$ copies of $b$ and $n-k$ copies of $a$, which equals $n!/\bigl(k!(n-k)!\bigr)$. Proved in [[ch1.2.11-transpositions-and-binomial-proof]]. (source: chapter-1.2.11.pdf)

## General Exponent (infinite series)

The same coefficient formula extends to any real $n$. When $n$ is not a non-negative integer, the series does not terminate:

$$
(a+b)^n = a^n + \frac{n}{1}a^{n-1}b + \frac{n(n-1)}{1\cdot2}a^{n-2}b^2 + \frac{n(n-1)(n-2)}{1\cdot2\cdot3}a^{n-3}b^3 + \cdots
$$

Key cases treated by Euler:

| $n$ | Expression | Chapter |
|-----|-----------|---------|
| $\tfrac{1}{2}$ | $\sqrt{a+b}$ as a series | [[ch1.2.12-irrational-powers-infinite-series]] |
| $\tfrac{1}{3}$ | $\sqrt[3]{a+b}$ as a series | [[ch1.2.12-irrational-powers-infinite-series]] |
| $-1$ | $1/(a+b)$ — geometric series | [[ch1.2.13-negative-powers-infinite-series]] |
| $-2$ | $1/(a+b)^2$ — natural-number coefficients | [[ch1.2.13-negative-powers-infinite-series]] |
| $-3$ | $1/(a+b)^3$ — triangular numbers | [[ch1.2.13-negative-powers-infinite-series]] |

(sources: chapter-1.2.12.pdf, chapter-1.2.13.pdf)

## Verification

Setting $a=b=1$ gives $(1+1)^n = 2^n$, which must equal the sum of all coefficients in the expansion. Euler verifies this for rows 1–7 of the integer table. (source: chapter-1.2.10.pdf)

For the infinite-series cases, Euler verifies by multiplying the series back by the appropriate power of $(a+b)$ and checking that all intermediate terms cancel, leaving 1. (source: chapter-1.2.13.pdf)

## Historical Note

Euler presents what is now called Newton's generalised binomial series, observing that the coefficient formula found for positive integers extends naturally to fractions and negatives. The convergence condition (that the ratio $b/a$ be small) is used implicitly through the iterative recentering procedure, but not stated as a formal criterion. (source: chapter-1.2.12.pdf)

## Related pages

- [[pascal-triangle]]
- [[factorials]]
- [[infinite-series]]
- [[ch1.2.10-higher-powers-compound]]
- [[ch1.2.11-transpositions-and-binomial-proof]]
- [[ch1.2.12-irrational-powers-infinite-series]]
- [[ch1.2.13-negative-powers-infinite-series]]
- [[algebraic-identities]]
- [[powers-and-exponents]]
