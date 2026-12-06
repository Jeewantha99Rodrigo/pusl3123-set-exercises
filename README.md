# PUSL3123 - AI and ML (Assessment 01)
PyTorch notebooks for Exercises 1 to 4 on CIFAR-10, with saved result files and plots.

## Files and Folders
- `Exercise1.ipynb` — 3-layer MLP on CIFAR-10
- `Exercise2.ipynb` — 3-layer CNN on CIFAR-10 and comparison with the MLP
- `Exercise3.ipynb` — Dropout and data augmentation experiments (seeds 42, 43, 44)
- `Exercise4.ipynb` — CNN width and depth experiments (6 setups)
- `results/` — Saved `.json` and `.csv` outputs
- `figures/` — Saved plots and confusion matrices
- `requirements.txt` — Python packages needed to run the notebooks
- `data/` — CIFAR-10 dataset folder (`./data` by default, or via `CIFAR_DATA_DIR`)

## Dataset Split
Uses `torchvision.datasets.CIFAR10` (32x32 RGB images, 10 classes: 50,000 train and 10,000 test). The 50,000 training images are split into 45,000 training and 5,000 validation images (stratified split, seed 42), with the 10,000 test set kept separate.

## How to Run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Exercise1.ipynb
jupyter nbconvert --to notebook --execute --inplace Exercise2.ipynb
jupyter nbconvert --to notebook --execute --inplace Exercise3.ipynb
jupyter nbconvert --to notebook --execute --inplace Exercise4.ipynb