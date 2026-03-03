# DSPy Demo

Demo materials presented at the **CS 839: AI Agents** (Spring 2026) class at UW-Madison.

[Lecture Slides (Google Slides)](https://docs.google.com/presentation/d/1dmN4jYlWwjclKy-qg9zLE2Ad_KxYAW50lDbZAWsNmn8/edit?usp=sharing)

## Overview

This demo introduces [DSPy](https://dspy.ai/), a framework for programming — not prompting — language models. It covers:

1. **Declarative vs Imperative LM calls** — Compare raw API calls (LiteLLM) with DSPy's signature-based approach using a movie review sentiment classifier
2. **Signatures, Modules, and Predictions** — DSPy's core abstractions for defining typed inputs/outputs
3. **Swappable modules** — Easily switch between `Predict`, `ChainOfThought`, and adapters (JSON, Chat) without rewriting prompts
4. **Multi-stage pipelines** — Build sequential (email processing) and looped (article drafting) pipelines by composing modules
5. **Tool use** — Integrate external tools (e.g., Wikipedia search) with `dspy.ReAct`
6. **Pipeline optimization** — Automatically improve prompts and few-shot examples using `MIPROv2`

## Setup

```bash
uv venv
source .venv/bin/activate
uv pip install dspy litellm datasets jupyter ipykernel ipywidgets
```

Set your LLM API key as an environment variable (e.g., `OPENAI_API_KEY`) or specify it in the `.env` file.

## Files

- `demo.ipynb` — Main demo notebook
- `search.py` — Wikipedia search tool used in the ReAct example
