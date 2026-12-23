# Guide de démonstration — Classification de phrases CTI

## 1. Objectif

Ce guide présente, à titre pédagogique, le fonctionnement d'un système qui classe des phrases issues de rapports de Threat Intelligence selon les techniques et tactiques MITRE ATT&CK.

**Important :** ce dépôt documente les modèles et les expérimentations. Il ne contient pas d'application exécutable, de poids de modèles ni de jeu de données à télécharger. Les étapes ci-dessous décrivent le processus de classification ; elles ne constituent pas un tutoriel d'installation ou d'exécution.

## 2. Exemple de phrase CTI

Phrase illustrative :

> The malware extracts credentials from LSASS memory.

Cette phrase décrit un comportement associé à la technique **T1003.001 — LSASS Memory**, dans la tactique **Credential Access**, selon MITRE ATT&CK.

Cet exemple sert à illustrer le type de correspondance recherché. Une prédiction automatique doit toujours être vérifiée dans son contexte.

## 3. Étapes du processus de classification

### Étape 1 — Préparation du texte

La phrase CTI est nettoyée et préparée avant son traitement. Les opérations exactes dépendent de l'approche utilisée et de sa configuration.

### Étape 2 — Représentation du texte

Les modèles classiques utilisent une représentation numérique TF-IDF, qui pondère les termes selon leur fréquence dans les textes.

BERT-base et SecBERT utilisent leur tokenizer pour transformer le texte en tokens et identifiants compréhensibles par le modèle Transformer.

### Étape 3 — Prédiction de la technique

Le modèle analyse la représentation de la phrase et produit un score pour les classes de techniques ATT&CK apprises pendant l'entraînement. La classe ayant le score le plus élevé peut être proposée comme prédiction principale.

### Étape 4 — Association à une tactique

La technique prédite peut être associée à sa tactique correspondante à partir de la taxonomie MITRE ATT&CK.

### Étape 5 — Validation par l'analyste

L'analyste examine la phrase originale, son contexte et la prédiction. Il vérifie que le comportement décrit correspond réellement à la technique proposée avant de retenir cette classification.

## 4. Comprendre les scores

Un score de sortie indique le degré de préférence du modèle pour une classe par rapport aux autres classes considérées. Il ne constitue pas automatiquement une probabilité calibrée et ne doit pas être interprété comme une preuve.

Une phrase courte, ambiguë ou sortie du domaine couvert par les données d'entraînement peut conduire à une prédiction incorrecte.

## 5. Comparer les approches

Les quatre approches documentées dans ce projet sont :

- **TF-IDF + Logistic Regression** : modèle classique rapide, fondé sur les fréquences de termes.
- **TF-IDF + Linear SVM** : modèle classique qui sépare les classes à l'aide d'hyperplans.
- **BERT-base** : Transformer pré-entraîné généraliste, adapté à la tâche par fine-tuning.
- **SecBERT** : modèle de la famille BERT pré-entraîné sur des textes liés à la cybersécurité, puis adapté à la classification étudiée.

Pour comparer les résultats, il est utile d'examiner l'accuracy, le macro F1-score et la matrice de confusion. Le macro F1-score donne le même poids à chaque classe et aide à observer les performances lorsque les classes sont déséquilibrées.

Les résultats expérimentaux détaillés sont présentés dans [MODEL_COMPARISON.md](MODEL_COMPARISON.md), et le fonctionnement des architectures dans [MODEL_ARCHITECTURES.md](MODEL_ARCHITECTURES.md).

## 6. Limites à garder à l'esprit

- Le modèle ne reconnaît que les classes représentées dans son apprentissage.
- Une phrase peut contenir plusieurs comportements, alors que le protocole étudié peut ne produire qu'une seule classe.
- Les performances mesurées dépendent du jeu de données, de sa répartition et du protocole expérimental.
- Une prédiction ne remplace ni l'analyse CTI ni la validation d'un analyste.

## 7. Documentation du projet

Ce dépôt est consacré à la documentation des architectures, à la comparaison expérimentale et à l'interprétation des résultats. Il ne fournit pas le code source de l'application, les poids entraînés ou les données utilisées dans les expérimentations.
