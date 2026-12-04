---
title: "Efficient Multi-word Compare and Swap"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.4230/LIPIcs.DISC.2020.4)

Rachid Guerraoui, Alex Kogan, Virendra J. Marathe, Igor Zablotchi, 2020.

Lock-free multi-word compare-and-swap (MCAS) makes concurrent algorithms much easier to write, but known implementations need at least 2k+1 single-word CAS operations for a k-word CAS. The paper proves that k CAS locations are a lower bound, so the information cannot be packed into fewer. It then gives the first algorithm that needs only k+1 CAS operations in the common uncontended case, and shows that it beats a state-of-the-art baseline in most benchmarks. It also gives a version for persistent memory that needs only two persistence fences per operation.

Topics: [[Concurrency]], [[Algorithms]].
