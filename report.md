
---
title: Homework 4 -- Ukrainian School Math with Small LLMs | HW4 | UCU AI 2026

author: Peleshko Marko-Zenon

course: Artificial Intelligence · UCU

date: 2026-12-12
---

## 1. Introduction and Problem Statement

The aim of this work is to improve the ability of an LLM to solve fifth-grade mathematical problems in Ukrainian. As input, the LLM receives the text of a problem and returns an answer as text. At first glance, it does not seem to be a very complicated task. However, an LLM predicts the next token rather than explicitly performing mathematical operations.

## 2. Dataset and Evaluation Methodology

### 2.1. Dataset Description

We have three CSV files:

- `train.csv` — contains 1,526 problems with correct answers.
- `test.csv` — contains 3,561 problems without answers.
- `sample_submission.csv` — contains a submission template for 3,561 problems.

The training file contains eight columns: `id`, `skill`, `skill_title`, `statement`, `answer`, `steps`, `hints`, and `typical_errors`.

Only a limited number of problems had predefined solution steps, which was one of the reasons why I used a teacher model. The original training dataset was split into training and validation sets using stratified sampling.


### 2.2. Evaluation Metric and Answer Normalization

The main evaluation metric is exact-match accuracy, which is the proportion of predicted answers that exactly match the reference answers after normalization. I did not give additional points for partially correct answers.

Answer normalization was used to remove irrelevant formatting differences while preserving the mathematical meaning and required answer representation.

## 3. Baseline Experiments

### 3.1. Model Selection

I evaluated two models for solving mathematical problems: Gemma-3-4B-IT and MamayLM-Gemma-3-4B-IT. I also used Qwen3-4B as a Teacher Model for generating training data.

Gemma-3-4B-IT was selected as the main Student Model. MamayLM was evaluated as an alternative because of its Ukrainian-language adaptation. Qwen3-4B was used exclusively for knowledge distillation and did not generate final test predictions.

### 3.2. Zero-shot Prompting

In this approach, the model receives a mathematical problem without examples and is instructed to return only the final numerical answer. This experiment established the baseline performance without additional reasoning instructions.

### 3.3. Chain-of-Thought (CoT)

In this approach, the model is instructed to generate a step-by-step mathematical solution before providing the final answer. The goal was to determine whether explicit reasoning improves mathematical accuracy.

### 3.4. Program-of-Thought (PoT)

In this approach, the model generates mathematical expressions that are evaluated using an external computational tool. The tool performs arithmetic operations but does not independently solve the problem. The model is still responsible for selecting the correct operations and constructing the expression.

The best baseline result was achieved by Gemma using CoT, with an accuracy of 83.66%. This was significantly better than Zero-shot prompting.

## 4. Knowledge Distillation and Fine-tuning

### 4.1. Teacher Model and Training Data Preparation

The original dataset contained only a limited number of predefined solution steps. So, I used Teacher Model to generate step-by-step solutions for the 1,220 training problems. Each generated solution was checked by comparing its final answer with the reference answer. Only solutions with correct final answers were accepted. Out of 1,220 generated solutions, 795 were accepted and 425 were rejected. The acceptance rate was approximately 65.16%.

### 4.2. Supervised Fine-tuning

I used the accepted examples to fine-tune Gemma-3-4B-IT using Supervised Fine-tuning (SFT).

The model was trained to generate complete reasoning traces followed by the final answer. Training used Teacher Forcing and next-token Cross-Entropy Loss. I also implemented assistant-only loss masking, so that only assistant response tokens contributed to the training loss. Prompt and padding tokens were ignored.

### 4.3. LoRA and QLoRA

To reduce memory requirements, I used QLoRA instead of full fine-tuning.

LoRA introduces trainable low-rank matrices into selected linear layers while keeping the original model weights frozen. I applied it to attention projections and feed-forward network projections. QLoRA additionally uses 4-bit NF4 quantization and Double Quantization to reduce memory consumption. Gradient Checkpointing and Paged AdamW 8-bit were also used during training.

### 4.4. Training Configuration

The model was trained for two epochs using the configuration below.

