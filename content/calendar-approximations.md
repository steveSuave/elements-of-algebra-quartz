# Calendar Approximations via Continued Fractions

**Summary**: The Julian, Gregorian, and other intercalation rules approximate the ratio of the tropical year to one civil day. Expressing this ratio as a continued fraction (Add. I, Art. 20) and reading off its convergents yields all "best" intercalation rules — and lets one judge the Gregorian rule against alternatives.

**Sources**: additions-1.pdf

**Last updated**: 2026-05-10

---

## The Underlying Ratio

According to M. de la Caille (used by Lagrange in Add. I, Art. 20), the tropical year is

$$365^\mathrm{d}\, 5^\mathrm{h}\, 48'\, 49''.$$

Its excess over $365^\mathrm{d}$ is $5^\mathrm{h}\, 48'\, 49''$. The ratio

$$\frac{1\text{ civil day}}{\text{annual excess}} = \frac{24^\mathrm{h}}{5^\mathrm{h}\, 48'\, 49''} = \frac{86400}{20929}$$

(in seconds: $86400/20929$). After $20929$ years, the accumulated excess is exactly $86400$ days, so a perfect calendar would intercalate $20929$ extra days every $86400$ years.

---

## Continued-Fraction Expansion

Reducing $86400/20929$ via the [[ch1.3.7-greatest-common-divisor|Euclidean algorithm]] yields the partial quotients

$$4, 7, 1, 3, 1, 16, 1, 1, 15.$$

Building [[convergents]]:

| $k$ | $a_k$ | $p_k$  | $q_k$  |
|-----|-------|--------|--------|
| 0   | 4     | 4      | 1      |
| 1   | 7     | 29     | 7      |
| 2   | 1     | 33     | 8      |
| 3   | 3     | 128    | 31     |
| 4   | 1     | 161    | 39     |
| 5   | 16    | 2704   | 655    |
| 6   | 1     | 2865   | 694    |
| 7   | 1     | 5569   | 1349   |
| 8   | 15    | 86400  | 20929  |

Each convergent $p_k/q_k$ states an intercalation rule: **add $p_k$ days every $q_k$ years**.

---

## Reading Off Calendar Rules

| Convergent | Reading | Status |
|------------|---------|--------|
| $4/1$      | 1 day every 4 years | **Julian calendar** (45 BC); slightly too generous |
| $29/7$     | 7 days every 29 years | Slightly too few intercalations |
| $33/8$     | 8 days every 33 years | Iranian/Khwārizmī solar calendar; very close |
| $128/31$   | 31 days every 128 years | Slightly too generous |
| $161/39$   | 39 days every 161 years | Best convergent with $q < 655$ |
| $2704/655$ | 655 days every 2704 years | |

By the alternation theorem, even-indexed convergents under-intercalate and odd-indexed convergents over-intercalate.

---

## Where Does the Gregorian Rule Fit?

The Gregorian calendar (1582) intercalates $97$ days every $400$ years — i.e., the rate $400/97$ — which is **not** a convergent of de la Caille's $86400/20929$.

Why? Because the Gregorian reformers used Copernicus's slightly different year length, $365^\mathrm{d}\, 5^\mathrm{h}\, 49'\, 20''$, giving the ratio $86400/20960 = 540/131$. Reducing this gives partial quotients $4, 8, 5, 3$, with convergents

$$\frac{4}{1}, \frac{33}{8}, \frac{169}{41}, \frac{540}{131}.$$

Among these, $400/97$ is **also** absent — Lagrange notes that $400/97$ would only appear as a [[semi-convergents|semi-convergent]] between $\frac{33}{8}$ and $\frac{540}{131}$, and even then it sits between the two intermediate fractions $\frac{202}{49}$ and $\frac{371}{90}$. So the Gregorian rule is not optimal even on its own intended ratio — Lagrange remarks that it would have been more accurate to intercalate **90 days every 371 years** instead.

---

## Optimality Critique

By the best-approximation theorem ([[best-rational-approximations]]):

- $161/39$ approximates de la Caille's year better than any rational with denominator $\le 654$, **including the Gregorian $400/97$**.
- If one prefers to keep $400$ as the cycle length, the optimal numerator (per the theorem) would be the principal convergent or semi-convergent whose denominator is closest to $400$ from below.

Lagrange refrains from taking a position on which year-length estimate is correct, since astronomers were still debating this in his time. His point is methodological: the CF furnishes *all* candidate intercalation rules in increasing order of accuracy, and one chooses among them according to what cycle length is socially convenient.

---

## Modern Note

Modern measurements give the tropical year as $365.24219 \ldots$ days, slightly less than de la Caille's $365.24221 \ldots$. The CF of the modern excess $0.24219$ produces convergents close to but not identical with Lagrange's; the Gregorian $400/97 = 0.2425$ is now slightly *too* generous, and the "right" rate is closer to $33/8 = 0.2424$ — vindicating the Persian solar calendar's choice.

---

## Related pages

- [[continued-fractions]]
- [[convergents]]
- [[semi-convergents]]
- [[best-rational-approximations]]
- [[add1-continued-fractions]]
- [[ch1.3.7-greatest-common-divisor]]
