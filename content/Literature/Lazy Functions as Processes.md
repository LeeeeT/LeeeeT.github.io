---
title: "Lazy Functions as Processes"
---

Tags: [[Literature]]

[Homepage](https://www.cs.uoregon.edu/Reports/DRP-201403-Maurer.pdf)

Luke Maurer, 2014. Thesis.

Encodings of the λ-calculus into the π-calculus can be read as a CPS transform followed by a naming step that shares values. Known analyses cover call-by-value and call-by-name; this report extends the analysis to call-by-need. The new CPS transform needs an extra effect in the target calculus, which the author calls constructive update. The report proves the transform correct, which also gives a new correctness proof for the call-by-need π-calculus encoding, and it derives abstract machines from the transforms.

Topics: [[Evaluation Strategies]], [[Concurrency]].
