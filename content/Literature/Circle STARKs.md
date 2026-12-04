---
title: "Circle STARKs"
---

Tags: [[Literature]]

[Homepage](https://eprint.iacr.org/2024/278)

Ulrich Haböck, David Levit, Shahar Papini, 2024. Preprint.

Standard STARK proof systems need a field with a large cyclic subgroup of smooth order, so that they can use the FFT. This rules out some very fast fields, such as the Mersenne prime 2^31 - 1. The authors build STARKs over the circle curve x^2 + y^2 = 1, a simpler version of the elliptic-curve FFT (ECFFT) idea. When p + 1 has a large power of two as a factor, the circle FFT and the resulting STARK are as efficient as the standard ones. First benchmarks over the Mersenne prime show about 1.4 times speed-up compared with the BabyBear field.

Topics: [[Cryptography]].
