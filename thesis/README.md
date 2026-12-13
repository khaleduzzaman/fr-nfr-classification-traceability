# MSc Thesis: Code, Results and Annotation Data

This folder holds the material behind the MSc by Research thesis

**A Unified Framework for Software Requirement Classification and FR-NFR Traceability Linking Using Hybrid NLP and Machine Learning Techniques**
Khaleduzzaman, Master of Information Technology by Research, Multimedia University (MMU), Malaysia.
Supervisors: Dr. Zarina binti Che Embi and Dr. Ng Kok Why.

Every number reported in the thesis can be traced to a file in this folder.

## Contents

| Folder | What it holds |
|---|---|
| `notebooks/Thesis_Final_Run_v2.ipynb` | The final pipeline (Chapters 3 to 5): cleaning, self-validation, hybrid features, two-phase classification, traceability linker, cross-validation, ablation, tuning, McNemar tests, threshold sweep, PROMISE+ and cross-domain experiments. |
| `notebooks/Thesis_Extension_Run.ipynb` | Extension experiments E1 to E5: transformer and LLM baselines, hybrid variants, linking against expert trace links, corpus-shift analysis and linking against the human-judged pairs. |
| `notebooks/Thesis_UI_Demo.ipynb` | A short notebook that trains the final models and opens the Gradio research demonstration interface (thesis Section 4.11, Figure 4.2). |
| `results/final_run/` | All output files of the official run of `Thesis_Final_Run_v2.ipynb` on Google Colab (thesis Section 4.8, Appendix B). |
| `results/extension/` | All output files of the extension run (thesis Section 4.9). |
| `annotation/kits/` | The blank annotation kits and their keys: K1 Label Check (300 requirements) and K2 Trace Judgement (200 FR–NFR pairs). The instructions are also reproduced in thesis Appendix A. |
| `annotation/responses/` | The completed answers of the two annotators (thesis Sections 3.9.1 and 4.10). |
| `annotation/analysis/` | Agreement statistics (Cohen's kappa) and the linking metrics on the human-judged pairs (thesis Sections 5.6.2 and 5.11). |
| `figures/` | All 34 figures of the thesis, named by figure number (for example `figure_3_02_...` is Figure 3.2). |

## How to reproduce

1. Open `notebooks/Thesis_Final_Run_v2.ipynb` in Google Colab and run all cells. The synthetic dataset is read from `Labeled_Requirements_Dataset.csv` in the root of this repository.
2. Upload the PROMISE+ ARFF file when the notebook asks for it. PROMISE+ (Carvalho da Silva et al., 2024) is published on Zenodo under CC-BY-4.0 and is not redistributed here in its original form.
3. Every random step uses seed 42 and Word2Vec runs with a single worker, so a rerun on the same machine gives identical results. A rerun on another machine reproduced the main results within 0.02 (thesis Table 4.12).

The extension notebook needs a GPU runtime for the BERT and LLM baselines.

## Main results (official run)

| Setting | Result |
|---|---|
| Phase 1 (FR vs NFR), linear SVM, synthetic test set | weighted F1 0.9577 |
| Phase 2 (14 NFR sub-categories), Gradient Boosting | weighted F1 0.8196 (GB better than RF, McNemar p = 0.026) |
| Within PROMISE+, Phase 1 / Phase 2 | 0.8596 / 0.6620 |
| Cross-domain, synthetic to PROMISE+, Phase 1 | 0.49 to 0.55 |
| Cross-domain, combined training to held-out PROMISE+, Phase 1 | 0.8537 |
| Linker against expert links (10 PROMISE projects), MAP | 0.368 (random 0.324) |
| Linker against human-judged pairs, MAP | 0.618 (random 0.486) |
| Annotator agreement, FR/NFR | kappa 0.82 |

## Annotation data

Two annotators labelled the same samples independently. Annotator A is the author of the thesis. Annotator B is an independent IT specialist, who gave written consent for his answers to be published here as "Annotator B". The answers are published as they were returned, including the annotators' notes.

## Licence

The code and data in this folder follow the licence in the root of this repository. Files derived from PROMISE+ (`13_promise_*`) remain under its CC-BY-4.0 licence.
