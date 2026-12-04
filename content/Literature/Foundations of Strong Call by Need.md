---
title: "Foundations of Strong Call by Need"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/3110264)

Thibaut Balabonski, Pablo Barenbaum, Eduardo Bonelli, Delia Kesner, 2017.

Call by need evaluates each argument at most once, but the standard form only computes weak results and stops at lambda abstractions. This paper defines a call-by-need strategy that computes full strong normal forms of open terms. It proves the strategy complete for beta-reduction to normal form, using a strong call-by-need calculus and non-idempotent intersection types. It also shows that the strategy is conservative over ordinary weak call by need, which gives a basis for lazy evaluation inside proof assistants and partial evaluators.

Topics: [[Evaluation Strategies]], [[Lambda Calculus]].
