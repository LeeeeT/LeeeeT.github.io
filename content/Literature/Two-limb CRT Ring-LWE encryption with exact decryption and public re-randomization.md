---
title: "Two-limb CRT Ring-LWE encryption with exact decryption and public re-randomization"
---

Tags: [[Literature]]

[DOI](https://doi.org/10.1007/s13389-026-00401-2)

Damir Vodenicarevic, Andrei Fleiser, Pierre Seznec, Karen Mayen Naranjo, Lucas Foucher, Léo Besançon, Thybault Alabarbe, Jean-François Morcillo, Benjamin Reynes, Lilian Urvoy, 2026.

Mix networks and other anonymity systems need public re-randomization: anyone can turn a ciphertext into a fresh-looking encryption of the same message. ElGamal-based schemes do this but fall to quantum attacks, and lattice alternatives are large or poorly analysed. The authors build a practical Ring-LWE encryption scheme with a two-limb CRT modulus that supports public re-randomization without ciphertext growth. Decryption is exact, and they analyse noise growth to bound how many re-randomizations are safe.

Topics: [[Cryptography]].
