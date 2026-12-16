---
layout: page
title: Multimodal assistants
description: How can an in-car assistant combine what it sees, what it hears and what it remembers?
importance: 5
category: Industry research
related_publications: true
---

At Geely, I designed the architecture of a multimodal in-car assistant. The system connected visual understanding and spoken interaction with memory, intent recognition, navigation and tool use.

A related question is what images and text should share in a learned representation. In M3-JEPA, we used a joint-embedding predictive architecture with a mixture of experts to learn both shared and modality-specific information. We evaluated the model on image–text retrieval, matching and visual question answering {% cite lei2025m3jepa %}.

## Related patent applications

The following Chinese patent applications cover three aspects of our work on multimodal learning.

- **202510235188.6** — Training multiple vision models and processing multimodal tasks
- **202510235192.2** — Training a multimodal model for visual question answering
- **202510235193.7** — Training models for multimodal learning and processing downstream tasks
