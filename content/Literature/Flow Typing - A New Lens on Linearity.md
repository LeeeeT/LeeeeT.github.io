---
title: "Flow Typing: A New Lens on Linearity"
---

Tags: [[Literature]]

[Homepage](https://people.cs.nott.ac.uk/pszgmh/flow-typing.pdf)

Sky Wilshaw, Graham Hutton, 2027.

Linear types make resource use safe, but every value that is used more than once must be threaded through each use by hand. Earlier fixes add new features to the core language and so make its semantics more complex. This paper introduces flow typing, where lens terms change parts of a stateful typing context in a controlled way. Because lenses are purely functional, flow typing runs in a standard linear lambda calculus and keeps a simple, direct semantics.

Topics: [[Type Theory]], [[Optics]].
