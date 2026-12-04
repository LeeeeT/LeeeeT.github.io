---
title: "Implementing Term Rewriting by Jungle Evaluation"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1051/ita/1991250504451)

Berthold Hoffmann, Detlef Plump, 1991.

Term rewriting copies subterms, which wastes time and space. This paper represents terms as jungles, acyclic hypergraphs in which equal subterms are shared, and translates rewrite rules into jungle evaluation rules that rewrite in parallel. Extra folding rules merge equal subterms, so even non-left-linear systems work and evaluation can become much faster. The paper proves that termination and confluence carry over from the term rewriting system to the jungle system, which gives a sound basis for graph-based implementations.

Topics: [[Graphs]], [[Language Implementation]].
