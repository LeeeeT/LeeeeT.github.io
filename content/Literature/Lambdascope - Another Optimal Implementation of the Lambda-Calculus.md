---
title: "Lambdascope: Another Optimal Implementation of the Lambda-Calculus"
---

Tags: [[Literature]]

[Homepage](https://web.archive.org/web/20040720022254/http://www.phil.uu.nl/~oostrom/publication/pdf/lambdascope.pdf)

Vincent van Oostrom, Kees-Jan van de Looij, Marijn Zwitserlood, 2004.

Optimal reduction of the lambda calculus in interaction nets is known to work, but earlier systems are complex. Lambdascope is a simpler optimal implementation with only one kind of scope node, read-back done by reduction alone, and only three rule schemes. The paper translates terms to nets, reduces them, and unwinds the result back to a term. It proves correctness with a stack-based read-back and shows optimality by noting that it implements the same abstract algorithm as earlier optimal systems.

Topics: [[Optimal Reduction]], [[Interaction Nets]].
