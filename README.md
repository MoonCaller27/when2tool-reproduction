# When2Tool Reproduction

An reproduction of [When2Tool](https://arxiv.org/abs/2605.09252), which studies
when language models should use external tools.

## Overview

I recreated the logistic regression classifier that the original paper used, along with a deep learning extension to solve an idea. The code can be found in this repository.

## Setup
Due to GPU limitations, I evaluated a single model, Qwen3-4B, while the original paper aggregated data from 6 different models.### Requirements
GPU: A100 High Ram (80GB)

## Results

| Metric | Original paper | Reproduction | Deep Learning |
|---|---:|---:|---:|
| Task accuracy change (percentage points)| -0.7% | 0.2% | 3.29% |
| Tool-call reduction | 38% | 35% | 18% |
## Differences from the original

- Reproduction uses the original logistic regression classifier
- Deep Learning uses a MLP model
