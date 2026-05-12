# Additions Chapter VIII — Critique of the Wallis–Brouncker Method for Pell

**Summary**: Lagrange surveys the historical method (Fermat → Brouncker → Wallis → Euler) for $p^2 = Aq^2 + 1$, points out gaps in earlier "demonstrations," and gives a counterexample showing that taking continued-fraction limits "in plus" rather than "in minus" can prevent the method from ever terminating.

**Sources**: additions-8.pdf (Articles 85–87).

**Last updated**: 2026-05-10.

---

## Historical attribution (Art. 85)

The method of [[ch2.0.7-pell-equation-method]] in Euler's main treatise — solving $p^2 = Aq^2 + 1$ in integers by iterative descent — is **not** Euler's invention. Lagrange traces it as follows:

- The *problem* is due to **Fermat**, who proposed it as a challenge to English mathematicians (Wallis, *Commercium Epistolicum*).
- The *method* was found by **Lord Brouncker** in response.
- **Wallis** published it in his *Algebra* (Chapter 98), and **Ozanam** later attributed it to Fermat.
- **Euler alone** noticed that $p^2 = Aq^2 + 1$ is the key to solving the more general $x^2 = Ay^2 + B$ (the subject of [[add7-integer-quadratic-method]]).

Lagrange's own contribution is the *first rigid demonstration* that $p^2 = Aq^2 + 1$ is always solvable for $A > 0$ non-square, published in the *Mélanges de Turin* vol. IV — with a shorter, more conceptual proof reproduced in Article 37 of the Additions. He says of Wallis's claimed proof: "his demonstration, if I may presume to say so, is a mere *petitio principii*" (Wallis Chapter 99).

Lagrange also points out (Art. 85) that the standard recipe — find one solution of $x^2 = Ay^2 + B$ and propagate via $p^2 = Aq^2 + 1$ — fails when $B$ is composite: there can be solutions of the former that are *not* contained in Euler's general expressions.

## Convergent characterisation (Art. 86)

From Chapter II of the Additions, every integer solution $(p,q)$ of $p^2 - Aq^2 = 1$ must arise from a *principal* convergent of the continued-fraction expansion
$$\sqrt A = \mu + \cfrac{1}{\mu' + \cfrac{1}{\mu'' + \cfrac{1}{\mu''' + \cdots}}}$$
**with all $\mu', \mu'', \ldots$ positive** (i.e. all approximations taken less than the real values). This positivity restriction is essential to the validity of the method of Problem I (Art. 23).

## The substitution chain (Art. 87)

Working with the continued-fraction expansion of $p/q$, write
$$p = \mu q + r,\quad q = \mu' r + s,\quad r = \mu'' s + t,\ldots$$
where the last remainder is $0$ and the second-to-last is $1$. Substituting iteratively into $p^2 - Aq^2 = 0$ (or $= 1$, neglecting the constant) gives a chain of transformed forms
$$P s^2 + Q st + R t^2,\quad P' \cdots,\ldots$$
The procedure terminates when the leading coefficient hits unity; setting the second indeterminate to $0$ and the first to $1$, and unwinding the substitutions, recovers $(p,q)$.

This is *the same* method as Euler's Chapter VII, recast.

## When the method fails (Art. 87, continued)

Wallis (Ch. 98) and Euler (Art. 102 of the parent Chapter VII) both claim that one may freely choose limits "in *plus*" or "in *minus*" — i.e. take the floor or the ceiling of $p/q$, $q/r$, etc. — and that this freedom is sometimes useful for shortening the calculation. **Lagrange shows this is wrong.**

**Counterexample: $p^2 - 6q^2 = 1$.** First step: $p/q = \sqrt 6 \in (2,3)$. Take $\mu = 2$ in *minus* and substitute $p = 2q + r$:
$$-2q^2 + 4qr + r^2 = 1,\quad q = \frac{2r + r\sqrt 6}{2},\quad q/r = (2+\sqrt 6)/2 \in (2,3).$$

**Branch A — continue in minus.** Setting $q = 2r + s$ gives $r^2 - 4rs - 2s^2 = 1$, immediately solved by $s = 0, r = 1$, hence $q = 2, p = 5$. ✓

**Branch B — switch to plus.** Setting $q = 3r - s$ gives $-5r^2 + 8rs - 2s^2 = 1$, then $r = (4s + s\sqrt 6)/5$, then $r/s = (4+\sqrt 6)/5 \in (1,2)$. Continuing in plus: $r = 2s - t$ → $-6s^2 + 12st - 5t^2 = 1$, then $s/t = 1 + \sqrt 6/6 \in (1,2)$. Each step keeps producing forms with non-unit leading coefficient ($-6, -5, -2, \ldots$ in cycle); **the algorithm never reaches a leading $1$, so never produces a solution.**

The same failure occurs whenever the *first* limit is taken "in minus" and *all subsequent* in "plus." Lagrange remarks that the *a priori* reason can be deduced from the principles of his theory but does not pursue it; the example suffices to show the necessity of "investigating these problems more fully and more rigorously than has hitherto been done."

## Significance

This is one of the earliest documented critiques of an algorithmic method's *completeness* in number theory, distinct from criticism of its *correctness*. The method's individual steps are valid; what fails is the claim that any choice of approximation direction works. It motivates the careful sign-conventions of [[continued-fractions]] and the specific positivity required by the standard convergent expansion.

## Related pages

- [[pell-equation]]
- [[ch2.0.7-pell-equation-method]]
- [[wallis-brouncker-method]]
- [[continued-fractions]]
- [[convergents]]
- [[square-root-continued-fractions]]
- [[add2-arithmetic-problems]]
- [[add7-integer-quadratic-method]]
