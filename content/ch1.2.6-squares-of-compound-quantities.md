# Chapter 1.2.6 – Of the Squares of Compound Quantities

**Summary**: Euler derives the binomial square identity and extends it to trinomials and expressions with negative terms, with numerical applications.

**Sources**: chapter-1.2.6.pdf

**Last updated**: 2026-04-28

---

## The Binomial Square

Squaring $a + b$ by direct multiplication gives (source: chapter-1.2.6.pdf)

$$
(a + b)^2 = a^2 + 2ab + b^2.
$$

The result contains the square of each term plus **twice the product** of the two terms.

Euler illustrates with numbers: $(10 + 3)^2 = 100 + 60 + 9 = 169$, and $(50 + 7)^2 = 2500 + 700 + 49 = 3249$ (§308). (source: chapter-1.2.6.pdf)

## Successive Squares

From the binomial identity it follows immediately that

$$
(a + 1)^2 = a^2 + 2a + 1.
$$

So the square of $a+1$ is obtained by adding $2a+1$ — the sum of the two consecutive integers $a$ and $a+1$ — to $a^2$ (§309). This provides a fast way to step from one perfect square to the next: (source: chapter-1.2.6.pdf)

$$
58^2 = 57^2 + 115 = 3249 + 115 = 3364.
$$

More instances of the pattern (§310): (source: chapter-1.2.6.pdf)

$$
(a+2)^2 = a^2 + 4a + 4,\quad (a+3)^2 = a^2 + 6a + 9,\quad (a+4)^2 = a^2 + 8a + 16.
$$

## Square of a Difference

When the root is $a - b$ the middle term becomes negative (§311): (source: chapter-1.2.6.pdf)

$$
(a - b)^2 = a^2 - 2ab + b^2.
$$

Equivalently, $(a-1)^2 = a^2 - (2a - 1)$: subtract the sum of the two consecutive integers $a$ and $a-1$ from $a^2$ (§312). (source: chapter-1.2.6.pdf)

## Trinomial Square

For a root with three terms (§314): (source: chapter-1.2.6.pdf)

$$
(a + b + c)^2 = a^2 + b^2 + c^2 + 2ab + 2ac + 2bc.
$$

The square contains the square of **every term** and **twice the product of every pair** of terms.

Euler verifies with $256 = 200 + 50 + 6$: the partial squares $40000 + 2500 + 36$ and the cross-products $20000 + 2400 + 600$ total $65536 = 256^2$ (§315). (source: chapter-1.2.6.pdf)

## Negative Terms

When some terms are negative, the cross-products involving an odd number of negative factors become negative (§316): (source: chapter-1.2.6.pdf)

$$
(a - b - c)^2 = a^2 + b^2 + c^2 - 2ab - 2ac - 2bc.
$$

Verified with $256 = 300 - 40 - 4$: positive parts $90000 + 1600 + 320 + 16 = 91936$; negative parts $24000 + 2400 = 26400$; result $91936 - 26400 = 65536$. (source: chapter-1.2.6.pdf)

## Related pages

- [[ch1.2.3-multiplication-compound-quantities]]
- [[ch1.2.7-extraction-of-roots-compound]]
- [[algebraic-identities]]
- [[compound-quantities]]
- [[square-roots-and-irrational-numbers]]
