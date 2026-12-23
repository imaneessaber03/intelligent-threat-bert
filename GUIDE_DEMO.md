# Demo guide

## 1. Environment

Use Python 3.10 or newer. Create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

## 2. Model and data artifacts

The repository intentionally excludes trained weights, local datasets and experiment outputs. Before running the application, place the required artifacts in the local directories expected by the source code:

- `models/` — trained model files and tokenizer/configuration artifacts.
- `data/processed/` — label mapping files required by inference.

These local artifacts are not tracked by Git.

## 3. Launch the application

From the repository root:

```bash
streamlit run app/app.py
```

## 4. Interpretation

The application produces model predictions, not verified incident findings. Review each result against the original CTI context and consult the relevant MITRE ATT&CK technique page before using it in an investigation.

## 5. Training workflow

The training scripts in `src/` document the experimental workflow. Training requires the public dataset to be obtained separately and placed in the expected local data directory. Model training is computationally intensive; a compatible GPU is recommended for Transformer fine-tuning.
