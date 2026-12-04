---
title: "Elaborating Dependent (Co)pattern Matching"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/3236770)

Jesper Cockx, Andreas Abel, 2018.

Dependently typed languages translate user definitions by pattern matching into a small core language, and users must trust that this translation keeps the meaning of their clauses. The paper gives an algorithm that elaborates definitions by dependent copattern matching, which mixes induction and coinduction, into well-typed case trees in a core language. It proves that the elaboration preserves the first-match semantics of the clauses. The algorithm became the new implementation of left-hand-side checking in Agda, which is simpler, more general and fixes old bugs.

Topics: [[Type Theory]], [[Language Implementation]].
