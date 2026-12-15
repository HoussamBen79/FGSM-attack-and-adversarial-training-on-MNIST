# Fooling a Neural Network with Tiny Noise

**FGSM attack and adversarial training defense on MNIST.** Mini-project for the AI Security module.

Authors: Benikhlef Houssam Eddine, Boulfoul Anis

## What it does
1. Trains a small CNN on MNIST (98.4% clean accuracy).
2. Attacks it with **FGSM** (Fast Gradient Sign Method, Goodfellow et al., 2015): `x_adv = clamp(x + ε · sign(∇x L), 0, 1)`.
3. Defends it with **FGSM adversarial training** (50% clean + 50% adversarial images, ε = 0.2).
4. Tests the defense against a stronger attack, **PGD-10** (Madry et al., 2018).

## Results

| ε | Standard model | Adversarially trained |
|---|---|---|
| 0 (clean) | 98.39% | 98.14% |
| 0.10 | 80.26% | 94.55% |
| 0.20 | 25.94% | 87.23% |
| 0.30 | 2.15% | 68.15% |

PGD-10 against the defended model (first 2,000 test images):

| ε | FGSM | PGD-10 |
|---|---|---|
| 0.10 | 92.60% | 80.85% |
| 0.20 | 84.25% | 10.15% |
| 0.30 | 64.05% | 0.15% |

FGSM training protects mainly against FGSM: PGD still breaks the model (false robustness).

![Accuracy vs epsilon](figures/eps_curve.png)
![Adversarial examples](figures/adversarial_examples.png)

## Run it
Open `fgsm_mnist.ipynb` in Google Colab (File → Upload notebook), then Runtime → Run all.
Requirements: PyTorch, torchvision, matplotlib. It takes a few minutes on CPU.

## Slides
`presentation.html`: open it in a browser. Arrow keys to navigate, F for full screen, N for speaker notes.
