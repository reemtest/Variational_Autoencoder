# Variational Autoencoder (VAE) on MNIST

This repository contains the implementation of a **Variational Autoencoder (VAE)** 

## Project Overview

The goal of this project is to implement and evaluate a Variational Autoencoder capable of learning a compact latent representation of handwritten digits from the MNIST dataset and generating new realistic digit images.

Unlike a standard autoencoder, a VAE learns a probability distribution in the latent space, allowing it to generate new samples by drawing latent vectors from a Gaussian distribution.

---

## Objectives

- Implement a complete Variational Autoencoder from scratch in **PyTorch**
- Train the model on the MNIST handwritten digit dataset
- Explore the effect of different latent space dimensions
- Investigate the impact of different β (beta) values in a β-VAE
- Evaluate reconstruction quality and generative capability
- Visualize latent representations and interpolations

---

## Dataset

**MNIST**

- 60,000 training images
- 10,000 test images
- Image size: 28 × 28 grayscale
- Pixel values normalized to [0,1]

---

## Model Architecture

### Encoder

The encoder consists of fully connected layers that transform the input image into two latent vectors:

- Mean (μ)
- Log Variance (log σ²)

These parameters define the Gaussian distribution representing the latent space.

### Reparameterization Trick

Instead of directly sampling from the learned distribution, the model applies the reparameterization trick:

\[
z = \mu + \sigma \times \epsilon,\qquad
\epsilon \sim \mathcal{N}(0,I)
\]

This allows gradients to flow during backpropagation.

### Decoder

The decoder reconstructs the image from the sampled latent vector using fully connected layers ending with a Sigmoid activation.

---

## Loss Function

The VAE is trained using two loss components:

### Reconstruction Loss

Binary Cross Entropy (BCE)

Measures how accurately the reconstructed image matches the original image.

### KL Divergence

Encourages the latent distribution to remain close to a standard normal distribution.

Overall loss:

\[
Loss = Reconstruction + \beta \times KL
\]

where β controls the balance between reconstruction quality and latent regularization.

---

## Experiments

The following experiments were performed:

### 1. Latent Dimension Comparison

Models were trained using latent dimensions:

- 2
- 8
- 32

Their reconstruction quality, generated samples, and interpolation smoothness were compared.

### 2. β-VAE Comparison

Different β values were evaluated:

- β = 0.5
- β = 1.0
- β = 4.0

to study the trade-off between reconstruction accuracy and latent disentanglement.

---

## Training Configuration

- Framework: PyTorch
- Optimizer: Adam
- Learning Rate: 1e-3
- Batch Size: 128
- Epochs: 30
- Reconstruction Loss: Binary Cross Entropy (BCE)

---

## Evaluation

The trained models were evaluated using:

- Training and validation loss curves
- Reconstruction examples
- Generated digit samples
- Latent space interpolation
- Latent manifold visualization (2D latent space)
- Test reconstruction loss

---


## Results

The experiments demonstrate how latent dimensionality and the β parameter affect:

- Reconstruction accuracy
- Image generation quality
- Smoothness of latent interpolation
- Structure of the learned latent space

Lower β values generally improve reconstruction quality, while higher β values encourage a more regularized and interpretable latent representation.

-

## License

This repository is intended for educational purposes.
