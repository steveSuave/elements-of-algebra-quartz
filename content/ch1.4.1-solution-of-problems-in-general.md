# Ch 1.4.1 — Of the Solution of Problems in General

**Summary**: Euler defines algebra as the science of finding unknown quantities from known ones, introduces the notion of an equation, states the principles governing valid equation transformations, and classifies equations by the highest power of the unknown.

**Sources**: raw/chapter-1.4.1.pdf

**Last updated**: 2026-05-03

---

## Algebra defined (§563–565)

Euler opens Section IV by restatting the central goal of algebra:

> *The science which teaches how to determine unknown quantities by means of those that are known.* (§563)

Every earlier chapter illustrates this: addition finds the sum of given numbers; subtraction finds the difference; the work on roots, powers, and proportions all reduce to uncovering something unknown from something known.

## Setting up an equation (§566–568)

When a problem is posed, the standard strategy is:

1. Assign a letter (usually from the end of the alphabet, such as $x$) to the unknown.
2. Express all quantities in the problem in terms of that letter and the given data.
3. Identify a condition the problem imposes — an equality — between two such expressions.
4. Write down the resulting **equation** and solve it.

**Worked example** (§567): Twenty people, men and women, dine together. Each man pays 8 shillings, each woman 7 shillings, the total bill is 145 shillings. Let the number of men be $x$; then the number of women is $20 - x$. The total cost is

$$8x + 7(20 - x) = 140 + x.$$

Setting this equal to 145 gives $x = 5$, so there are 5 men and 15 women.

A second example (§568) produces a fractional equation $\frac{24}{x} - 1 = \frac{24}{20-x}$, anticipating the more complex techniques of the next chapter.

## Number of equations required (§570)

When several unknown quantities appear, the problem is determinate only if it supplies **as many independent equations as there are unknowns**. Fewer equations leave the problem indeterminate; redundant equations must be consistent.

## Valid transformations of equations (§571)

Two sides of an equation remain equal under any of the following operations applied to **both sides simultaneously**:

- Adding or subtracting the same quantity
- Multiplying or dividing by the same non-zero number
- Raising both sides to the same power
- Extracting roots of the same degree
- Taking logarithms

These are the only tools Euler uses throughout Section IV.

## Classification of equations by degree (§572)

| Class | Condition | Example |
|---|---|---|
| Simple (first degree) | $x$ appears only to the first power | $3x + 2 = 11$ |
| Second degree | $x^2$ appears after reduction | $x^2 - 5x + 6 = 0$ |
| Third degree | $x^3$ appears after reduction | $x^3 = 8$ |

The present section treats all three in order, starting with simple equations in [[ch1.4.2-resolution-simple-equations]].

## Related pages

- [[ch1.4.2-resolution-simple-equations]]
- [[ch1.4.3-solution-of-questions]]
- [[ch1.4.4-resolution-two-or-more-equations]]
- [[equations]]
- [[ch1.3.8-geometrical-proportions]]
