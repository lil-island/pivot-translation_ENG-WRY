# Pivot NLLB Translation Evaluation Pipeline

## Hardware Used
- **GPU:** NVIDIA A100 Tensor Core GPU (Colab High-RAM Runtime)

## Repository & Environment Configuration
To reproduce our results, we pin the following core dependency versions:
- `torch==2.11.0` (or matching CUDA 12.8 runtime build)
- `transformers==4.39.3`
- `sacrebleu==2.6.0`
- `bert-score==0.3.13`

## Executable Execution Order
1. **Setup & Initialization:** Run the Setup cells to mount Google Drive and install fixed library dependencies.
2. **Directory & Parameter Assignment:** Load target results-3 directories, mapping files, and base directories.
3. **Evaluation Loop Execution:** Run step-by-step pivots (Cebuano, Hiligaynon, Tagalog) and Direct translator evaluations.
4. **Matrix Metrics Summary:** Compute and consolidate comparative BLEU, chrF, chrF++, and BERTScore metrics.
5. **Visualization & Report Export:** Generate comparison dashboards, styled qualitative workbooks, and ready-to-publish LaTeX formatted structures.

## Contents of this Archive
- `pivot_translation_evaluation.ipynb` : Cleaned workspace notebook.
- `results_summary/` : Contains all generated validation matrices, styled comparative HTML sheets, evaluation plots, and LaTeX tables.
