---
title: "DeepLoop: Depth Scaling for Looped Transformers"
---

Tags: [[Literature]]

[arXiv](https://arxiv.org/abs/2607.13491)

Shuzhen Li, Yifan Zhang, Jiacheng Guo, Quanquan Gu, Mengdi Wang, 2026. Preprint.

Looped transformers reuse a small stack of blocks many times, so they get more depth without more parameters. Reuse changes how residual branches must be scaled, because one shared weight update is read back by every visit. The authors bound this effect with a visit-alignment coefficient and derive DeepLoop, a residual scaling rule that extends DeepNorm and depends on the total unrolled depth. On GPT-2 small and medium sized looped language models, DeepLoop improves validation loss and mostly improves downstream accuracy. The point is that stable recurrent depth needs scaling rules that count parameter visits.

Topics: [[Artificial Intelligence]].
