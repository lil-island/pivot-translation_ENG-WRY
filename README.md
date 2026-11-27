# NLLB-200 Cascade Evaluation Workspace

This project evaluates direct and cascaded machine translation paths using fine-tuned and zero-shot baseline NLLB-200 models from English (EN) to Waray (WAR) utilizing intermediate pivot languages Cebuano (CEB), Hiligaynon (HIL), and Tagalog (TGL).

## ▄ Hardware Environment
- **GPU**: NVIDIA A100-SXM4-40GB (Google Colab High-RAM runtime)

## ⚒ℹ Reproducibility and Dependencies
To ensure exact reproduction of the evaluation metrics, verify that the following pinned package versions are used:
- `torch==2.14.1+cu130`
- `transformers==5.22.1`
- `sacrebleu==Not Found`
- `bert-score==Not Found`

Random seeds have been programmatically pinned to `42`.

## ☕ Execution & Run Order
1. **Setup**: Run setup cells to mount Google Drive and install necessary requirements (`sacrebleu`, `bert-score`).
2. **Load Datasets**: Ensure split-data files exist on your Drive workspace paths before execution.
3. **Evaluation (Fine-Tuned Cascades & Baselines)**: Execute the evaluation steps sequentially (Cebuano Path, Hiligaynon Path, Tagalog Path, Direct Path).
4. **Baseline NLLB Zero-Shot Generation**: Initialize NLLB-200 base distilled weights and compute zero-shot translations.
5. **Metric Calculation & Visualization**: Generate and plot metrics (BLEU, chrF, chrF++, BERTscore).
6. **Exportation**: Save final matrices, charts, and formatted tables to the configured Drive directories.
