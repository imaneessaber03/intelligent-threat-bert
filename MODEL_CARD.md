# Model Card — CTI to MITRE ATT&CK Classifier

## Summary

This project explores sentence-level classification of Cyber Threat Intelligence (CTI) text into a limited set of MITRE ATT&CK techniques and associated tactics. The experiments compare TF-IDF baselines, BERT-base and SecBERT. SecBERT is the model selected for the prototype application.

## Intended use

- Support analysts during the triage and structuring of English-language CTI reports.
- Suggest a likely ATT&CK technique for an individual sentence.
- Help organise sentence-level findings during preliminary analysis.

The output is decision support only. An analyst must validate predictions against the original report and other evidence.

## Out-of-scope use

- Autonomous incident response or containment.
- Treating model output as confirmed threat intelligence.
- Mapping every ATT&CK technique or every possible attacker behaviour.
- Processing languages other than English without additional evaluation.

## Training and evaluation data

The experiments use the public MITRE TRAM dataset. The processed project dataset contains 4,732 labelled sentences, 49 technique classes and 11 tactic classes. The reported split contains 3,312 training, 710 validation and 710 test examples. A separate set of 48 paraphrased sentences was used for an indicative robustness check.

## Reported performance

On the held-out test set, SecBERT achieved 88.9% technique accuracy, 0.833 technique macro F1, 92.1% tactic accuracy and 0.897 tactic macro F1. On the separate 48-sentence paraphrase set, technique accuracy was 75.0% and tactic accuracy was 85.4%.

The paraphrase sample is small; those figures should not be interpreted as a definitive generalisation estimate.

## Limitations and risks

- The label space is restricted to 49 techniques and 11 tactics.
- The current task predicts one technique per sentence, although a sentence may describe multiple behaviours.
- The dataset split may contain sentences originating from the same source report in different subsets.
- The paraphrase evaluation is based on only 48 manually written examples.
- Performance may vary across reporting styles, threat groups, time periods and domains.
- Confidence scores are model outputs and are not guaranteed to be calibrated probabilities.

## Model availability

Trained model weights and datasets are intentionally not stored in this source-code repository because of their size and repository scope. The application requires the trained model artifacts and supporting label/configuration files to be supplied separately at the paths expected by the project.

## Author

Imane Essaber
