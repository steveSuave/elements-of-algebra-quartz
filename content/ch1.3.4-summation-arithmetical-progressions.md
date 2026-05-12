# Chapter 1.3.4 — Of the Summation of Arithmetical Progressions

**Summary**: Euler derives the formula for the sum of an arithmetical progression by pairing symmetric terms, and applies it to natural numbers, odd numbers, and a table of progressions starting at 1 with varying differences.

**Sources**: chapter-1.3.4.pdf

**Last updated**: 2026-04-30

---

## Key observation: symmetric pairs (§413–414)

In an arithmetical progression with first term $a$, last term $z$, and common difference $d$, any two terms equidistant from the ends — the $k$-th from the front and the $k$-th from the back — sum to $a + z$:

$$(a + kd) + (z - kd) = a + z.$$

## The summation formula (§415–417)

Write the progression forward and then backward, and add column by column. Each column sums to $a + z$, and there are $n$ columns, giving a total of $n(a + z)$. This total is *twice* the desired sum $S$, so:

$$S = \frac{n(a + z)}{2}.$$

Equivalently: multiply the sum of the first and last term by half the number of terms (or multiply half their sum by the full number of terms).

## Closed form in terms of $a, d, n$ (§420)

Substituting $z = a + (n-1)d$:

$$S = na + \frac{n(n-1)d}{2}.$$

This is the general formula when the last term is not given directly.

## Special cases

**Sum of the first $n$ natural numbers** (§418, 421):

$$1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}.$$

Examples: $\sum_{1}^{100} = 5050$; clock strokes in 12 hours $= \frac{12 \times 13}{2} = 78$.

**Sum of the first $n$ odd numbers** (§422, $d = 2$):

$$1 + 3 + 5 + \cdots + (2n-1) = n^2.$$

The partial sums of the odd-number progression are always perfect squares.

**Table of sums starting at 1 with difference $d$** (§424):

$$S = n + \frac{n(n-1)d}{2}.$$

| $d$ | Sum |
|-----|-----|
| $1$ | $\frac{n^2 + n}{2}$ |
| $2$ | $n^2$ |
| $3$ | $\frac{3n^2 - n}{2}$ |
| $4$ | $2n^2 - n$ |
| $5$ | $\frac{5n^2 - 3n}{2}$ |
| $6$ | $3n^2 - 2n$ |

The pattern continues: for difference $d$ the sum is $\frac{dn^2 - (d-2)n}{2}$.

## Applied problem: horse-and-nails (§419)

A horse is bought for nails: the first costs 5 pence, the second 8, the third 11, increasing by 3 each time, with 32 nails total. The last term is $5 + 31 \times 3 = 98$, and the total cost is $\frac{103 \times 32}{2} = 1648$ pence ($6$ pounds $17$ shillings $4$ pence).

## Related pages

- [[arithmetical-progressions]]
- [[ch1.3.3-arithmetical-progressions]]
- [[ch1.3.5-polygonal-numbers]]
- [[infinite-series]]
