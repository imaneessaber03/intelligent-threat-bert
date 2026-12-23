# Intelligent Threat Intelligence Classification

An NLP-based cybersecurity project that classifies sentences from Cyber Threat Intelligence (CTI) reports according to the MITRE ATT&CK framework using traditional machine-learning baselines and fine-tuned Transformer models.

## Project Overview

Security analysts process large volumes of unstructured threat reports. Identifying the attacker behaviours described in these reports and mapping them to MITRE ATT&CK techniques can be time-consuming.

This project explores an automated, sentence-level classification approach. It uses the public MITRE TRAM dataset and compares TF-IDF baselines with BERT-base and SecBERT. The selected SecBERT model is integrated into a Streamlit demonstration application for analysing individual sentences and complete reports.

## Objectives

- Prepare and analyse CTI text data from the MITRE TRAM dataset.
- Classify sentences into 49 MITRE ATT&CK techniques.
- Derive the corresponding 11 ATT&CK tactics.
- Compare traditional machine-learning models with fine-tuned Transformer models.
- Evaluate predictive performance and robustness to paraphrased sentences.
- Provide an interactive Streamlit application to assist CTI analysis.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- scikit-learn
- pandas
- Streamlit
- TF-IDF, Logistic Regression and Linear SVM
- BERT-base and SecBERT
- MITRE ATT&CK

## Dataset

The experiments use the public MITRE TRAM dataset published by the Center for Threat-Informed Defense. After preprocessing, the working dataset contains 4,732 labelled sentences covering 49 techniques and 11 tactics.

The data is split into training, validation and test sets using a stratified 70/15/15 split:
- Training: 3,312 sentences
- Validation: 710 sentences
- Test: 710 sentences

A separate set of 48 paraphrased sentences is used for an indicative robustness evaluation.

## Models and Results

The following models are compared:

1. TF-IDF + Logistic Regression
2. TF-IDF + Linear SVM
3. Fine-tuned BERT-base
4. Fine-tuned SecBERT

### Test-set performance

| Model | Technique accuracy | Technique macro F1 | Tactic accuracy | Tactic macro F1 |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 88.9% | 0.825 | 91.0% | 0.868 |
| TF-IDF + Linear SVM | 88.6% | 0.814 | 90.7% | 0.867 |
| BERT-base | 89.3% | 0.805 | 92.1% | 0.895 |
| SecBERT | 88.9% | 0.833 | 92.1% | 0.897 |

### Paraphrase robustness

On the separate 48-sentence paraphrase set, SecBERT achieved 75.0% technique accuracy and 85.4% tactic accuracy. This set is relatively small, so these results should be interpreted as indicative rather than conclusive.

SecBERT was selected for the demonstration application based on its technique macro F1 and its performance on the paraphrase evaluation. The TF-IDF baselines remain competitive on the original test set.

## Demonstration Application

The Streamlit application provides:

- **Sentence analysis:** predicts the ATT&CK technique and associated tactic, displays confidence scores and the top three predictions, and provides a link to the ATT&CK technique.
- **Full-report analysis:** splits a report into sentences, classifies them, filters predictions using a configurable confidence threshold, summarises the tactics observed and allows results to be exported as CSV.

Run the application from the project root:

```bash
streamlit run app/app.py
```

Install the required dependencies first:

```bash
pip install -r requirements.txt
```

The commands above assume the repository contains the application entry point and requirements file at the indicated paths.

## Limitations

- The classifier covers 49 techniques, not the complete MITRE ATT&CK knowledge base.
- The current formulation predicts one technique per sentence; sentences describing multiple behaviours are not fully represented.
- The random data split may place sentences from the same source report in different subsets.
- The robustness evaluation uses only 48 manually paraphrased sentences and is therefore limited.
- The experiments use English-language CTI text.
- Predictions are intended to assist analysts and should be reviewed in context; they are not a substitute for expert validation.

## Project Status

Research and prototype implementation. The repository will be updated with the source code, application assets, evaluation outputs and documentation as they are prepared for publication.

## Author

**Imane Essaber**

Academic year: 2026–2027
