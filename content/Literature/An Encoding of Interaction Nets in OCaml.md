---
title: "An Encoding of Interaction Nets in OCaml"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.4204/EPTCS.417.1)

Nikolaus Huber, Wang Yi, 2025.

Interaction nets are a graph-rewriting model of computation with natural parallelism, but few implementations are still maintained. The authors show a short way to encode interaction nets inside OCaml. They focus on correctness, not speed: the encoding includes Lafont's original type system. Advanced OCaml type features make the host compiler enforce Lafont's typing rules statically, without run-time checks.

Topics: [[Interaction Nets]], [[Functional Programming]].
