# Chapter XIII – Of the Calculation of Interest

**Summary**: Applies geometrical progressions and logarithms to compound interest, including annual additions or withdrawals, present value, and annuities.

**Sources**: raw/chapter-1.3.13.pdf

**Last updated**: 2026-05-02

---

## Simple interest

Simple interest is computed by the Rule of Three: interest $= \text{principal} \times \text{rate} / 100$. For principal $860l.$ at 5%: interest $= 860 \times 5 / 100 = 43l.$ (§540).

## Compound interest

With compound interest the interest is added to the principal each year, so the base for the next year's interest grows. At 5% interest, a principal $a$ becomes $\tfrac{21}{20}a$ after one year, $\left(\tfrac{21}{20}\right)^2 a$ after two years, and in general (§544):

$$A_n = \left(\frac{21}{20}\right)^n a \qquad (\text{5\% rate})$$

More generally, at rate $p$%:

$$\boxed{A_n = \left(\frac{100 + p}{100}\right)^n a}$$

This is a geometrical progression in $n$.

## Computing compound interest with logarithms

For large $n$, compute via logarithms (§546):

$$\log A_n = n \log\!\left(\frac{21}{20}\right) + \log a$$

where $\log(21/20) = \log 21 - \log 20 = 1.3222193 - 1.3010300 = 0.0211893$.

**Example** (§547): $a = 1000l.$, $n = 100$, rate 5%:
$$100 \times 0.0211893 + 3.0000000 = 5.1189300 \implies A_{100} = 131\,501l.$$

**Example** (§548): $a = 3452l.$, $n = 64$, rate 6%:
$$\log(53/50) = 0.0253059;\quad 64 \times 0.0253059 + \log 3452 = 5.1576484 \implies 143\,763l.$$

For very large $n$ more decimal places of $\log(21/20)$ are needed (§549); $a = 1l.$ at 5% for 500 years gives $\approx 39\,323\,200\,000l.$

## Principal with annual additions

If a fixed sum $b$ is added each year in addition to compound interest, the principal after $n$ years is (§550–551):

$$\left(\frac{21}{20}\right)^n (a + 20b) - 20b$$

This is derived by summing the geometric series of contributions. Computed via logarithms:
$$\log\!\left[\left(\tfrac{21}{20}\right)^n(a+20b)\right] = n\log\!\left(\tfrac{21}{20}\right) + \log(a + 20b)$$
then subtract $20b$.

**Example** (§552): $a = 1000l.$, $b = 100l.$, $n = 25$: amount $= 8159.1l.$

**Finding the time**: given the same parameters, when does the principal reach $1\,000\,000l.$? (§553)

$$3000\left(\tfrac{21}{20}\right)^n = 1\,002\,000 \implies \left(\tfrac{21}{20}\right)^n = 334$$
$$n = \frac{\log 334}{\log(21/20)} = \frac{2.5237465}{0.0211893} = 119 \text{ years, 1 month, 7 days}$$

## Principal with annual withdrawals

If $b$ is withdrawn each year, the principal after $n$ years is (§554–555):

$$\left(\frac{21}{20}\right)^n (a - 20b) + 20b$$

This is obtained from the addition formula by replacing $+b$ with $-b$. If $a < 20b$ the principal decreases to zero.

**Example** (§557): $a = 100\,000l.$, $b = 6000l.$ (interest = 5000l., so overspending by 1000l./yr):
$$20\,000\left(\tfrac{21}{20}\right)^n = 120\,000 \implies n = \frac{\log 6}{\log(21/20)} = \frac{0.7781513}{0.0211893} = 36 \text{ years, 8 months, 22 days}$$

## Interest for fractional years

The exponent $n$ need not be an integer (§558–559). For time $n = d/365$ (days):
$$A = \left(\frac{21}{20}\right)^{d/365} a$$
Computed by logarithms as before.

**Example** (§559): $a = 100\,000l.$, 8 days at 5%:
$$\tfrac{8}{365} \times 0.0211893 = 0.0004644;\quad \log A = 5.0004644 \implies A = 100\,107l.; \quad \text{interest} = 107l.$$

## Present value

Since $20l.$ at present grows to $21l.$ in one year, a sum $a$ due in one year is currently worth only $(20/21)a$. More generally, $a$ due in $n$ years has present value (§560):

$$\text{PV} = \left(\frac{20}{21}\right)^n a$$

## Present value of an annuity

An annual rent $a$ lasting $n$ years (starting now) is worth the geometric sum (§562):

$$a + \left(\tfrac{20}{21}\right)a + \left(\tfrac{20}{21}\right)^2 a + \cdots + \left(\tfrac{20}{21}\right)^n a = 21a - 21\left(\tfrac{20}{21}\right)^{n+1} a$$

**Example** (§561): annual rent $100l.$ for 5 years at 5%:
$$95.239 + 90.704 + 86.385 + 82.272 + 78.355 = 432.955l.$$

## Related pages

- [[compound-interest]]
- [[geometrical-progressions]]
- [[ch1.3.11-geometrical-progressions]]
- [[logarithms]]
- [[geometrical-proportion]]
