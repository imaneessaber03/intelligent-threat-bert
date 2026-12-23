# Intelligent Threat Intelligence Classification

A study of machine-learning and Transformer-based approaches for mapping Cyber Threat Intelligence (CTI) sentences to MITRE ATT&CK techniques and tactics.

## Project objective

The project investigates how natural language processing can help analysts structure unstructured CTI reports by suggesting an ATT&CK technique for each sentence.

It compares four approaches:

- TF-IDF + Logistic Regression
- TF-IDF + Linear SVM
- Fine-tuned BERT-base
- Fine-tuned SecBERT

## How the models work

The repository focuses on explaining the models, their classification workflow, their differences and the experimental results. It does not distribute the trained weights, datasets or application source code.

Read the technical explanation: **[How the Models Work](MODEL_ARCHITECTURES.md)**.

## Dataset and evaluation

The experiments use the public MITRE TRAM dataset. The prepared dataset contains 4,732 labelled sentences, 49 technique classes and 11 associated tactics.

The stratified split contains 3,312 training, 710 validation and 710 test sentences.

### Test-set results

| Model | Technique accuracy | Technique macro F1 | Tactic accuracy | Tactic macro F1 |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 88.9% | 0.825 | 91.0% | 0.868 |
| TF-IDF + Linear SVM | 88.6% | 0.814 | 90.7% | 0.867 |
| BERT-base | 89.3% | 0.805 | 92.1% | 0.895 |
| SecBERT | 88.9% | 0.833 | 92.1% | 0.897 |

SecBERT was selected for the prototype application. The results are specific to this dataset and experimental setup; they do not establish a universally best model.

See **[Experimental Setup and Model Comparison](MODEL_COMPARISON.md)** for metric definitions, robustness results and limitations.

## Scope and limitations

This is a sentence-level classification study over a restricted set of ATT&CK techniques. It predicts one technique per sentence and does not cover the complete ATT&CK knowledge base. Predictions are decision-support suggestions and require analyst validation.

## Author

**Imane Essaber**

Academic year: 2026–2027
