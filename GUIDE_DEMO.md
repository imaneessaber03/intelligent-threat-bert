# Demonstration Guide — CTI Sentence Classification

## 1. Purpose

This guide provides a conceptual walkthrough of how a system can classify sentences from Cyber Threat Intelligence (CTI) reports into MITRE ATT&CK techniques and tactics.

**Important:** This repository documents the models and experiments. It does not include an executable application, trained model weights, or a downloadable dataset. The steps below explain the classification workflow; they are not installation or execution instructions.

## 2. Example CTI sentence

Illustrative sentence:

> The malware extracts credentials from LSASS memory.

This behaviour is associated with **T1003.001 — LSASS Memory**, under the **Credential Access** tactic in MITRE ATT&CK.

This example illustrates the type of mapping the system aims to perform. Any automated prediction must still be reviewed in context.

## 3. Classification workflow

### Step 1 — Text preparation

The CTI sentence is cleaned and prepared before being processed. The exact preprocessing operations depend on the model approach and its configuration.

### Step 2 — Text representation

Traditional machine-learning models use a numerical TF-IDF representation, which weights terms according to their frequency across the text collection.

BERT-base and SecBERT use their respective tokenizers to convert the input sentence into tokens and token IDs that can be processed by the Transformer model.

### Step 3 — Technique prediction

The model processes the sentence representation and produces a score for each ATT&CK technique class learned during training. The class with the highest score can be presented as the primary prediction.

### Step 4 — Tactic mapping

The predicted technique can be mapped to its corresponding tactic using the MITRE ATT&CK knowledge structure.

### Step 5 — Analyst validation

The analyst reviews the original sentence, its surrounding context, and the model prediction. The proposed technique should only be accepted after confirming that it accurately represents the behaviour described.

## 4. Understanding prediction scores

A model output score indicates how strongly the model favours one class compared with the other classes considered. It is not automatically a calibrated probability and should never be treated as evidence on its own.

Short, ambiguous, or out-of-domain sentences may lead to incorrect predictions.

## 5. Comparing the approaches

This project documents four classification approaches:

- **TF-IDF + Logistic Regression:** a traditional, efficient model based on term-frequency features.
- **TF-IDF + Linear SVM:** a traditional model that separates classes using linear decision boundaries.
- **BERT-base:** a general-purpose pretrained Transformer fine-tuned for the classification task.
- **SecBERT:** a BERT-family model pretrained on cybersecurity-related text and then fine-tuned for the classification task.

Useful evaluation measures include accuracy, macro F1-score, and the confusion matrix. Macro F1 gives equal weight to each class and is particularly useful when the dataset contains imbalanced classes.

Detailed experimental results are available in [MODEL_COMPARISON.md](MODEL_COMPARISON.md), while the model architectures are described in [MODEL_ARCHITECTURES.md](MODEL_ARCHITECTURES.md).

## 6. Limitations to keep in mind

- The classifier can only predict among the technique classes represented during training.
- A sentence may describe multiple behaviours, while the evaluated task may produce only one technique label.
- Measured performance depends on the dataset, its split, and the experimental protocol.
- A model prediction does not replace CTI analysis or validation by a human analyst.

## 7. Project documentation scope

This repository focuses on documenting the model architectures, experimental comparison, and interpretation of results. It does not distribute the application source code, trained model weights, or the datasets used in the experiments.
