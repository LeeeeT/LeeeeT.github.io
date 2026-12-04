---
title: "HVM2: A Parallel Evaluator for Interaction Combinators"
---

Tags: [[Literature]]

[Homepage](https://github.com/HigherOrderCO/HVM/blob/main/paper/HVM2.pdf)

Victor Taelin, 2024. Preprint.

Lafont's interaction combinators are a simple, local and strongly confluent model of computation, which suggests that they suit massive parallelism. The paper presents HVM2, a runtime that evaluates extended interaction combinators in parallel on CPUs and GPUs. It describes the memory layout, the core interactions and the Rust reference implementation. Benchmarks show near-linear speedup, from about 400 million interactions per second on one CPU thread to about 74 billion on a consumer GPU. It is an early report, and it also lists current limits.

Topics: [[Interaction Nets]], [[Concurrency]], [[Language Implementation]].
