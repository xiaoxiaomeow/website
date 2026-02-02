---
title: "Randomness of Index Sets"
date: 2024-07-17
math: true

tags:
  - randomness

---

Let $U$ be a universal prefix-free Turing machine. 

Given $X\subset\omega$, let $\Omega\[X\]=\sum_{U(\sigma)\downarrow\in X}2^{-|\sigma|}$. 

The following are straight forward observations: 

- $\\\{\Omega\[X\]:X\subset\omega\\\}=[0,\Omega]$.
- For each $n$ there is a $\Delta^0_{n+1}$ set $X$ such that $A\[X\]$ is $n$-random.
- For each $n$ there is a $\Sigma^0_n$-hard and $\Delta^0_{n+1}$ set such that $A\[X\]$ is rational.

One can show the following: 

- If $n\geq 2$ and $X$ is $\Sigma^0_n$ then $\Omega\[X\]$ is not $n$-random. [[Reference]](https://www.jstor.org/stable/27588521)
- If $X$ is $\Sigma^0_n$-complete then $\Omega\[X\]$ is random. [[Reference]](https://www.jstor.org/stable/27588521)

**Question.** If $X$ is $\Sigma^0_3$-complete, can $A\[X\]$ be $2$-random? Can $A\[X\]$ be not $2$-random?