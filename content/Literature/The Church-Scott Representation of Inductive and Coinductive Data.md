---
title: "The Church-Scott Representation of Inductive and Coinductive Data"
---

Tags: [[Literature]]

[Homepage](https://www.cs.ru.nl/~herman/PUBS/ChurchScottDataTypes.pdf)

Herman Geuvers, 2015. Preprint.

Church encodings of data in the λ-calculus support iteration and type well in System F, but operations like predecessor are slow. Scott encodings give constant-time case analysis but no iteration and no System F typing. Geuvers combines them into the Church-Scott encoding, which has primitive recursion built in (for numbers these are the Parigot numerals). He types it in System F with recursive types, treats the dual case of coinductive data with primitive corecursion, and relates the iteration, case, and recursion schemes.

Topics: [[Lambda Calculus]], [[Functional Programming]].
