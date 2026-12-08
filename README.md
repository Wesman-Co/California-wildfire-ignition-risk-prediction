# California Wildfire Ignition-Risk Prediction

A reproducible academic machine learning project estimating the probability of a **recorded wildfire start day somewhere in California on the next calendar day**, conditional on prior weather and season. This is a statewide proof of concept, not a geographic risk map or public safety system.

## Quick start (Google Colab)
1. Open https://colab.research.google.com/ and select **File → Upload notebook**. Upload `California_Wildfire_Risk.ipynb`.
2. Select **Runtime → Run all**. The notebook downloads the original CSV, verifies its published MD5 checksum, audits and preprocesses the data, trains and tunes models, calibrates probabilities, evaluates a chronological holdout, and saves the model and charts.
3. If Zenodo is inaccessible from Colab, download the CSV manually from https://zenodo.org/records/14712845 and upload it into the `data/` folder in Colab's Files pane using its original filename. Rerun the data-loading cell. Verify the checksum is `fb946dec18939c994ff40f1a24953ddf`.
4. Run Part 5 with different prior weather values. Run the last cells to generate `artifacts/wildfire_presentation.pptx` and `wildfire_results.zip`. Download the results ZIP using the Colab Files pane (or uncomment the `files.download` line).
5. Review the actual results and use the generated presentation rather than the supplied pre-run PowerPoint. Do not report test numbers before running the real dataset.

## Dataset and attribution
Yavas, C. E., Kadlec, C., Kim, J., & Chen, L. (2025). *California Weather and Fire Prediction Dataset (1984–2025) with Engineered Features*, v1. Zenodo. DOI: https://doi.org/10.5281/zenodo.14712845. Source integrates NOAA Climate Data Online and CAL FIRE records. Direct CSV: https://zenodo.org/records/14712845/files/CA_Weather_Fire_Dataset_1984-2025.csv?download=1. The original dataset is not redistributed here; actual row count and dates are computed on execution. Retain original attribution. Data dictionary and units appear in the notebook.

## Local execution
Python 3.11 or 3.12 recommended. From the repository root:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python train.py
python predict.py --model artifacts/wildfire_model.joblib --input examples.json
```

For a noninteractive terminal, set `MPLBACKEND=Agg` before running `train.py` (PowerShell: `$env:MPLBACKEND='Agg'`). The `train.py` script mirrors the notebook's code. `presentation.py` generates slides. `build.py` regenerates the notebook and script; not needed for ordinary use. Load only trusted joblib files; keep the scikit-learn version consistent with the training version printed in the notebook and saved in the bundle.

## Research design
- Target: binary recorded statewide wildfire-start day, not individual location or fire spread.
- Inputs: previous-day temperature/wind/rain, lagged 7-day weather, season, and extended 30/90-day rainfall and dry-day count. No same-day observed weather or fire labels enter the predictors.
- Cleaning: exact duplicates, conflicting date labels, range checks, date gaps, missingness, training-only imputation/scaling.
- Split: earliest 65% training with four expanding-window CV folds, next 15% probability calibration and threshold selection, final 20% held-out test.
- Models: prior and seasonal baselines; logistic regression and random forest, with short and extended features. Selection by cross-validation average precision; compare held-out AP, ROC-AUC, Brier, recall, precision, F1 and confusion counts.
- Threshold: maximize calibration precision subject to at least 80% recall; this is an experimental target, not an official risk level.
- Output: `artifacts/wildfire_model.joblib`, `tuning.csv`, `test_metrics.csv`, `test_predictions.csv`, `subgroups.csv`, `importance.csv`, `interpretation.txt`, `summary.json`, EDA/evaluation plots and generated PowerPoint. `wildfire_results.zip` packages these outputs.

## GitHub submission checklist
Create a new repository in your GitHub account, upload this project's files (not the outer ZIP), and commit. After running on the real source, add the output model or provide these exact training instructions, updated presentation, and optionally metrics/figures. Include the original dataset link above. Do not upload credentials or private information. This package is repository-ready but no remote repository was created on your behalf.

## Limitations and integrity
The raw source could not be downloaded in the creation environment; the notebook is designed to download it in Colab. No real-data model, accuracy, or measured findings are provided here. Synthetic smoke testing is only for code validation and is not scientific evidence. No coordinates, vegetation type, humidity, lightning, or fuel moisture are present; results are statewide, not local. Reported fire starts can be incomplete and may differ from actual ignition dates. Historical climate associations are not causal attribution. Local early warning would require georeferenced fire records (FPA-FOD), gridMET and LANDFIRE, suitable non-fire cell-day labels, spatial/temporal validation, calibration and independent operational testing. See https://doi.org/10.5281/zenodo.15652532 for an example spatial research dataset. Follow official CAL FIRE/NWS/local emergency alerts for safety decisions.
