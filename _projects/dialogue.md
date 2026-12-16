---
layout: page
title: Dialogue planning and emotion
description: How should an assistant choose a conversational strategy and decide when to change it?
importance: 3
category: Industry research
related_publications: true
---

At Geely, I led the development of a dialogue model deployed in vehicles. Our system combined scene recognition, retrieval of past interactions and control over speaking style. A key decision was when to keep using a strategy and when to switch as the conversation evolved.

In StraQ*, we used long-term rewards to plan a response strategy {% cite wang2025planner %}. In DreamCUB, we modeled hidden aspects of the user’s state, such as emotion and intent, to anticipate how the conversation might unfold {% cite zhao2025dream %}. ToSCA lets the agent reason about both the strategy and how long to pursue it {% cite wang2026tosca %}.

We also studied how an agent chooses and expresses emotion. EmoFSM tracks interaction states in supportive dialogue {% cite zhao2026emofsm %}. Self-EmoQ uses value-based planning to guide emotional expression as speech is generated {% cite zhao2026selfemoq %}.
