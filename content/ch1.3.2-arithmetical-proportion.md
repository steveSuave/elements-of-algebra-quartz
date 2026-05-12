# Chapter 1.3.2 — Of Arithmetical Proportion

**Summary**: Euler defines an arithmetical proportion as the equality of two arithmetical ratios (differences), identifies its key property — sum of means equals sum of extremes — and introduces continued arithmetical proportions (arithmetical progressions).

**Sources**: chapter-1.3.2.pdf

**Last updated**: 2026-04-30

---

## Definition (§390)

When two arithmetical ratios are equal — that is, when $a - b = p - q$ — the four numbers $a, b, p, q$ are said to form an **arithmetical proportion**, written:

$$a - b = p - q.$$

Example: $12 - 7 = 9 - 4$ (both differences equal $5$).

## Permissible transpositions (§392–393)

Given $a - b = p - q$:

- The second and third terms may be swapped: $a - p = b - q$.
- The proportion may be reversed: $b - a = q - p$.

Example: since $12 - 7 = 9 - 4$, we also have $12 - 9 = 7 - 4$ and $7 - 12 = 4 - 9$.

## The principal property: sum of means = sum of extremes (§394–395)

The most important property of an arithmetical proportion $a - b = p - q$ is:

$$b + p = a + q \quad \text{(sum of means = sum of extremes).}$$

**Proof**: from $a - b = p - q$, add $b + q$ to both sides to get $a + q = b + p$. Conversely, if $b + p = a + q$ then subtracting $b + q$ recovers $a - b = p - q$.

Example: $18 - 13 = 15 - 10$ because $13 + 15 = 18 + 10 = 28$.

## Finding the fourth term (§396)

Given three terms $a, b, p$ of an arithmetical proportion, the fourth term $q$ is:

$$q = b + p - a.$$

Example: first three terms $19, 28, 13$ give $q = 28 + 13 - 19 = 22$, yielding $19 - 28 = 13 - 22$.

## Continued arithmetical proportion and progressions (§397–401)

When the second and third terms coincide (say $a - b = b - c$), we have three numbers whose successive differences are equal. These form a **continued arithmetical proportion**, also called an **arithmetical progression**, written $a : b : c$.

Such a progression may be **increasing** (e.g. $4, 7, 10$) or **decreasing** (e.g. $9, 5, 1$).

From $a - b = b - c$ it follows that $2b = a + c$, so $c = 2b - a$. Using this rule, if the first term is $a$ and the second is $b$, the successive terms are:

$$a,\; b,\; 2b-a,\; 3b-2a,\; 4b-3a,\; 5b-4a,\; 6b-5a, \ldots$$

The general $n$-th term is $a + (n-1)(b-a)$, i.e. $a \pm (n-1)d$ where $d = b - a$ is the common difference. (This is further developed in [[ch1.3.3-arithmetical-progressions]].)

## Related pages

- [[ratios]]
- [[arithmetical-proportion]]
- [[ch1.3.1-arithmetical-ratio]]
- [[ch1.3.3-arithmetical-progressions]]
