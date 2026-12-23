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


## Method

| Step | Setting |
|---|---|
| Features | 29 engineered features (listed in `reproduce.py`); `Sensor`, `Prop` and `Air` are excluded |
| Cleaning | Non-numeric values, infinities and magnitudes above 1e20 become missing |
| Imputation | Median, fitted on training data only |
| Extra Trees | 1000 trees, unlimited depth, `sqrt` features, no bootstrap |
| Random Forest | 500 trees, depth 20, `sqrt` features, bootstrap |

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
