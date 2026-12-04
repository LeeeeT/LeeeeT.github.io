---
title: "Submodules in Racket: You Want It When, Again?"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/2517208.2517211)

Matthew Flatt, 2013.

In a language with macros, code runs at different times, for example at compile time and at run time. Racket's module system keeps these phases apart so programmers can reason about them. Submodules let programmers nest modules and so define new phases, such as test time or documentation time, with the same separation. The paper presents the design and shows how it supports tests, documentation, and main entry points.

Topics: [[Language Implementation]].
