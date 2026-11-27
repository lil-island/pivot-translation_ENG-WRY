# Robust Cascade Translation for Low-Resource Visayan Languages

## Hardware Specifications Used
- **Accelerator:** NVIDIA A100 Tensor Core GPU (40GB VRAM)
- **Execution Environment:** Google Colab Pro / Pro+

## Python & Package Pinning
- `torch==2.5.1`
- `transformers==5.0.0`
- `scikit-learn==1.6.1`
- `datasets==4.0.0`
- `sacrebleu==2.6.0`
- `fasttext==0.9.3`
- `accelerate==1.13.0`

## Run Order Workflow
1. **Environment Setup (Section 1):** Mount Google Drive, install required packages, and load dependencies.
2. **Data Splitting (Section 2):** Run the parallel corpus splitting script on raw source corpora (not included in this package due to size/licensing restriction).
3. **Training Callbacks (Section 3):** Compile the training architecture and automated Drive zip checkpoints.
4. **Execution (Section 4):** Sequentially train the 7 translation pathways with fixed random seeds for perfect reproducibility.

## Contact & Thesis Information
- **Project:** MS Thesis Pipeline for Pivot-Language Machine Translation.
