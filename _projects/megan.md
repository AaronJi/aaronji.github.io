---
layout: page
title: MeGan
description: How can a language model adapt to a new task from a written instruction?
importance: 2
category: Current research
related_publications: true
---

A request to explain a result to a specialist calls for a different response than a request to explain it to a beginner. In our ICML 2026 paper, we studied how a language model can use descriptions of a task, domain, persona or style to adjust its internal computations {% cite ji2026megan %}.

Our method uses a hypernetwork to read the instruction and set a parameter that controls the shape of the activation function in the model’s feed-forward layers. This lets the same model respond to different conditions without a separate round of fine-tuning for each one.

We compared MeGan with fine-tuning and meta-learning methods and tested whether it could handle tasks, types of conditions and instructions that it had not seen during training.

[Read the paper](https://proceedings.mlr.press/v306/ji26i.html) · [Explore the code](https://github.com/AaronJi/MeGan)
