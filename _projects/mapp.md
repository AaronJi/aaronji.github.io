---
layout: page
title: MAPP
description: Where do languages lose coverage between pretraining and post-training?
importance: 1
category: Current research
---

A language can appear in dozens of datasets and still have very little training material. Repeated translations of the same tasks can make the available data look more diverse than it is.

We surveyed **36 public pretraining collections and 188 post-training collections** against 7,084 living-language identifiers. We measured pretraining text in normalized characters so that the comparison would not depend on a particular tokenizer. For post-training, we counted response equivalents and recorded how the data were sourced and where people contributed.

## What the counts reveal

We found usable size estimates for 2,172 identifiers in pretraining and 524 in post-training. For 1,433 identifiers with some pretraining resources, we could find no usable estimate of post-training volume. These gaps may reflect incomplete reporting. The underlying data may still exist.

The distinction matters when deciding whether to collect original text, add task-specific examples or diversify sources. In small fine-tuning experiments with Swahili and Zulu, synthetic examples did not fully reproduce the gains we saw with human data.

[Explore languages and trace datasets on the MAPP website](https://brian-wesley.github.io/MAPP/)
