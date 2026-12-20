# nisq-quantum-kernel-benchmark

# Nisq quantum kernel stress test

This is a reproducible simulation benchmark that evaluates quantum kernel methods against tuned classical rbf svm's across nisq depolarizing noise, kernel calibration, finite swap test shot budgets, and qubit scaling (N = 2 to 12). 

Code and raw simulation outputs for evaluating quantum kernel SVMs (Angle, Amplitude, ZZFeatureMap, and Projected Quantum Kernels) against classical baselines under realistic gate/readout noise and finite measurement shots.

## Repo structure
- `QML_kernel_benchmark.ipynb` — Complete reproducible PennyLane & scikit-learn benchmark notebook
- `results/` — Raw multi-seed CSV outputs for Experiments 1–3
- `figures/` — High-resolution (300 DPI) manuscript figures


## Setup
```bash
pip install pennylane scikit-learn matplotlib seaborn pandas numpy

Tested with Python 3.10.
