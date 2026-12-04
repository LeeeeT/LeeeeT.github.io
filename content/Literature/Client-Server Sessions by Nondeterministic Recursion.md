---
title: "Client-Server Sessions by Nondeterministic Recursion"
---

Tags: [[Literature]]

Michal Štrba, Ding Feng, Michael D. Adams, 2026. Preprint.

Wadler's process language CP gives session types a basis in classical linear logic and guarantees freedom from deadlock, but it is deterministic. So it cannot express servers that handle a changing pool of clients in the order they become ready, such as chat rooms. This paper adds fixed-point types to CP: client pools get least fixed-point types and servers get greatest fixed-point types. A new control structure, poll/submit, lets a server serve clients as they become ready. The authors encode coexponentials, request-response effects and mutexes, and prove that the system is type-safe and deadlock-free.

Topics: [[Concurrency]], [[Linear Logic]].
