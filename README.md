# MOOSY-32: Extra Trees vs Random Forest

A minimal, seeded comparison of two tree ensembles that classify prostate cancer
(CaP, 1) against benign prostatic hyperplasia (BPH, 0) from MOOSY-32 electronic
nose features of urine samples.

> Research code only. It is not a diagnostic tool.

## Quick start

Tested with Python 3.13.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/download_data.py
python reproduce.py
```

Run `reproduce.py` from the repository root. It writes `results/metrics.csv` and
`results/test_predictions.csv`.

## Results

Fixed train/test files, 12,800 sensor-level rows each, threshold 0.5, seed 42.

| Model | Accuracy | ROC-AUC | TN | FP | FN | TP |
|---|---:|---:|---:|---:|---:|---:|
| Extra Trees | 0.4302 | 0.4090 | 3125 | 3275 | 4018 | 2382 |
| Random Forest | 0.4246 | 0.4023 | 3084 | 3316 | 4049 | 2351 |

**Both models perform below chance on the held-out file.** These results do not
support using either model to distinguish CaP from BPH in new patients, and the
small gap between them is not evidence that one is better.

Diagnostic checks (not part of `reproduce.py`):

- Extra Trees (200 trees) fits the training rows perfectly (accuracy 1.0).
- Adding the `Sensor` column did not help (test accuracy 0.43).
- Logistic regression and a small MLP on all numeric features plus `Sensor`
  also scored about 0.42 on the test file.
- The dataset repository archives a neural-network run with 0.87 test accuracy.
  This repository does not reproduce that figure, and the cause is not known.

## Method

| Step | Setting |
|---|---|
| Features | 29 engineered features (listed in `reproduce.py`); `Sensor`, `Prop` and `Air` are excluded |
| Cleaning | Non-numeric values, infinities and magnitudes above 1e20 become missing |
| Imputation | Median, fitted on training data only |
| Extra Trees | 1000 trees, unlimited depth, `sqrt` features, no bootstrap |
| Random Forest | 500 trees, depth 20, `sqrt` features, bootstrap |

## Limitations

- Each row is one sensor curve, not one patient. The study has 20 training and
  20 test patients, so 12,800 rows are far from 12,800 independent samples.
- The released files have no patient ID, so patient-level metrics and
  patient-grouped cross-validation cannot be computed from them alone. Labels
  change every 32 rows, so blocks of 640 consecutive rows are not patients.
- The patient-disjoint split is as documented by the dataset authors; it cannot
  be checked from the files.
- A random row-level split would leak patients between training and testing.

## Layout

```text
reproduce.py               training and evaluation
scripts/download_data.py   data download with checksum verification
data/                      HDF5 files (not committed)
results/metrics.csv        metrics from the run above
tests/                     loading and validation tests (synthetic data)
```

Tests: `pip install -r requirements-dev.txt && pytest`

## Data and citation

Data: <https://doi.org/10.5281/zenodo.21699350> (CC BY 4.0). The download script
fetches the authors' copy from <https://github.com/juatafe/e-Nose>.

Talens, J. B., Pelegri-Sebastia, J., Sogorb, T., and Ruiz, J. L. (2023).
Prostate cancer detection using e-nose and AI for high probability assessment.
*BMC Medical Informatics and Decision Making*, 23, 205.
<https://doi.org/10.1186/s12911-023-02312-2>

## License

Code: MIT. The dataset keeps its own license.
