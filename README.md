MIW Project 4 (Part 1) — Neural network regression from scratch

This repo contains a NumPy implementation of a feed-forward neural network for 1D regression on `dane*.txt` datasets.

What is included
- `MIW_project4_part1.ipynb`: full training + plotting + report generation
- `data/`: input datasets (`dane1.txt` ... `dane10.txt`)
- `report/MIW_project4_part1_report.pdf`: combined report (one page per dataset)
- `report/summary.json`: final metrics per dataset

Method
- model: MLP (implemented from scratch)
- optimization: Adam (implemented from scratch)
- loss: MSE + L2 regularization
- data utilities: `sklearn` (`train_test_split`, `StandardScaler`, metrics)
- plotting/report: `matplotlib`
- used activations across files: `tanh`, `elu`, `leaky_relu`, `sigmoid`, `silu`, `softplus`, `mish`, `relu`

Assignment alignment
- no TensorFlow / Keras / PyTorch
- per-file configuration for activation, initialization, learning rate, regularization
- report includes for each dataset:
  - MSE vs Epoch
  - R² vs Epoch
  - Real vs Predicted
  - epochs, neurons, parameter count
  - final train/validation scores

Quick run
```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy scikit-learn matplotlib jupyter
jupyter notebook MIW_project4_part1.ipynb
```

Current result snapshot (from `report/summary.json`)
- datasets: 10
- avg validation R²: 0.9062
- best validation R²: 0.9992 (`dane2.txt`)
- all runs use at least 1000 epochs

Report preview

![Report page 1](docs/images/report_page_1.png)

![Report page 2](docs/images/report_page_2.png)
