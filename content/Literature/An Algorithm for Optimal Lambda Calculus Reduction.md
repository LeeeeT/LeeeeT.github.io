---
title: "An Algorithm for Optimal Lambda Calculus Reduction"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/96709.96711)

John Lamping, 1990.

When a lambda term is copied before its inner redexes are reduced, the same work is done many times. Lamping gives the first algorithm that reduces lambda terms without such duplicated work, so it is optimal in Lévy's sense. The algorithm represents terms as graphs with special sharing nodes (fans) and brackets that track which copies belong together. All steps are local graph rewrites, so the method also suits parallel implementation. This paper started the whole line of work on optimal reduction and sharing graphs.

Topics: [[Optimal Reduction]], [[Lambda Calculus]], [[Graphs]].
