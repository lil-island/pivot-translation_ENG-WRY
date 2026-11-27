# Visayan Pivot NLLB Translation Evaluation Replication Bundle

## Hardware Profile Used
- GPU: NVIDIA A100 Tensor Core GPU (High-RAM Colab Pro Runtime)

## Environment & Package Pinning
- Python 3.12+
- torch (2.11.0+cu128)
- transformers (5.0.0+)
- sentence-transformers (5.5.1)
- sacrebleu (2.6.0)
- Levenshtein (0.27.3)
- statsmodels (0.14.6)
- pingouin (0.6.1)
- scikit-posthocs (0.14.0)

## Reproducibility Guidelines
1. Ensure all library versions are set as detailed above.
2. Execute notebook code sections sequentially starting from setup block.
3. All pseudo-random initializations and seeds are hardcoded to `42` across numpy, torch, and python environments.

## Bundle Structure
- `/evaluation_plots/`: Consolidates final generated trend lines, correlation plots, and heatmaps.
- `*.csv`: Master summaries and analytical reports (including Shapiro-Wilk, Levene's, and ANCOVA models).
- `*.xlsx`: Formatted master metrics matrix workbook sheets.
- `*.json`: Extracted metric variables cache.
- `*.ipynb`: Current fully-annotated replication notebook layout.
