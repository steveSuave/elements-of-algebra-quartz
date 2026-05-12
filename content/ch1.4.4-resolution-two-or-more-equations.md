# Ch 1.4.4 — Of the Resolution of Two or More Equations of the First Degree

**Summary**: Euler develops systematic methods for solving simultaneous linear equations in two or more unknowns: the substitution method, explicit general formulas for two-variable systems, recursive elimination for three or more variables, and an auxiliary-variable trick (introducing the sum $s = x+y+z$) that greatly simplifies certain problems.

**Sources**: raw/chapter-1.4.4.pdf

**Last updated**: 2026-05-03

---

## Setup (§605–606)

When a problem introduces $n$ unknowns, we need exactly $n$ independent equations. All linear equations (no powers above 1, no products of unknowns) have the standard form

$$az + by + cx = d.$$

The chapter begins with two unknowns and then extends to three and beyond.

## Substitution method for two unknowns (§607–608)

Given

$$ax + by = c \quad \text{and} \quad fx + gy = h,$$

express $x$ from each equation and equate:

$$\frac{c - by}{a} = \frac{h - gy}{f}.$$

Cross-multiplying and collecting gives the **general solution**:

$$y = \frac{ah - fc}{ag - bf}, \qquad x = \frac{cg - bh}{ag - bf}.$$

These formulas are the 2×2 case of what is now called Cramer's rule, derived here purely by algebraic manipulation without any matrix language. (source: chapter-1.4.4.pdf, §608)

**Q1** (§609): Sum of two numbers = 15, difference = 7. $x + y = 15$, $x - y = 7$. From the first, $x = 15 - y$; from the second, $x = 7 + y$. Equating: $y = 4$, $x = 11$.

**Q2** (§610–611): The general version yields the theorem:

$$x = \frac{a+b}{2}, \quad y = \frac{a-b}{2},$$

i.e., the greater is half the sum plus half the difference, the lesser is half the sum minus half the difference. Alternatively (§611), **add** the two equations to get $2x = a+b$, **subtract** to get $2y = a-b$ — the elimination method.

## Three unknowns (§613–614)

Express $x$ from all three equations, equate pairs to obtain two equations in $y$ and $z$, then apply the two-unknown method.

**Example** (§613):

$$x + y - z = 8, \quad x + z - y = 9, \quad y + z - x = 10.$$

Expressing $x$ from each and equating: $2z - 2y = 1$ and $2y = 18 \Rightarrow y = 9$. Then $z = 9\frac{1}{2}$ and $x = 8\frac{1}{2}$.

**Example** (§614): More general 3×3 system:

$$3x + 5y - 4z = 25, \quad 5x - 2y + 3z = 46, \quad -x + 3y + 5z = 62.$$

Two rounds of elimination reduce to $249z = 2241 \Rightarrow z = 9$, then $y = 8$, $x = 7$.

## Four unknowns — substitution chain (§621)

For cyclic systems of the form $u + x/a = n$, $x + y/b = n$, etc., express each subsequent variable in terms of the first unknown $u$, propagate through all equations, and use the final equation to solve for $u$ alone. The general solution (§621) is:

$$u = \frac{n(abcd - bcd + cd - d)}{abcd - 1},$$

with symmetric patterns for $x$, $y$, $z$.

## The auxiliary-variable trick (§615–616)

For problems where the **sum** of the unknowns appears naturally, introduce $s = x + y + z$ as an additional variable. This converts three coupled equations into three decoupled equations each giving one variable in terms of $s$; adding them recovers $s$ itself.

**Q4 — Three players** (§616): After three rounds of doubling-and-transfer, each player ends with 24 guineas. Setting $s = x + y + z$ and tracing each game:

$$A: 8x - 4s = 24, \quad B: 8y - 2s = 24, \quad C: 8z - s = 24.$$

Solving each for $x$, $y$, $z$ in terms of $s$, then summing and using $x+y+z = s$ gives $s = 72$. Hence A started with 39 guineas, B with 21, C with 12.

**Inverse solution** (§617): The same problem can be solved backwards (without algebra) by reversing each game's doubling step, illustrating that forward algebra and inverse reasoning give identical answers.

## Military companies with sum variable (§622)

**Q7** (§622): Captain with Swiss ($x$), Swabian ($y$), Saxon ($z$) companies; total reward 901 crowns. Each assault scenario gives one equation in one unknown and $s$:

$$x = 1802 - s, \quad 2y = 2703 - s, \quad 3z = 3604 - s.$$

Multiplying to common coefficient (6) and adding gives $6s = 26129 - 11s$, so $s = 1537$. The company sizes are 265, 583, and 689.

## Debt problem (§618–619)

**Q5**: Two debtors owing 29 pistoles jointly: $x + \frac{2}{3}y = 29$ and $y + \frac{3}{4}x = 29$. Standard substitution gives $y = 14\frac{1}{2}$, $x = 19\frac{1}{3}$.

**Q6**: Three brothers buying a vineyard for 100 guineas, each needing a fraction of another's money to complete the purchase — a cyclic 3×3 system solved either by the standard chain or by substituting variables sequentially (§620).

## Summary of methods

| Situation | Technique |
|---|---|
| 2 unknowns | Isolate one variable from each equation, equate |
| 2 unknowns, symmetric | Add / subtract the equations directly |
| 3+ unknowns | Eliminate one variable per round until 1 remains |
| Many unknowns, sum appears | Introduce $s = \sum x_i$ as auxiliary unknown |

## Related pages

- [[ch1.4.1-solution-of-problems-in-general]]
- [[ch1.4.2-resolution-simple-equations]]
- [[ch1.4.3-solution-of-questions]]
- [[systems-of-linear-equations]]
- [[equations]]
- [[arithmetical-progressions]]
- [[geometrical-proportion]]
