# AE & VAE — Deep Learning Implementation

## Project Description

This project focuses on the implementation and experimental evaluation of Autoencoders (AE), Denoising Autoencoders (DAE), Variational Autoencoders (VAE), and β-VAE using Python and PyTorch.

The experiments explore latent space representations, image reconstruction, noise removal, probabilistic modeling, and anomaly detection using the MNIST dataset.

## Objectives

- Implement and evaluate Autoencoders (AE).
- Compare PCA and Autoencoder representations.
- Study Denoising Autoencoders with Gaussian and masking noise.
- Implement Variational Autoencoders (VAE).
- Analyze the importance-weighted autoencoder (IWAE) bounds.
- Study the effect of β on the latent representation and posterior collapse.
- Explore anomaly detection using reconstruction errors.

## Technologies Used

- Python
- PyTorch
- NumPy
- Matplotlib
- SciPy
- Torchvision
- Jupyter Notebook

## Project Structure

```text
AE_VAE_Implementation/
│
├── AE_VAE_Implementation.ipynb
├── devoir_ae_vae.py
├── resultats/
│   ├── figures
│   └── experimental_results
│
└── README.md
```

## Dataset

**MNIST** — handwritten digit images.

The dataset is used to train and evaluate the different autoencoder architectures.

## Experiments

1. Reparameterization Trick vs. Score Function Estimator.
2. Importance Weighted Autoencoder (IWAE).
3. Autoencoder and PCA comparison.
4. Denoising Autoencoder.
5. Variational Autoencoder.
6. β-VAE and Posterior Collapse.
7. Anomaly Detection.

## How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install numpy matplotlib scipy torch torchvision
```

3. Open the notebook using Jupyter:

```bash
jupyter notebook AE_VAE_Implementation.ipynb
```

4. Execute the notebook cells sequentially.

## Author

**Outmani Fouzia**

Master Intelligence Artificielle et Applications (IAA)

Academic Year: 2026–2027