| Parameter | Value |
|---|---|
| Base model | Gemma-3-4B-IT |
| Training examples | 795 |
| Method | SFT + QLoRA |
| LoRA rank | 16 |
| LoRA alpha | 32 |
| Learning rate | 2e-4 |
| Epochs | 2 |
| Effective batch size | 16 |
| Maximum sequence length | 1024 |
| Optimizer | Paged AdamW 8-bit |
| Quantization | NF4 |
| Double Quantization | Enabled |
| Trainable parameters | 29,802,496 |

After fine-tuning, Gemma achieved 93.79% accuracy with CoT, compared with 83.66% before fine-tuning. 

## 5. Inference Optimization

After fine-tuning, I experimented with several approaches to improve inference accuracy further.

### 5.1. Failed and Excluded Approaches

I first tested Selective Self-consistency. For selected weak skill categories, the model generated two additional solutions using sampling. The original answer was replaced only when both additional generations agreed on another valid answer.

The resulting accuracy was 93.14%, which was lower than the original fine-tuned model's 93.79%. This showed that multiple generations do not necessarily guarantee a correct answer, as they can share the same reasoning errors.


### 5.2. Retrieval-based Few-shot Prompting

The final optimization approach was Retrieval-based Few-shot Prompting.

The main idea was to find similar solved problems from the training dataset and include them in the prompt. This gives the model additional examples of how to approach problems from the same skill category. I used only accepted training examples as the retrieval database. No additional model training was required.

### 5.3. TF-IDF and Example Selection

For retrieval, I used character-level TF-IDF with n-grams of lengths 2–4. The resulting vectors were L2-normalized, and cosine similarity was used to measure the similarity between problem statements. I also applied filtering by skill category and excluded identical problem statements. The vectorizer was fitted only on training statements.

Two configurations were evaluated: one retrieved example (k=1) and three retrieved examples (k=3). The one-example configuration achieved 94.12% accuracy, while using three examples resulted in 93.14%.

### 5.4. Final Inference Configuration

I selected E12-A as the final retrieval configuration. Retrieval was applied selectively to weak skill categories or problems with missing or invalid baseline predictions. Weak categories were identified using validation accuracy below 90%.

The original fine-tuned model generated the initial prediction. Selected problems were then processed again using retrieved examples. The new answer was accepted if it was valid; otherwise, the original prediction was preserved. For the test dataset, 679 problems were selected for additional generation, and 130 answers were changed.

## 6. Experimental Results

### 6.1. Validation Results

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

### 6.2. Results Analysis

The experiments showed that prompting strategy had a significant impact on mathematical accuracy. CoT improved Gemma's accuracy from 43.79% to 83.66%, demonstrating the importance of explicit step-by-step reasoning.

Fine-tuning provided another significant improvement, increasing accuracy to 93.79%. This suggests that training on generated reasoning traces helped the model learn a more suitable approach to mathematical problems.

Retrieval-based Few-shot Prompting provided a smaller additional improvement, reaching 94.12%. However, the improvement was limited: five previously incorrect predictions were corrected, while four previously correct predictions became incorrect.

### 6.3. Kaggle Leaderboard Results

- E07 — Fine-tuned Gemma with CoT.
- E12-A — Fine-tuned Gemma with Retrieval-based Few-shot Prompting.

## 7. Limitations and Reproducibility

### 7.1. Error Analysis

One limitation is the small dataset. Only 795 examples were used for fine-tuning, which makes training more complicated. The validation set also contained only 306 problems, so individual predictions had a noticeable impact on the final accuracy.

### 7.2. Overfitting and Data Leakage

All main experiments used the same stratified training and validation split. The Teacher Model generated training examples only from the training subset, while validation and test problems were excluded from the training process. The retrieval database also contained only accepted training examples. The TF-IDF vectorizer was fitted on training statements only.

### 7.3. Model Publication

I published the trained LoRA adapter on Hugging Face:

[Gemma-3-4B-IT-Ukrainian-Math-LoRA](https://huggingface.co/Marko-Zenon/Gemma-3-4B-IT-Ukrainian-Math-LoRA)

## 8. Conclusion

In this project, I evaluated different approaches to improve the mathematical reasoning capabilities of small language models on Ukrainian fifth-grade mathematics problems. The final solution combines a fine-tuned Gemma model with selective retrieval-based prompting. The main limitation is the relatively small training dataset and the fact that generated reasoning traces were verified only by their final answers.

Overall, the experiments demonstrated that combining appropriate prompting strategies with fine-tuning can significantly improve the mathematical problem-solving performance of a relatively small LLM.