# An Optimal Memory Lower Bound for Learning Parity with Noise

- Paper: [2612.49123](https://arxiv.org/abs/2612.49123v1)
- Authors: Alexander A. Sherstov, Andrey A. Storozhenko
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In the parity learning problem, an unknown vector $x\in\mathbb{F}_2^n$ is to be recovered from a stream of random linear equations in $x$. In a seminal paper, Raz (FOCS 2016) proved that every learner requires $Ω(n^2)$ bits of memory or $2^{Ω(n)}$ equations. Garg, Kothari, Liu, and Raz (RANDOM 2021) considered the fundamental problem of learning parity with noise, where each equation is correct with probability $(1+ε)/2$. They proved a lower bound of $Ω(n^2/ε)$ bits of memory or $2^{Ω(n)}$ equations, and they conjectured that the memory requirement is in fact $Ω(n^2/ε^2)$. We prove this conjecture. Specifically, we prove that for all $0<ε\le1$, every learner that recovers $x$ with probability at least $2^{-n/200}$ uses $Ω(n^2/ε^2)$ bits of memory or $2^{Ω(n)}$ equations. Our memory bound is tight up to a constant factor for all $ε\ge2^{-n/201}$. Our method applies more generally to an arbitrary concept class, given by a matrix with $\pm1$ entries whose columns are the concepts and whose rows are the questions that a sample can ask. Suppose that for every submatrix with at least a $2^{-k}$ fraction of the rows and at least a $2^{-d}$ fraction of the columns, the average of the entries has absolute value at most $2^{-r}$. We prove that learning a random concept from samples that are correct with probability $(1+ε)/2$ requires $Ω((k+r)(d+r)/ε^2)$ bits of memory or $2^{Ω(r)}$ samples, as compared with the previous best memory bound of $Ω(kd/ε)$, and we show that both bounds in our result are optimal for matrices in general. As an application, we obtain a memory lower bound for learning sparse parities with noise that is tight up to a logarithmic factor.

## Summary (pipeline, original wording)

_No summary generated._
