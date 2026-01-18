# Engel Classification Analysis

## Overview

This repository contains a Jupyter notebook for predicting surgical outcomes in epilepsy patients using **Leading Eigenvector (LEV)** analysis of virtual resection simulations. The analysis classifies patients into successful (Engel I) vs. unsuccessful (Engel II+) surgical outcomes based on the proportion of epileptogenic zone (EZ) channels in the tail of the LEV distribution.

## Method

The approach leverages neural connectivity patterns derived from interictal intracranial EEG recordings:

1. **Linear Dynamical System Modeling**: A multivariate autoregressive model is fit to interictal iEEG data to obtain a connectivity matrix (A-matrix)
2. **Virtual Resection**: EZ channels are "virtually resected" by removing their contributions from the connectivity matrix
3. **Leading Eigenvector Analysis**: The leading eigenvector (LEV) of the original and virtually resected systems are computed
4. **Difference Metric**: The change in LEV magnitude (|LEV_pre| - |LEV_post|) is calculated for each channel
5. **Tail Analysis**: The proportion of EZ channels appearing in the upper tail (α = 0.05) of this distribution serves as the predictive biomarker

## Key Findings

Using Leave-One-Out Cross-Validation (LOOCV) on 44 patients from 4 medical centers:

| Metric | Value |
|--------|-------|
| Accuracy | 70.5% |
| AUC | 0.797 |
| Sensitivity | 66.7% |
| Specificity | 73.9% |

The LEV-based prediction demonstrates **clinical invariance** - performance is robust across:
- Medical centers (CC, NIH, UPMC, JHU)
- Patient sex
- Lesional vs. non-lesional epilepsy
- Temporal vs. extra-temporal localization

## Patient Cohort

- **Engel 1 (Seizure-Free)**: 21 patients
- **Engel 2+ (Not Seizure-Free)**: 23 patients

Patients are drawn from:
- Cleveland Clinic (CC): LA*, NL* patients
- NIH: NIH* patients  
- UPMC: UPMC* patients
- Johns Hopkins (JHU): PY* patients

## Requirements

```
numpy
matplotlib
seaborn
pandas
scipy
mat73
scikit-learn
statsmodels
```

## Data Requirements

The notebook expects:
- Pre-computed eigenvector results in `eigvec_results/` folder (`.npy` files)
- Raw iEEG data in `data/{patient_id}/` folders (`.mat` files with channel names and EZ labels)
- Clinical metadata in `SR_AV_pt_tracker.xlsx`

**Note**: Patient data is not included in this repository due to privacy considerations.

## Usage

```bash
jupyter notebook notebooks/engel_classification.ipynb
```

## Notebook Structure

1. **Data Loading**: Load pre-computed LEV data and EZ channel information
2. **Visualization**: Distribution plots showing EZ enrichment in tail by Engel score
3. **Classification**: LOOCV logistic regression with ROC curves and confusion matrices
4. **Statistical Analysis**: Comprehensive statistical tests (t-test, Mann-Whitney U, effect sizes)
5. **Clinical Invariance**: Demonstration that LEV predictions are agnostic to clinical/demographic factors

## Citation

If you use this code, please cite the associated publication (details to be added).

## License

See LICENSE file for details.
