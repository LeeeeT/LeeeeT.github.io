---
title: "Language Modeling Is Compression"
---

Tags: [[Literature]]

[arXiv](https://arxiv.org/abs/2309.10668)

Grégoire Delétang, Anian Ruoss, Paul-Ambroise Duquenne, Elliot Catt, Tim Genewein, Christopher Mattern, Jordi Grau-Moya, Li Kevin Wenliang, Matthew Aitchison, Laurent Orseau, Marcus Hutter, Joel Veness, 2024.

Any model that predicts the next symbol well can drive an arithmetic coder, so prediction and lossless compression are two views of one task. The authors use this link to measure large language models as general-purpose compressors. A model trained mostly on text compresses image patches and audio better than PNG and FLAC, but only if you ignore the size of the model itself. The compression view also explains scaling laws, tokenization and in-context learning, and it lets any compressor, such as gzip, act as a generative model.

Topics: [[Artificial Intelligence]].
