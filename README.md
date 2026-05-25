# Diffusion Transformers vs U-Net on CIFAR-10

Diffusion Transformers vs U-Net on CIFAR-10 is a Generative AI experiment that compares SiT+REG diffusion transformers against a U-Net baseline on a CIFAR-10 subset. The notebook trains and evaluates image generators, measures sample quality and diversity, and summarizes the trade-offs between model quality and generation speed.

## What this project does

1. Loads a CIFAR-10-based two-class dataset.
2. Trains diffusion models under a controlled configuration.
3. Compares SiT+REG variants against a U-Net baseline.
4. Computes evaluation metrics such as FID, Inception Score, and diversity summaries.
5. Saves plots, checkpoints, and a final evaluation report.


## Requirements

The notebook uses Python 3.10+ and these packages:

- torch
- torchvision
- timm
- torchmetrics
- torch-fidelity
- numpy
- matplotlib
- pandas
- seaborn
- tqdm

A GPU is strongly recommended for training and evaluation.

## Setup

1. Create or activate a Python environment.
2. Install the dependencies listed above.
3. If you want to use a local dataset copy, keep CIFAR-10 under `data/cifar-10-batches-py/`.
4. If you do not have the local copy, the notebook can also download CIFAR-10 through torchvision when it runs.

## How to run

1. Open `main.ipynb`.
2. Run the cells from top to bottom.
3. The first cells install missing packages and configure the runtime.
4. The data cells prepare the CIFAR-10 subset and dataloaders.
5. The model cells train the diffusion models, evaluate them, and save comparison plots.
6. The final analysis cells generate the report summary and export metrics.

If you are running in Colab, the notebook also supports saving checkpoints to Drive; locally it writes to a project folder beside the notebook.

## Important notes

- Do not commit raw CIFAR-10 data, training checkpoints, or generated samples.
- The code is designed as an experiment notebook, so generated outputs should stay local.
- Keep the repo focused on the notebook, configuration, and lightweight result files.
