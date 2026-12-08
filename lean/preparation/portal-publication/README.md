# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bala’s totient-square period conjecture for OEIS A281180

## Original statement

    Peter Bala conjectured in his February 18, 2026 OEIS comment that for every positive integer modulus $k$, the sequence A281180 reduced modulo $k$ is eventually periodic with a positive period dividing $\varphi(k)^2$, where $\varphi$ is Euler's totient function. Equivalently, for every $k\ge 1$ there is an integer $N\ge 1$ such that
    $$a(n+\varphi(k)^2)\equiv a(n)\pmod{k}\qquad(n\ge N).$$
    
    Lien-Hung Su gives a written solution in Corollary 3.3 of the manuscript dated October 31, 2026. Its identification $a(n)=b_{2,4}(n-1)$ transfers Theorem 3.2 to A281180. The result also gives a period dividing $\varphi(k)^2/2$ for $k\ge 3$ and period one for $k=1,2$.

## Source or original work

    OEIS A281180 internal format, %C comment by Peter Bala dated February 18, 2026. The %N definition, first two %F formulas and %O offset specify the sequence. The subsequent written solution is Lien-Hung Su’s Corollary 3.3 (October 31, 2026).

## Definitions and assumptions

    Let $S\in\mathbb Q[[x]]$ be the formal series with $S(0)=0$ and $S'(x)=(1+S(x)^2)^2$. Equivalently, $S$ is the compositional inverse of the formal antiderivative of $(1+x^2)^{-2}$ with zero constant term. For $n\ge 1$, define
    $$a(n)=(2n-1)!\,[x^{2n-1}]S(x),$$
    where $[x^j]$ is ordinary coefficient extraction. Thus $a(n)$ is an exponential generating function coefficient and an integer. In fact it is the constant coefficient of $D^{2n-1}x$, with $D=(1+x^2)^2\,d/dx$ acting on $\mathbb Z[x]$.
