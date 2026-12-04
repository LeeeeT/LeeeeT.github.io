---
title: "Generalized Compare and Swap"
---

Tags: [[Literature]]

[arXiv](https://arxiv.org/abs/2410.19102)

Vassos Hadzilacos, Myles Thiessen, Sam Toueg, 2024. Preprint.

Compare-and-swap (CAS) replaces a value only if it equals an expected one. This short paper proposes generalized compare-and-swap (GCAS), which replaces the equality test with any comparator, for example less-than. It then gives a simple wait-free universal construction from GCAS objects and proves it correct. Comparisons such as less-than may be as cheap as equality in hardware, so the paper argues that GCAS is a realistic and useful primitive.

Topics: [[Concurrency]], [[Algorithms]].
