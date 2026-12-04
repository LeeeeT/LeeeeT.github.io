---
title: "Collapsing Towers of Interpreters"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/3158140)

Nada Amin, Tiark Rompf, 2018.

A tower of interpreters is a stack where each interpreter runs the next one, and every level adds overhead. Amin and Rompf show how to collapse such a tower into one compiler that removes all interpretive overhead. Their key tool is stage polymorphism in a multi-level lambda calculus: the same evaluator can either run code or generate code. They build Pink, a meta-circular Lisp-like evaluator that collapses any number of levels, and Purple, a reflective language. Examples include compiling regular expressions through an interpreter and building program transformers.

Topics: [[Language Implementation]].
