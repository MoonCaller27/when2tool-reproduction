# When2Tool Reproduction

An independent reproduction of [When2Tool](https://arxiv.org/abs/2605.09252),
a benchmark for studying when language models should use external tools.

## Overview

This project reproduces the paper's logistic regression probe for predicting
whether a tool is needed. It also explores an extension that replaces the
logistic regression classifier with a multilayer perceptron (MLP).

Both experiments use Qwen3-4B-Instruct. The original paper evaluated six
models; the original-paper results below are specifically for Qwen3-4B.

## Results

| Metric | Original paper | Logistic regression reproduction | MLP extension |
|---|---:|---:|---:|
| Task accuracy change | −0.7 pp | +0.2 pp | +3.29 pp |
| Tool-call reduction | 38.2% | 35% | 18% |

Accuracy changes are in percentage points. Tool-call reduction is calculated
relative to the amount of tool calls under the default (without the probe).


GPU: NVIDIA A100 80 GB

## Differences

- The original paper evaluated six models; this project evaluates Qwen3-4B.
- The MLP is an extension of the paper's logistic regression approach.
- The original paper does three runs; this project does one due to limited GPU resources.
- The logistic regression reproduction uses the final hidden layer; the MLP model uses all hidden layers.
