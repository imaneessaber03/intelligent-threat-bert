# Experimental Setup and Model Comparison

## Dataset

The project uses the public MITRE TRAM dataset. After preprocessing, the working dataset contains:

- 4,732 labelled sentences
- 49 MITRE ATT&CK technique classes
- 11 associated tactic classes

The stratified split used in the experiments is:

| Subset | Number of sentences |
|---|---:|
| Training | 3,312 |
| Validation | 710 |
| Test | 710 |
| **Total** | **4,732** |

## Compared models

Four approaches were evaluated:

1. TF-IDF + Logistic Regression
2. TF-IDF + Linear SVM
3. Fine-tuned BERT-base
4. Fine-tuned SecBERT

The two TF-IDF approaches are classical machine-learning baselines. BERT-base and SecBERT use contextual Transformer representations and are fine-tuned for the ATT&CK technique classification task.

## Test-set results

| Model | Technique accuracy | Technique macro F1 | Tactic accuracy | Tactic macro F1 |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 88.9% | 0.825 | 91.0% | 0.868 |
| TF-IDF + Linear SVM | 88.6% | 0.814 | 90.7% | 0.867 |
| BERT-base | 89.3% | 0.805 | 92.1% | 0.895 |
| SecBERT | 88.9% | 0.833 | 92.1% | 0.897 |

Accuracy measures the proportion of correct predictions. Macro F1 computes the F1 score independently for each class and averages the class scores, giving each class equal weight.

The results show that the approaches have different strengths across the reported metrics. The TF-IDF baselines remain competitive on this test set. SecBERT records the highest technique macro F1 and tactic macro F1 among the four evaluated models, while BERT-base and SecBERT share the reported tactic accuracy.

## Paraphrase robustness check

A separate set of 48 manually paraphrased sentences was used as an indicative robustness check. SecBERT achieved:

- Technique accuracy: 75.0%
- Tactic accuracy: 85.4%

This evaluation set is small. The results should therefore be treated as preliminary and not as a definitive estimate of performance on unseen CTI sources.

## Model selected for the prototype

SecBERT was selected for the demonstration application, taking into account its macro F1 results and the separate paraphrase evaluation. This selection is specific to the experiments and dataset in this project; it does not establish that SecBERT is universally superior to the other approaches.

## Limitations

- The classification label set contains 49 techniques, not the complete MITRE ATT&CK knowledge base.
- The task predicts one technique per sentence, while real sentences may describe multiple behaviours.
- A stratified sentence-level split may allow sentences from the same source report to appear in different subsets.
- The paraphrase robustness check contains only 48 examples.
- The experiments concern English-language CTI text.
- Model predictions require analyst validation and should be interpreted in context.
