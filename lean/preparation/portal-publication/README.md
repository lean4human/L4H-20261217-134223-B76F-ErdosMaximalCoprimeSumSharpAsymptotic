# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Sharp almost-everywhere asymptotic for the maximal coprime sum (Erdős problem 878)

## Original statement

    For each positive integer $n$, let $\mathcal{A}_n$ be the collection of sets $S$ of pairwise coprime integers $a$ with $2\le a\le n$ such that every prime divisor of each $a$ divides $n$. The empty set is allowed. Define
    
    $$
    F(n)=\max_{S\in\mathcal{A}_n}\sum_{a\in S}a.
    $$
    
    A set $A$ of positive integers has natural density one if
    
    $$
    \lim_{X\to\infty}\frac{|A\cap\{1,\ldots,X\}|}{X}=1,
    $$
    
    where $X$ runs over the positive integers. Prove that there exists such a set $A$ with
    
    $$
    \lim_{\substack{n\to\infty\\n\in A}}\frac{F(n)}{n\log\log n}=\frac{1}{2}.
    $$
    
    Equivalently, for every real $\varepsilon>0$ there is an integer $N\ge 3$ such that for all $n\in A$ with $n\ge N$,
    
    $$
    \left|\frac{F(n)}{n\log\log n}-\frac{1}{2}\right|<\varepsilon.
    $$

## Source or original work

    Paul Erdős. On two unconventional number theoretic functions and on some related problems. Calcutta Mathematical Society, Diamond-cum-Platinum Jubilee Commemoration Volume, Part I (1984), pp. 113–121. Printed p. 116 (PDF p. 4), paragraph after the proof of Theorem 3 and before Theorem 4. The paragraph proposes the coefficient one half for almost all inputs. It omits the division by the input integer on the left. See Theorem 3 on p. 115 and equation (2) on p. 113 for the normalization. The author archive dates the paper to 1984. The printed heading gives 1983. The additional text of Erdős Problems 878 displays the restored formula with the input integer multiplying the iterated logarithm.

## Definitions and assumptions

    An empty sum is zero, so $F(1)=0$. The symbol $\log$ denotes the natural logarithm. The quotient is taken in $\mathbb{R}$ and has a positive denominator for $n\ge 3$.
