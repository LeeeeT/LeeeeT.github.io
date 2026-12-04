---
title: "Is the Optimal Implementation Inefficient? Elementarily Not"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.4230/LIPIcs.FSCD.2017.17)

Stefano Guerrini, Marco Solieri, 2017.

Sharing graphs implement optimal reduction of the lambda calculus and look very efficient in benchmarks, but their bookkeeping could in theory cost too much. This paper studies the worst-case overhead for terms typable in elementary and light linear logic, where the bookkeeping is not needed and the simpler abstract algorithm suffices. It proves that shared reduction costs at most quadratically more than plain proof-net reduction. So in these systems the price of sharing is small compared with the work it saves.

Topics: [[Optimal Reduction]], [[Complexity Theory]], [[Linear Logic]].
