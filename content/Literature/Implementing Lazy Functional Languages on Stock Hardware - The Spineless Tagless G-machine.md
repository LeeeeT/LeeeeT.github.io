---
title: "Implementing Lazy Functional Languages on Stock Hardware: The Spineless Tagless G-machine"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1017/S0956796800000319)

Simon L. Peyton Jones, 1992.

Lazy functional languages need an efficient way to run on ordinary machines. This paper presents the Spineless Tagless G-machine (STG), the abstract machine behind the Glasgow Haskell Compiler. It discusses the main design choices for non-strict languages, defines the small STG language with both denotational and operational semantics, and then explains in detail how STG maps to C as a portable assembler. The design shaped how Haskell is compiled for decades.

Topics: [[Language Implementation]], [[Functional Programming]].
