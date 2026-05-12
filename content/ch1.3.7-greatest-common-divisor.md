# Ch1.3.7 — Of the Greatest Common Divisor of Two Given Numbers

**Summary**: Presents the Euclidean algorithm for finding the GCD of two integers, works through several examples, and gives a full proof of correctness based on the invariance of the GCD under subtraction.

**Sources**: chapter-1.3.7.pdf

**Last updated**: 2026-05-01

---

## Why the GCD matters (§451)

To reduce a geometrical ratio $a:b$ to its simplest form, both terms must be divided by their **greatest common divisor** (GCD). When two numbers share no common divisor other than 1 (they are *coprime*), the ratio cannot be simplified further. Example: $48:35$ has GCD $1$ and is already in lowest terms.

## The Euclidean Algorithm (§452)

**Rule**: To find $\gcd(a, b)$ with $a > b$:

1. Divide $a$ by $b$; call the remainder $r_1 = a - nb$.
2. Divide $b$ by $r_1$; call the new remainder $r_2$.
3. Continue: divide each divisor by the previous remainder.
4. Stop when a division leaves remainder $0$. That last non-zero divisor is $\gcd(a,b)$.

**Example** — $\gcd(576, 252)$:

$$576 = 2 \cdot 252 + 72, \quad 252 = 3 \cdot 72 + 36, \quad 72 = 2 \cdot 36 + 0.$$

So $\gcd(576, 252) = 36$.

## Further examples (§453–454, §460)

| Pair | GCD | Reduced ratio |
|---|---|---|
| $504, 312$ | $24$ | $21:13$ |
| $625, 529$ | $1$ | already simplest |
| $1728, 2304$ | $576$ | $3:4$ |

## Proof of correctness (§455–459)

**Key lemma**: if $d \mid a$ and $d \mid b$, then $d \mid (a - nb)$ for any integer $n$ (since $a - nb$ is a linear combination). The converse also holds: if $d \mid b$ and $d \mid (a-nb)$, then $d \mid a$.

**Consequence**: the GCD of $a$ and $b$ equals the GCD of $b$ and $(a - nb)$.

Each division step replaces the pair $(a, b)$ with $(b, a - nb)$, preserving the GCD. The remainder $a - nb$ is strictly smaller than $b$, so the sequence of remainders strictly decreases and must eventually reach $0$.

When the remainder is $0$, the last divisor $p$ divides its dividend exactly (of the form $mp$). The pair $(p, mp)$ has GCD $p$, which is therefore also the GCD of the original numbers $a$ and $b$.

## Related pages

- [[greatest-common-divisor]]
- [[ch1.3.6-geometrical-ratio]]
- [[ch1.3.8-geometrical-proportions]]
- [[prime-numbers]]
- [[fractions]]
- [[ch1.1.6-properties-integers-divisors]]
