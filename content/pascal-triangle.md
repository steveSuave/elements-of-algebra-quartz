# Pascal's Triangle

**Summary**: A triangular table of binomial coefficients in which each row gives the coefficients of $(a+b)^n$; rows sum to powers of 2 and are symmetric.

**Sources**: chapter-1.2.10.pdf

**Last updated**: 2026-04-29

---

## Definition

Pascal's triangle lists the coefficients of the binomial expansion $(a+b)^n$ for $n = 0, 1, 2, \ldots$. Row $n$ contains $n+1$ entries. Euler presents the table up to $n=10$ in [[ch1.2.10-higher-powers-compound]]. (source: chapter-1.2.10.pdf)

## The Table

$$
\begin{array}{ccccccccccc}
& & & & & 1 & & & & & \\
& & & & 1 & & 1 & & & & \\
& & & 1 & & 2 & & 1 & & & \\
& & 1 & & 3 & & 3 & & 1 & & \\
& 1 & & 4 & & 6 & & 4 & & 1 & \\
1 & & 5 & & 10 & & 10 & & 5 & & 1
\end{array}
$$

Entry $k$ (zero-indexed) of row $n$ is the binomial coefficient $\binom{n}{k}$.

## Properties

**Symmetry**: Each row is a palindrome — $\binom{n}{k} = \binom{n}{n-k}$. Euler observes that coefficients "increase from the beginning to the middle, and then decrease in the same order." (source: chapter-1.2.10.pdf)

**Row sum equals $2^n$**: Setting $a=b=1$ in $(a+b)^n = 2^n$ shows the sum of row $n$ is $2^n$. Euler verifies this for rows 1–7. (source: chapter-1.2.10.pdf)

**Pascal's rule** (implicit): Each interior entry equals the sum of the two entries directly above it. This is equivalent to the identity $\binom{n}{k} = \binom{n-1}{k-1}+\binom{n-1}{k}$, which underlies the recursive construction of the table.

## How to Compute Any Row

Euler's direct method: for the $n$th row, write the descending fractions $\tfrac{n}{1},\tfrac{n-1}{2},\ldots,\tfrac{1}{n}$. Start with coefficient 1; each subsequent coefficient is the previous one multiplied by the next fraction. This avoids needing all prior rows. (source: chapter-1.2.10.pdf)

## Connection to Permutations

The permutation interpretation in [[ch1.2.11-transpositions-and-binomial-proof]] explains *why* the entries have these values: $\binom{n}{k} = \dfrac{n!}{k!(n-k)!}$ counts the distinct arrangements of $k$ copies of $b$ among $n$ letters. (source: chapter-1.2.11.pdf)

## Negative and Fractional Rows

When $n$ is negative or fractional, the same coefficient formula generates an infinite sequence. These are the coefficients of the binomial series treated in [[ch1.2.12-irrational-powers-infinite-series]] and [[ch1.2.13-negative-powers-infinite-series]].

## Related pages

- [[binomial-theorem]]
- [[factorials]]
- [[ch1.2.10-higher-powers-compound]]
- [[ch1.2.11-transpositions-and-binomial-proof]]
- [[algebraic-identities]]
