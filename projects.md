---
layout: page
title: Projects
permalink: /projects/
---

Personal ML/AI projects I build for learning and practice.

## ai-travel-assistant
**[github.com/luca-frittoli/ai-travel-assistant](https://github.com/luca-frittoli/ai-travel-assistant)**

A small **retrieval-augmented generation (RAG) system** that answers user questions about a travel destination, grounded in open travel guides from **Wikivoyage**.

- **Open-weight models:** uses open-weight LLMs and embedding models, so the whole pipeline is open source and **runnable locally**.
- **Grounded answers:** answers are generated from passages retrieved from the guides, with retrieval refinements such as filtering by city.
- **Evaluation:** includes an **LLM-as-a-judge** evaluation setup to measure answer quality.
