---
title: Homework 4 -- Ukrainian School Math with Small LLMs | HW4 | UCU AI 2026
author: Peleshko Marko-Zenon
course: Artificial Intelligence · UCU
date: 2026-12-12
---

## 1. Introduction and Dataset

The aim of this work is to improve the ability of an LLM to solve fifth-grade mathematical problems in Ukrainian.

The dataset contains 1,526 training problems and 3,561 test problems. I used stratified sampling to split the training dataset into 1,220 training and 306 validation examples. The evaluation metric is exact-match accuracy after answer normalization.

## 2. Baseline Experiments

I evaluated Gemma-3-4B-IT and MamayLM-Gemma-3-4B-IT for solving problems and Qwen3-4B as a Teacher Model.

- **Zero-shot:** the model returns only the final answer.
- **CoT:** the model generates a step-by-step solution.
- **PoT:** the model generates mathematical expressions that are evaluated using an external computational tool.

## 3. Knowledge Distillation and Fine-tuning

I used Qwen3-4B to generate step-by-step solutions for the 1,220 training problems. Each generated solution was checked by comparing its final answer with the reference answer. In total, 795 solutions were accepted and 425 were rejected.

I used the accepted examples for Supervised Fine-tuning of Gemma. Training used Teacher Forcing and Cross-Entropy Loss. Prompt and padding tokens were ignored.

To reduce memory requirements, I used QLoRA with frozen base weights and trainable low-rank matrices in attention and FFN projections.

**Training configuration:** rank = 16, alpha = 32, dropout = 0.05, learning rate = 2e-4, 2 epochs, effective batch size = 16, 100 optimizer steps, Paged AdamW 8-bit, NF4 and Double Quantization. The number of trainable parameters was 29,802,496.

## 4. Inference Optimization

I tested Selective Self-consistency. The model generated two additional solutions for weak skill categories using sampling. The original answer was replaced only when both additional generations agreed on another valid answer.

For Retrieval-based Few-shot Prompting, I used character-level TF-IDF with n-grams of lengths 2–4 and cosine similarity to find similar training problems from the same skill category.

Retrieval was applied to categories with validation accuracy below 90% or problems with invalid baseline predictions. I compared one and three retrieved examples. No additional training was required.

## 5. Experimental Results

| Model | Method | Accuracy |
|---|---|---:|
| Gemma | Zero-shot | 43.79% |
| Gemma | CoT | 83.66% |
| Gemma | PoT | 73.86% |
| MamayLM | Zero-shot | 28.10% |
| MamayLM | CoT | 78.10% |
| MamayLM | PoT | 76.14% |
| Fine-tuned Gemma | CoT | 93.79% |
| Fine-tuned Gemma | PoT | 65.69% |
| Fine-tuned Gemma | Self-consistency | 93.14% |
| Fine-tuned Gemma | Retrieval, k=1 | **94.12%** |
| Fine-tuned Gemma | Retrieval, k=3 | 93.14% |

CoT provided the largest improvement. Knowledge Distillation and Reasoning Training increased accuracy from 83.66% to 93.79%. Self-consistency did not improve the results.

Final Kaggle submissions: E07 and E12-A.

## 6. Limitations and Reproducibility

One limitation is the small dataset. Only 795 examples were used for fine-tuning, which makes training more complicated. Generated reasoning traces were verified only by their final answers.

The Teacher Model and TF-IDF vectorizer used only training data. Repeated method selection on the same validation set may lead to validation overfitting.

[Published LoRA adapter on Hugging Face](https://huggingface.co/Marko-Zenon/Gemma-3-4B-IT-Ukrainian-Math-LoRA)