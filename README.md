# DeepLearningBasedOnPhysics

Notebooks from the course *Aprendizaje Profundo Basado en la Física*
(Physics-Based Deep Learning): guided exercises in PyTorch on
physics-informed and probabilistic machine learning.

## Topics

- Python and machine learning fundamentals with PyTorch
- Automatic differentiation and inverse problems
- Physics-informed neural networks (PINNs)
- Differentiable physics
- Probabilistic models
- Simulation-based inference (SBI)
- Normalizing flows and GANs, including a GAN for the Ising model

## Contents

Weekly guides, in order:

1. `Guia_Semana_01_Fundamentos_Python_y_ML.ipynb`: Python and ML fundamentals
2. `Guia_Semana_02_Deep_Learning_Autograd.ipynb`: deep learning and autograd
3. `Guia_Semana_03_PINNs.ipynb`: physics-informed neural networks
4. `Guia_Semana_04_Fisica_Diferenciable.ipynb`: differentiable physics
5. `Guia_Semana_05_Modelos_Probabilisticos.ipynb`: probabilistic models
6. `Guia_Semana_06_SBI.ipynb`: simulation-based inference

Additional exercises: `Ejercicio19_P1.ipynb`, `Problema3_P3.ipynb`,
`Ising.ipynb`, `Ising_GAN.ipynb`, `MAF.ipynb` (masked autoregressive flows).

Datasets needed by the exercises are in `data/`. Notebooks are written in
Spanish.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Conventions

Notebooks are committed without outputs, which keeps diffs small. A
pre-commit hook (`nbstripout`) enforces this:

```bash
pre-commit install
pre-commit run -a
```

Trained weights, training logs and rendered outputs are not tracked; they
are regenerated locally.
