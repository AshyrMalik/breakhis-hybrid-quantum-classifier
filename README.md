# BreaKHis Hybrid Quantum-CNN Notebook

This folder contains notebooks for script generation and histopathology model experiments.

## Main Notebook

- `breakhis_hybrid_resnet18_vqc_patientwise.ipynb`
  - Hybrid model: ResNet18 + 4-qubit VQC (PennyLane)
  - Dataset: BreaKHis 100X images
  - Split strategy: patient-wise (no leakage)
  - Output checkpoint: `/mnt/dataset/best_model_resnet18_quantum.pth`

## Quick Start

1. Open `breakhis_hybrid_resnet18_vqc_patientwise.ipynb`.
2. Run Cell 1 to install OpenCV.
3. Run Cell 2 to download/extract BreaKHis into `/mnt/dataset` (or verify existing data).
4. Run Cell 4 to install PennyLane dependencies.
5. Run Cell 5 to train and validate.

## What to Expect

- Console prints for:
  - total image count
  - patient-wise train/validation split counts
  - class counts and class weights
  - epoch-wise train/validation accuracy
- Best model is saved whenever validation accuracy improves.

## Notes

- Validation transform is deterministic (no augmentation), which gives more reliable metrics.
- Class weights are computed from **training labels only**.
- Patient IDs are parsed from filename split (`parts[2]`) to avoid dropping numeric-only IDs.
