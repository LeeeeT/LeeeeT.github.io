---
title: "Bottom-up β-Reduction: Uplinks and λ-DAGs"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1007/978-3-540-31987-0_16)

Olin Shivers, Mitchell Wand, 2005.

If lambda terms are stored as trees, beta reduction can blow up both in space and in the time needed to search the term. Shivers and Wand store terms as directed acyclic graphs that share subterms, and they add uplinks from each child to its parents. With these uplinks, beta reduction works bottom-up and only copies what it must. The algorithm is simple (180 lines of SML), fast, and keeps terms readable between steps, which helps compilers and theorem provers. The paper also compares the method with Lamping graphs, explicit substitutions and director strings.

Topics: [[Lambda Calculus]], [[Language Implementation]], [[Algorithms]].
