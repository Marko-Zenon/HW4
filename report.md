
---
title: Homework 4 -- Ukrainian School Math with Small LLMs | HW4 | UCU AI 2026
author: Peleshko Marko-Zenon
course: Artificial Intelligence · UCU
date: 2026-12-12
---


---
title: Homework 4 -- Ukrainian School Math with Small LLMs | HW4 | UCU AI 2026
author: Peleshko Marko-Zenon
course: Artificial Intelligence · UCU
date: 2026-12-12
---

## 1. Introduction and Dataset

The aim of this work is to improve the ability of an LLM to solve fifth-grade mathematical problems in Ukrainian.

The training dataset contains 1,526 problems with correct answers, while the test dataset contains 3,561 problems without answers. The original training dataset was split into training and validation sets using stratified sampling.

The main evaluation metric is exact-match accuracy after answer normalization.

## 2. Baseline Experiments

I evaluated two models for solving mathematical problems: Gemma-3-4B-IT and MamayLM-Gemma-3-4B-IT. I also used Qwen3-4B as a Teacher Model for generating training data.

- **Zero-shot:** the model receives a mathematical problem without examples and returns only the final numerical answer.
- **Chain-of-Thought (CoT):** the model generates a step-by-step mathematical solution before providing the final answer.
- **Program-of-Thought (PoT):** the model generates mathematical expressions that are evaluated using an external computational tool.

The best baseline result was achieved by Gemma using CoT, with an accuracy of 83.66%.

## 3. Knowledge Distillation and Fine-tuning

The original dataset contained only a limited number of predefined solution steps. I used Qwen3-4B to generate step-by-step solutions for the 1,220 training problems. Each generated solution was checked by comparing its final answer with the reference answer. Out of 1,220 generated solutions, 795 were accepted and 425 were rejected.

I used the accepted examples to fine-tune Gemma-3-4B-IT using Supervised Fine-tuning (SFT). Training used Teacher Forcing and next-token Cross-Entropy Loss. Prompt and padding tokens were ignored in the loss calculation.

To reduce memory requirements, I used QLoRA instead of full fine-tuning. I applied LoRA to attention projections and feed-forward network projections. QLoRA additionally uses 4-bit NF4 quantization and Double Quantization.

| Parameter | Value |
|---|---|
| Training examples | 795 |
| LoRA rank / alpha | 16 / 32 |
| Learning rate | 2e-4 |
| Epochs | 2 |
| Effective batch size | 16 |
| Maximum sequence length | 1024 |
| Optimizer | Paged AdamW 8-bit |
| Quantization | NF4 + Double Quantization |
| Trainable parameters | 29,802,496 |

## 4. Inference Optimization

I first tested Selective Self-consistency. For selected weak skill categories, the model generated two additional solutions using sampling. The original answer was replaced only when both additional generations agreed on another valid answer. The resulting accuracy was 93.14%.

The final optimization approach was Retrieval-based Few-shot Prompting. The main idea was to find similar solved problems from the training dataset and include them in the prompt. No additional model training was required.

For retrieval, I used character-level TF-IDF with n-grams of lengths 2–4. The resulting vectors were L2-normalized, and cosine similarity was used to measure the similarity between problem statements. I also applied filtering by skill category and excluded identical problem statements.

Retrieval was applied selectively to weak skill categories or problems with missing or invalid baseline predictions. Weak categories were identified using validation accuracy below 90%. The new answer was accepted if it was valid; otherwise, the original prediction was preserved.

## 5. Experimental Results

All main experiments used the same validation split of 306 problems.

| Experiment | Model | Method | Accuracy |
|---|---|---|---:|
| E01 | Gemma | Zero-shot | 43.79% |
| E02 | Gemma | CoT | 83.66% |
| E03 | Gemma | PoT | 73.86% |
| E04 | MamayLM | Zero-shot | 28.10% |
| E05 | MamayLM | CoT | 78.10% |
| E06 | MamayLM | PoT | 76.14% |
| E07 | Fine-tuned Gemma | CoT | 93.79% |
| E08 | Fine-tuned Gemma | PoT | 65.69% |
| E09 | Fine-tuned Gemma | Self-consistency | 93.14% |
| E12-A | Fine-tuned Gemma | Retrieval, k=1 | 94.12% |
| E12-B | Fine-tuned Gemma | Retrieval, k=3 | 93.14% |

CoT improved Gemma's accuracy from 43.79% to 83.66%. Fine-tuning provided another significant improvement, increasing accuracy to 93.79%. Retrieval-based Few-shot Prompting provided a smaller additional improvement, reaching 94.12%.

Final Kaggle submissions: E07 and E12-A.

## 6. Limitations and Reproducibility

One limitation is the small dataset. Only 795 examples were used for fine-tuning, which makes training more complicated. The generated reasoning traces were verified only by their final answers.

The Teacher Model generated training examples only from the training subset. The retrieval database also contained only accepted training examples. The TF-IDF vectorizer was fitted on training statements only.

I published the trained LoRA adapter on Hugging Face:

[Gemma-3-4B-IT-Ukrainian-Math-LoRA](https://huggingface.co/Marko-Zenon/Gemma-3-4B-IT-Ukrainian-Math-LoRA)