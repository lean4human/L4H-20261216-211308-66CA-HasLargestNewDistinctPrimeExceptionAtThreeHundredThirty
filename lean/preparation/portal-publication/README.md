# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős and Selfridge’s conjecture that 330 is the largest single-new-prime exception

## Original statement

    Is $330$ the largest positive integer $n$ for which $v_1(n)=1$? This asserts both $v_1(330)=1$ and $n\le 330$ for every positive $n$ satisfying $v_1(n)=1$.

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, pp. 428–430. DOI 10.1215/ijm/1256054564. Printed p. 428, the sentence proposing 330 as the greatest starting integer with maximum count one.

## Definitions and assumptions

    Let $n$ be a positive integer and $k$ a nonnegative integer. Let $v(n,k)$ count the distinct prime divisors of $n+k$ that divide none of the $n+i$ with $0\le i<k$. Equivalently, they are the prime divisors $p$ of $n+k$ with $p>k$. Put $v_1(n)=\max_{k\ge 1}v(n,k)$.
