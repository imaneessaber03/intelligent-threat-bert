# Experimental Methodology

## 1. Task formulation

The project treats Cyber Threat Intelligence (CTI) sentence mapping as a multi-class classification task. Given a sentence extracted from a threat report, the model predicts one of 49 MITRE ATT&CK techniques.

The associated tactic is then derived from the predicted technique through the ATT&CK hierarchy. For techniques associated with multiple tactics, the project uses one principal, representative tactic. This hierarchical design keeps technique and tactic predictions consistent.

## 2. Dataset

The experiments use the public MITRE TRAM (Threat Report ATT&CK Mapper) dataset, published by the Center for Threat-Informed Defense. The report describes the original collection as 5,089 sentences extracted from 149 public CTI reports and annotated with ATT&CK techniques.

After preprocessing and filtering, the working dataset contains:

- **4,732 sentences**
- **49 technique classes**
- **11 tactic classes**

The difference between the original collection size and the final working set results from the cleaning and filtering operations below.

## 3. Preprocessing

The report documents the following operations:

1. Normalize whitespace and special characters.
2. Remove sentences shorter than 10 characters.
3. Remove exact duplicates.
4. Remove sentences carrying contradictory technique annotations.
5. Exclude technique **T1557.001**, which had only four examples and was considered too rare for reliable training and evaluation.
6. Associate each technique with one principal tactic for the hierarchical prediction task.

The resulting dataset is imbalanced: some techniques have substantially more examples than others. This is why macro-averaged metrics are reported alongside accuracy.

## 4. Train, validation and test split

The final dataset is divided using a stratified split so that class proportions are preserved across subsets.

| Subset | Sentences | Purpose |
|---|---:|---|
| Training | 3,312 | Fit model parameters |
| Validation | 710 | Select hyperparameters and best checkpoint |
| Test | 710 | Final evaluation |
| **Total** | **4,732** | **49 techniques / 11 tactics** |

The validation set is used for hyperparameter selection and early stopping. The test set is kept separate and used only for final evaluation.

**Evaluation caveat:** the split is random at sentence level. Sentences originating from the same CTI report may therefore appear in different subsets. The report notes that this can make measured performance somewhat optimistic; a split grouped by source report would provide a more conservative estimate.

## 5. Models evaluated

Four approaches are compared under the same data split.

### 5.1 TF-IDF + Logistic Regression

Text is represented by concatenating two TF-IDF feature sets:

- Word n-grams of size 1–2.
- Character n-grams of size 3–5.

A Logistic Regression classifier is trained with class weighting (class_weight = balanced).

### 5.2 TF-IDF + Linear SVM

The same concatenated TF-IDF representation is used with a linear Support Vector Machine. Class weighting is also enabled to account for class imbalance.

### 5.3 BERT-base

The project fine-tunes the bert-base-uncased checkpoint. Each sentence is tokenized using WordPiece and framed with the special [CLS] and [SEP] tokens. The final [CLS] representation (768 dimensions) is passed to a linear classification layer, followed by softmax over the 49 technique classes.

### 5.4 SecBERT

The same classification setup is applied to the jackaduma/SecBERT checkpoint, a BERT-family model pretrained on cybersecurity-related text. The aim is to assess whether domain-specific pretraining helps identify CTI behaviours and cybersecurity terminology.

## 6. Transformer fine-tuning configuration

The report specifies the following configuration:

| Hyperparameter | BERT-base | SecBERT |
|---|---:|---:|
| Checkpoint | bert-base-uncased | jackaduma/SecBERT |
| Maximum sequence length | 96 tokens | 96 tokens |
| Padding | Dynamic | Dynamic |
| Optimizer | AdamW | AdamW |
| Weight decay | 0.01 | 0.01 |
| Learning rate | 4 × 10⁻⁵ | 5 × 10⁻⁵ |
| Linear warmup | 10% | 10% |
| Batch size | 16 | 16 |
| Maximum epochs | 10 | 10 |
| Early stopping | Patience 3, based on validation macro F1 | Patience 3, based on validation macro F1 |
| Random seed | 42 | 42 |

The classification head and encoder are fine-tuned using cross-entropy loss. The checkpoint from the best validation macro F1 epoch is retained.

The report identifies PyTorch, Hugging Face Transformers and scikit-learn as the main machine-learning libraries.

## 7. Evaluation protocol

The evaluation includes:

- **Accuracy:** proportion of correctly classified sentences.
- **Precision, recall and macro F1:** class-wise metrics averaged without weighting by class frequency.
- **Weighted F1:** F1 averaged according to each class’s support.
- **Top-3 accuracy:** whether the correct technique appears among the model’s three highest-ranked predictions.
- **Confusion matrices:** including analysis at tactic level.
- **Qualitative error analysis:** review of representative misclassifications.
- **Bootstrap confidence intervals:** 95% intervals based on 1,000 resamples of the test set.

For the TF-IDF baselines, the validation set is used to select the regularization parameter C. For BERT models, it is used to select the best epoch through early stopping. The test set is reserved for final reporting.

## 8. Paraphrase robustness evaluation

In addition to the held-out TRAM test set, the project evaluates generalization using **48 manually written paraphrases**, one for each of the 48 retained technique classes. The sentences describe the underlying behaviour while avoiding common identifying keywords where possible.

This is a small, project-specific robustness set. Its results are indicative and should not be interpreted as a large-scale external benchmark. The report also notes that the robustness evaluation influenced the selection of SecBERT, so it should be considered separately from the untouched TRAM test evaluation.

## 9. Limitations

- The classifier covers 49 techniques, not the full MITRE ATT&CK knowledge base.
- The task assigns one technique per sentence, although a sentence may describe multiple behaviours.
- The sentence-level random split may place sentences from the same source report in different subsets.
- A single principal tactic is assigned to each technique for this experiment, although ATT&CK techniques can be associated with multiple tactics.
- The paraphrase set contains only 48 examples and is therefore indicative.
- The source reports are in English; French-language use would require additional evaluation and potentially a multilingual model.

These limitations should be considered when interpreting the reported metrics or applying the model to new CTI reports.
