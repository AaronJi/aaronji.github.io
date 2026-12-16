---
layout: page
title: Foundation model training
description: How do training data and feedback shape a language model’s behavior?
importance: 4
category: Industry research
related_publications: true
---

As part of the original Qwen team at Alibaba, I was responsible for reinforcement learning from human feedback {% cite bai2023qwen %}. At Geely, I led work on pretraining, continued training for mathematics and adapting Llama 3 70B for Chinese. We studied how to choose the proportion of additional language data during post-training {% cite xi2025mixture %}.

We also investigated when a model forms an idea and when it turns that idea into words. MeTHanol explores decoding from intermediate layers {% cite xi2025methanol %}. Chain-of-Conceptual-Thought separates the formation of a high-level concept from the generation of a conversational reply {% cite gu2025conceptual %}.
