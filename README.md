# Survival Prediction from Radiomics — NSCLC-Radiomics (Lung1)

Coursework project (IMT, *IA et Santé*) on personalized medicine: predicting patient
survival from CT images and radiomics features of non-small-cell lung cancer, using
the public [NSCLC-Radiomics (Lung1)](https://www.cancerimagingarchive.net/collection/nsclc-radiomics/)
dataset from The Cancer Imaging Archive (TCIA).

## Contents

| Path | Description |
|---|---|
| `tutorial.ipynb` | Main notebook: survival analysis, radiomics extraction, Cox models, deep learning |
| `NSCLC-Radiomics/NSCLC-Radiomics-Lung1.clinical-version3-Oct-2019.csv` | Clinical data (age, stage, histology, survival time, event) |
| `radiomics_features.json` | Pre-computed pyradiomics features for every patient |
| `NSCLC-Radiomics/tensors/axial/nsclcradiomics.pt` | 2D axial slices + tumour masks (safetensors, **not tracked**) |
| `NSCLC-Radiomics/tensors/slicesGTV/nsclcradiomics.pt` | 3D CT volumes + GTV masks (safetensors, **not tracked**) |

## Data not included in this repository

The pre-processed `.pt` files (safetensors format, one tensor per patient) are ~800 MB
each and are therefore excluded via `.gitignore`.

They are shared as a single `tensors.zip` archive on Google Drive:

<https://drive.google.com/drive/folders/1MaTJhjT8jpfeqdKQeeiqP7tZ2n2Jc982>

**The first cells of `tutorial.ipynb` download and extract them automatically** with
[`gdown`](https://github.com/wkentaro/gdown) into:

```
NSCLC-Radiomics/tensors/axial/nsclcradiomics.pt       # shape (2, H, W)
NSCLC-Radiomics/tensors/slicesGTV/nsclcradiomics.pt   # shape (2, D, H, W)
```

Or manually:

```bash
pip install gdown
gdown https://drive.google.com/uc?id=12PhNDBFghgiUk-YguDSIi8sw5MzqBXa8 -O tensors.zip
unzip tensors.zip -d NSCLC-Radiomics/   # creates NSCLC-Radiomics/tensors/...
```

> **Note:** the shared archive currently only contains `tensors/axial/`. The 3D tensors
> (`tensors/slicesGTV/`, used by the *Deep Learning → 3D* section) are **missing** and must be
> obtained separately.


## Setup

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab tutorial.ipynb
```

> `pyradiomics` is optional and only needed for the radiomics extraction section.

## Notebook outline

0. **Data** — download and extract the pre-processed tensors from Google Drive.
1. **Survival data** — Kaplan-Meier estimation of the cohort.
2. **Clinical variables** — descriptive statistics, missing values.
3. **CT volumes** — 2D axial slices and 3D volumes visualization.
4. **Cox proportional hazards** — univariable (5-fold CV, c-index, log-rank test) and multivariable models.
5. **Radiomics** — feature extraction with pyradiomics and Cox models per feature class.
6. **Deep learning** — 2D/3D ResNet trained from scratch with the Cox partial likelihood.
