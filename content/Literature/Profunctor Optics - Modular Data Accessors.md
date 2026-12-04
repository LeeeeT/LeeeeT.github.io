---
title: "Profunctor Optics: Modular Data Accessors"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.22152/programming-journal.org/2017/1/7)

Matthew Pickering, Jeremy Gibbons, Nicolas Wu, 2017.

Data accessors such as getters and setters are easy to write for simple data, but hard to compose for nested structures. This paper builds a framework in which lenses, prisms, traversals and other optics are first-class values that compose with ordinary function composition. The framework rests on profunctors, a generalisation of functions, and is written as a literate Haskell program. The authors prove that the profunctor forms are equivalent to the familiar concrete forms of each optic.

Topics: [[Optics]], [[Category Theory]], [[Functional Programming]].
