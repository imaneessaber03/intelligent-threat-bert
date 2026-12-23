# How the Models Work

This document explains the four approaches evaluated in the project for mapping Cyber Threat Intelligence (CTI) sentences to MITRE ATT&CK techniques and tactics.

## 1. Common classification workflow

All approaches start from a labelled CTI sentence. The target label is one of the 49 ATT&CK techniques represented in the prepared dataset. The corresponding tactic is then associated with the predicted technique using the project's technique-to-tactic mapping.

At a high level:

1. Receive a CTI sentence.
2. Convert the sentence into a representation the selected model can process.
3. Predict an ATT&CK technique from the supported label set.
4. Retrieve the tactic associated with that technique.
5. Present the prediction for analyst review.

The models learn from labelled examples. They do not independently verify whether an event occurred in a real environment.

## 2. TF-IDF + Logistic Regression

### How it works

TF-IDF (Term Frequency–Inverse Document Frequency) converts text into a numerical vector. It gives more weight to terms that are informative in a document while reducing the influence of terms that appear frequently across many documents.

The vector is provided to a Logistic Regression classifier. The classifier learns relationships between weighted terms and the known technique labels, then estimates a score for each class.

### Strengths

- Fast to train and run.
- Relatively simple to inspect and reproduce.
- Provides a useful traditional machine-learning baseline.

### Limitations

- Relies heavily on lexical patterns.
- Does not naturally understand word order or deep contextual meaning.
- Similar behaviours expressed with different vocabulary may be harder to match.

## 3. TF-IDF + Linear SVM

### How it works

This approach uses the same TF-IDF text representation as the Logistic Regression baseline. Instead of Logistic Regression, it uses a Linear Support Vector Machine classifier.

The SVM learns decision boundaries that separate the technique classes in the TF-IDF feature space. At prediction time, it evaluates the input vector against those learned boundaries and selects a class.

### Strengths

- Often effective for high-dimensional sparse text features.
- Provides a strong classical text-classification baseline.
- Training and inference are generally efficient.

### Limitations

- Like the Logistic Regression baseline, it depends on surface-level text features.
- It does not use Transformer attention to model contextual relationships.
- Its decision scores should not automatically be interpreted as calibrated probabilities.

## 4. BERT-base

### How it works

BERT (Bidirectional Encoder Representations from Transformers) is a Transformer language model. Unlike a simple bag-of-words representation, it processes tokens in context, using self-attention to represent how words relate to other words in a sentence.

For this project, a classification layer is fine-tuned on top of the pre-trained BERT-base model using the labelled CTI sentences. Fine-tuning adapts the model's language representations to the project's ATT&CK technique classification task.

### Why context matters

For example, the terms “access”, “account” or “process” can have different meanings depending on the surrounding sentence. BERT uses the surrounding context to build token representations, rather than treating each word as an isolated feature.

### Limitations

- Requires more computational resources than the TF-IDF baselines.
- Fine-tuning and inference are generally slower.
- General-purpose pre-training does not guarantee specialised cybersecurity understanding.

## 5. SecBERT

### How it works

SecBERT is a BERT-family language model pre-trained on cybersecurity-related text. Its pre-training domain gives it exposure to security vocabulary and expressions that may be uncommon in general-purpose text.

In this project, SecBERT is fine-tuned on the same labelled CTI classification task. The fine-tuning process adapts its contextual representations to predict one of the 49 ATT&CK techniques.

The inference workflow is therefore similar to BERT-base:

1. Tokenize the CTI sentence using the model's tokenizer.
2. Pass the tokens through the fine-tuned SecBERT encoder.
3. Use the classification head to produce class scores.
4. Select the predicted technique.
5. Map that technique to its associated tactic.

### Why evaluate SecBERT?

CTI reports contain specialised terms, malware names, security operations vocabulary and descriptions of attacker behaviour. A model pre-trained on cybersecurity text may represent this language more appropriately than a general-domain language model.

This is a motivation for evaluating SecBERT, not a guarantee that it will outperform BERT-base on every dataset.

## 6. Comparison of the approaches

| Approach | Text representation | Classifier | Contextual understanding |
|---|---|---|---|
| TF-IDF + Logistic Regression | Sparse TF-IDF vectors | Logistic Regression | No |
| TF-IDF + Linear SVM | Sparse TF-IDF vectors | Linear SVM | No |
| BERT-base | Contextual Transformer embeddings | Fine-tuned classification head | Yes |
| SecBERT | Cybersecurity-domain contextual Transformer embeddings | Fine-tuned classification head | Yes |

## 7. Important interpretation

The models perform sentence-level classification within the project's supported label set. A prediction is a suggested mapping, not proof of malicious activity. Analysts should review the original report, surrounding context and relevant ATT&CK documentation before using a prediction in an assessment.

The project predicts one technique per sentence. Real CTI sentences can describe several behaviours, and the current formulation does not fully represent multi-label cases.
