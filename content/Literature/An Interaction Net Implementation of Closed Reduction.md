---
title: "An Interaction Net Implementation of Closed Reduction"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1007/978-3-642-24452-0_3)

Ian Mackie, 2011.

Functional languages usually stop evaluation at weak head normal form, which loses sharing under lambdas. Mackie presents closed reduction, a strategy that allows some reduction under abstractions when the terms involved are closed, described with a simple form of explicit substitutions. He then implements the strategy as a system of interaction nets, where the side conditions cost nothing extra. The result was one of the most efficient interaction-net evaluators of the lambda calculus at the time.

Topics: [[Interaction Nets]], [[Lambda Calculus]], [[Evaluation Strategies]], [[Explicit Substitutions]].
