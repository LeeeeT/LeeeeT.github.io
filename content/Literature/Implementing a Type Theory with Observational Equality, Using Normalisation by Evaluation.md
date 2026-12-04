---
title: "Implementing a Type Theory with Observational Equality, Using Normalisation by Evaluation"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.4230/LIPIcs.TYPES.2024.5)

Matthew Sirman, Meven Lennon-Bertrand, Neel Krishnaswami, 2025.

Observational type theory promises a better equality for proof assistants, with function extensionality and quotients, but few implementations exist. This paper reports on an experimental Haskell implementation based on Pujet and others' CCobs. It uses normalisation by evaluation for fast normalisation and a bidirectional type checker, and it adds quotient types, inductive types and a simple hole system like Agda's. The authors describe what worked and what did not, to guide larger implementations of observational equality.

Topics: [[Observational Type Theory]], [[Language Implementation]].
