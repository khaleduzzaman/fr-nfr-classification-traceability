# FR/NFR Classification and FR→NFR Trace Link Discovery

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/khaleduzzaman/fr-nfr-classification-traceability/blob/main/FR_NFR_Pipeline_v2_Colab.ipynb)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3-informational)

Code and data for the paper:

> Khaleduzzaman, Z. Che Embi, and N. K. Why, "Artificial Intelligence for Requirements Engineering: Unified FR/NFR Classification and Trace Link Discovery," *JOIV: International Journal on Informatics Visualization* (under review).

The work is part of an MSc by Research at Multimedia University (MMU), Malaysia. The complete thesis materials (final pipeline, extension experiments, demo interface, results, annotation data and figures) are in the [`thesis/`](thesis/) folder. It classifies software requirements as functional (FR) or non-functional (NFR), assigns NFR subtypes, and links each FR to the NFRs that constrain it.

## What the experiments cover
- Classical machine learning and fine-tuned BERT models for FR/NFR and NFR subtype classification
- Held-out evaluation with McNemar tests, and repeated 5×2 cross-validation with Alpaydin's F-test
- Leave-one-project-out (cross-project) evaluation and cross-dataset transfer
- Ablations, calibration and efficiency measurements
- Lexical, semantic and hybrid FR→NFR trace link discovery, evaluated against manual trace matrices

## Contents
| File | Description |
|---|---|
| `FR_NFR_Pipeline_v2_Colab.ipynb` | Main experiment notebook (produces every table and figure in the paper) |
| `FR_NFR_Followup_v21_Colab.ipynb` | Follow-up run (v2.1): BERT NFR subtype classification with a longer training budget, and per-FR top-k link selection |
| `Labeled_Requirements_Dataset.csv` | D1: e-commerce requirements corpus (3,357 statements) |
| `results_v2_bundle.zip` | Results of the main run (tables as CSV, figures as PNG, `results_v2.json`) |
| `results_v21_bundle.zip` | Results of the follow-up run (tables as CSV, `results_v21.json`) |
| `LICENSE` | MIT licence for the code |

## Datasets
**D1 (included).** Columns: `Type` (FR/NFR), `Subcategory` (NFR subtype), `Requirement Text`, `Source/Module`.
The statements were written and labelled by Gemini 2.5 Pro and then reviewed by three software engineers, who checked classification accuracy, corrected incorrect labels, and removed irrelevant or ambiguous statements.

**D2 and D3 (public, downloaded by the notebook).** PROMISE_exp (969 requirements, 15 projects) and the PROMISE NFR manual FR→NFR trace matrices (10 projects), from
https://github.com/AleksandarMitrevski/se-requirements-classification (commit 1f5dc45).

## How to reproduce
1. Open `FR_NFR_Pipeline_v2_Colab.ipynb` in Google Colab (the badge above opens it).
2. Runtime → Change runtime type → **T4 GPU**.
3. Runtime → **Run all**, and upload `Labeled_Requirements_Dataset.csv` when prompted.
4. Results are saved to `results_v2_bundle.zip` (about 45–90 minutes).
5. For the follow-up results, run `FR_NFR_Followup_v21_Colab.ipynb` the same way (about 25–35 minutes).

## Citation
If you use the code or data, please cite the paper:

```bibtex
@unpublished{khaleduzzaman_frnfr,
  author = {Khaleduzzaman and Che Embi, Z. and Why, N. K.},
  title  = {Artificial Intelligence for Requirements Engineering: Unified FR/NFR Classification and Trace Link Discovery},
  note   = {Under review at JOIV: International Journal on Informatics Visualization},
  year   = {2026}
}
```

## Licence
Code: MIT (see `LICENSE`).

## Author
**Khaleduzzaman**, Multimedia University, Malaysia · [Portfolio](https://khaleduzzaman.github.io) · [GitHub](https://github.com/khaleduzzaman)
