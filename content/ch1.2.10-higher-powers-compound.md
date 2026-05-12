# Ch 1.2.10 — Of the Higher Powers of Compound Quantities

**Summary**: Extends the study of binomial powers beyond squares and cubes to arbitrary degree, builds the Pascal's triangle coefficient table, and derives a direct formula for any coefficient without computing all preceding powers.

**Sources**: chapter-1.2.10.pdf

**Last updated**: 2026-04-29

---

## Overview (articles 340–341)

After treating squares in [[ch1.2.6-squares-of-compound-quantities]] and cubes in [[ch1.2.9-cubes-and-cube-root-extraction]], Euler generalises to any integer power. For a compound root, the exponent is written outside parentheses: $(a+b)^5$, $(a-b)^6$, etc.

He then computes $(a+b)^n$ by repeated multiplication up to $n=6$:

$$
(a+b)^2 = a^2+2ab+b^2
$$
$$
(a+b)^3 = a^3+3a^2b+3ab^2+b^3
$$
$$
(a+b)^4 = a^4+4a^3b+6a^2b^2+4ab^3+b^4
$$
$$
(a+b)^5 = a^5+5a^4b+10a^3b^2+10a^2b^3+5ab^4+b^5
$$
$$
(a+b)^6 = a^6+6a^5b+15a^4b^2+20a^3b^3+15a^2b^4+6ab^5+b^6
$$

## Powers of $a-b$ (article 342)

The expansion of $(a-b)^n$ has the same absolute terms as $(a+b)^n$, with the sign rule: even-position terms keep $+$, odd-position terms (2nd, 4th, …) get $-$. The reason: $(-b)^k$ alternates sign, giving $-b,+b^2,-b^3,+b^4,\ldots$ (source: chapter-1.2.10.pdf)

## Structure of Terms (article 344)

Ignoring coefficients, every term in $(a+b)^n$ has the form $a^{n-k}b^k$ for $k=0,1,\ldots,n$. The sum of exponents is always $n$. The terms march from $a^n$ down to $b^n$ as $k$ increases. (source: chapter-1.2.10.pdf)

## Pascal's Triangle (article 345)

The coefficients form a triangular table:

| Power | Coefficients |
|-------|-------------|
| 1st | 1, 1 |
| 2nd | 1, 2, 1 |
| 3rd | 1, 3, 3, 1 |
| 4th | 1, 4, 6, 4, 1 |
| 5th | 1, 5, 10, 10, 5, 1 |
| 6th | 1, 6, 15, 20, 15, 6, 1 |
| 7th | 1, 7, 21, 35, 35, 21, 7, 1 |
| 8th | 1, 8, 28, 56, 70, 56, 28, 8, 1 |
| 9th | 1, 9, 36, 84, 126, 126, 84, 36, 9, 1 |
| 10th | 1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1 |

The first and last coefficient in every row is 1. The second coefficient equals the exponent. Coefficients are symmetric (palindromic rows). See [[pascal-triangle]]. (source: chapter-1.2.10.pdf)

## Sum of Coefficients = $2^n$ (article 346)

Setting $a=b=1$ makes every term equal 1, so $(1+1)^n = 2^n$ equals the sum of all coefficients in row $n$. Euler verifies this for rows 1 through 7. (source: chapter-1.2.10.pdf)

## Symmetry of Coefficients (article 347)

Coefficients increase from the first term to the middle, then decrease in the same order. For even powers there is a single largest term in the exact middle; for odd powers, two equal largest terms flank the middle. (source: chapter-1.2.10.pdf)

## Direct Coefficient Formula (articles 348–351)

To find all coefficients of $(a+b)^n$ directly, write the sequence of fractions

$$
\frac{n}{1},\;\frac{n-1}{2},\;\frac{n-2}{3},\;\ldots,\;\frac{1}{n}
$$

Then:

- 1st coefficient = $1$
- 2nd coefficient = $\dfrac{n}{1}$
- $k$th coefficient = product of the first $k-1$ fractions

For the 7th power the fractions are $\tfrac{7}{1},\tfrac{6}{2},\tfrac{5}{3},\tfrac{4}{4},\tfrac{3}{5},\tfrac{2}{6},\tfrac{1}{7}$, giving coefficients $1,7,21,35,35,21,7,1$.

In modern notation the $k$th coefficient of $(a+b)^n$ is the binomial coefficient

$$
\binom{n}{k-1} = \frac{n(n-1)\cdots(n-k+2)}{1\cdot2\cdots(k-1)}
$$

Euler demonstrates the formula applied to the 10th power, and notes it extends to any exponent, exhibiting $(a+b)^{100}$ explicitly. See [[binomial-theorem]]. (source: chapter-1.2.10.pdf)

## Related pages

- [[pascal-triangle]]
- [[binomial-theorem]]
- [[ch1.2.6-squares-of-compound-quantities]]
- [[ch1.2.9-cubes-and-cube-root-extraction]]
- [[ch1.2.11-transpositions-and-binomial-proof]]
- [[ch1.2.12-irrational-powers-infinite-series]]
- [[algebraic-identities]]
- [[powers-and-exponents]]
