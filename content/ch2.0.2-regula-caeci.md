# Ch2.0.2 — Of the Rule called Regula Caeci: Two Equations with Three or more Unknown Quantities

**Summary**: Develops the *Regula Caeci* (Rule of False / Position) for systems of two equations in three or more unknowns, reducing them to a single indeterminate equation and determining all integer solutions.

**Sources**: chapter-2.0.2.pdf

**Last updated**: 2026-05-04

---

## The Setting

A single linear equation with two unknowns was treated in Chapter I. When we have two equations but three or more unknowns, the system is still indeterminate. Such problems appear in common arithmetic under the name **Regula Caeci** (*Rule of the Blind*), also called **Position** or **The Rule of False**. (source: chapter-2.0.2.pdf, §24)

## Standard Method: Eliminate One Variable

Given the canonical form

$$x + y + z = a \qquad fx + gy + hz = b$$

(with $f > g > h > 0$), eliminate $z$ by substituting $z = a - x - y$ into the second equation. This produces a single two-unknown equation that is solved by the method of Chapter I. (source: chapter-2.0.2.pdf, §25–26)

**Example** (§25): 30 persons (men, women, children) spend 50 crowns; man pays 3, woman 2, child 1 crown. Setting $p+q+r=30$ and $3p+2q+r=50$ gives $q = 20-2p$, so $p$ ranges over $1,\ldots,9$, yielding nine answers (eleven including $p=0,10$).

## Feasibility Condition

For the system $x+y+z=a$, $fx+gy+hz=b$ to have positive solutions, $b$ must satisfy

$$ha < b < fa$$

i.e., $b$ must lie **strictly between** $h \cdot a$ and $f \cdot a$. If $b \geq fa$ or $b \leq ha$ the system is impossible; if $b$ is too close to either limit only a handful of solutions may exist. (source: chapter-2.0.2.pdf, §27)

## Alloy / Mixture Problems

A standard application is alloy mixing: given metals of different purities $f > g > h$ (ounces per marc), blend them to produce a mixture of weight $a$ and purity $b/a$. The two equations (total weight and total fine silver) are set up and reduced as above. (source: chapter-2.0.2.pdf, §28)

**Example** (§28): Silver of purities 7, $5\tfrac{1}{2}$, $4\tfrac{1}{2}$ oz per marc; blend 30 marcs at 6 oz per marc. The reduction $5x + 2y = 90$ (with $x = 2u$) gives five solutions for $u = 5,6,7,8,9$.

## Four Unknown Quantities

The method extends directly to three equations in four unknowns (or two equations in four unknowns by iterating elimination). After eliminating two variables, one or two free parameters remain, each ranging over a finite set of integers. (source: chapter-2.0.2.pdf, §29)

**Example** (§29): Buy 100 head (oxen at £10, cows at £5, calves at £2, sheep at 10s) for £100. After two eliminations, 13 solutions emerge (10 in case $t=0$, three in case $t=1$), reduced to 10 if zero values are excluded.

## Generalised Coefficient Case

When the first equation has the form $\alpha x + \beta y + \gamma z = a$ (rather than $x+y+z=a$), the elimination proceeds identically after multiplying out; the feasibility bounds $ha < b < fa$ are replaced by the appropriate weighted limits. (source: chapter-2.0.2.pdf, §30)

**Example** (§30): $3x+5y+7z=560$ and $9x+25y+49z=2920$. Subtracting three times the first from the second gives $10y+28z=1240$, and the problem reduces to a two-variable case with exactly two solutions.

## Related pages

- [[indeterminate-analysis]]
- [[linear-diophantine-equations]]
- [[ch2.0.1-indeterminate-equations-first-degree]]
- [[ch2.0.3-compound-indeterminate-equations]]
- [[systems-of-linear-equations]]
