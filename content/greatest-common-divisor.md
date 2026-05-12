# Greatest Common Divisor

**Summary**: The greatest common divisor of two integers is found by the Euclidean algorithm — repeated division with remainder — which Euler proves correct via the invariance of the GCD under the operation $a \mapsto a - nb$.

**Sources**: chapter-1.3.7.pdf, additions-1.pdf

**Last updated**: 2026-05-10

---

## Definition

The **greatest common divisor** $\gcd(a, b)$ of two positive integers $a$ and $b$ is the largest integer that divides both. Dividing both terms of a ratio $a:b$ by their GCD reduces it to lowest terms.

When $\gcd(a,b) = 1$, the numbers are **coprime** and the ratio $a:b$ cannot be simplified.

## The Euclidean Algorithm

Divide the larger number by the smaller, then divide the previous divisor by the remainder, and so on:

$$a = q_1 b + r_1, \quad b = q_2 r_1 + r_2, \quad r_1 = q_3 r_2 + r_3, \quad \ldots$$

Stop when a remainder is $0$; the last non-zero remainder is $\gcd(a,b)$.

The sequence $a > b > r_1 > r_2 > \cdots \geq 0$ is strictly decreasing, so the algorithm always terminates.

## Worked examples

| Inputs | Steps | GCD |
|---|---|---|
| $576, 252$ | $576=2\cdot252+72$; $252=3\cdot72+36$; $72=2\cdot36$ | $36$ |
| $504, 312$ | Five steps | $24$; reduces $504:312$ to $21:13$ |
| $625, 529$ | Seven steps | $1$; already coprime |
| $1728, 2304$ | $2304=1\cdot1728+576$; $1728=3\cdot576$ | $576$; reduces to $3:4$ |

## Proof of correctness

**Lemma**: if $d \mid a$ and $d \mid b$, then $d \mid (a - nb)$ for any integer $n$, and conversely if $d \mid b$ and $d \mid (a-nb)$, then $d \mid a$.

**Consequence**: $\gcd(a,b) = \gcd(b, a \bmod b)$.

Each step replaces the pair $(a,b)$ with $(b, r)$ where $r < b$, preserving the GCD. When $r = 0$, the pair is $(p, mp)$ with $\gcd = p$ — which is therefore the GCD of the original pair.

## Connection to fractions

The same algorithm applied to numerator and denominator of a fraction reduces it to lowest terms (§443 in the context of geometrical ratios, and in [[ch1.1.8-properties-of-fractions]] for ordinary fractions).

## Connection to continued fractions

Lagrange observes (Add. I, Art. 4) that recording the *quotients* $q_1, q_2, q_3, \ldots$ of the Euclidean algorithm — instead of the GCD — produces the [[continued-fractions|continued-fraction]] expansion of $a/b$:

$$\frac{a}{b} = q_1 + \cfrac{1}{q_2 + \cfrac{1}{q_3 + \cdots}}.$$

So the same procedure that yields $\gcd(a,b)$ also yields the CF of $a/b$ — and therefore all the [[best-rational-approximations|best rational approximations]] to $a/b$ in lower terms.

## Related pages

- [[ch1.3.7-greatest-common-divisor]]
- [[geometrical-ratio]]
- [[ch1.3.6-geometrical-ratio]]
- [[prime-numbers]]
- [[fractions]]
- [[ch1.1.6-properties-integers-divisors]]
- [[continued-fractions]]
- [[add1-continued-fractions]]
