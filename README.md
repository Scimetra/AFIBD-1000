# Scimetra African Synthetic IBD Dataset (AFIBD-1000)

Version 1.0 · [Scimetra dataset landing page](https://scimetra.co.za/insights/article/afibd-1000/) · [Zenodo](https://doi.org/10.5281/zenodo.25656007) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

AFIBD-1000 contains 1,000 fictional adult inflammatory bowel disease cases with 37 analytical fields and a synthetic identifier. The simulation draws on aggregate results from published studies in Egypt, Ethiopia, Morocco, Nigeria and South Africa. Each profile has 200 cases by design. The profiles describe simulation settings and cannot support comparisons of national disease burden.

## Start with a question

**How can one column recover all 1,000 subtype labels?** Open the [worked notebook](AFIBD-1000_leakage.ipynb) to see how an apparently harmless category in a phenotype field encodes the answer. The notebook compares two logistic regressions using the same five stratified folds.

| Inputs | Accuracy | ROC AUC |
|---|---:|---:|
| Five symptoms | 75.6% | 0.811 |
| Five symptoms plus a deliberately leaked indicator | 100.0% | 1.000 |

These scores describe a teaching exercise on simulated data. Even the five-symptom model reflects how subtype-specific symptoms were simulated. This dataset has no non-IBD controls or independent clinical validation.

## Files

| File | Contents |
|---|---|
| [Dataset](data/Scimetra_African_Synthetic_IBD_1000.csv) | 524 Crohn’s disease and 476 ulcerative colitis scenarios |
| [Codebook](data/Scimetra_African_IBD_Codebook.csv) | Definitions, coding, assumptions and missingness for all 38 columns |
| [Dataset card](data/AFIBD-1000_Zenodo_Dataset_Card.md) | Study sources, scenario design, limitations and suggested uses |

The three files in `data/` match [Zenodo v1.0](https://doi.org/10.5281/zenodo.25656007). To verify them from the repository root, run `sha256sum -c SHA256SUMS` where available. The notebook checks both CSVs automatically.

## Run the notebook

From the repository root, use a Python environment with the packages listed in `requirements.txt`.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab AFIBD-1000_leakage.ipynb
```

The included outputs were computed with Python 3.12.16, pandas 2.2.3 and scikit-learn 1.8.0. On Kaggle, attach the matching dataset and run the same notebook. The analysis requires no external network access.

## Citation and scope

Maepa, S. (2026). *Scimetra African Synthetic IBD Dataset (AFIBD-1000)* (Version 1.0) [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25656007](https://doi.org/10.5281/zenodo.25656007)

The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) covers the three Zenodo files. The simulation generator is outside this release. To report an issue, include the affected field, observed behaviour and a minimal reproducible example using this synthetic release.
