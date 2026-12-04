---
title: "Stream Fusion: From Lists to Streams to Nothing at All"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1145/1291151.1291199)

Duncan Coutts, Roman Leshchinskiy, Don Stewart, 2007.

Short-cut fusion removes intermediate lists in Haskell, but it cannot fuse zips, left folds, or nested lists. Stream fusion rewrites list functions into functions over non-recursive stream producers, so ordinary compiler optimisations remove the intermediate values. The authors reimplement the Haskell list library this way and show that GHC fuses many more programs, often into tight loops on unboxed values. Benchmarks show gains in time and space.

Topics: [[Functional Programming]], [[Language Implementation]].
