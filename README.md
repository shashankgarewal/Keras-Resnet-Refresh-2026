# Keras Refresh + CNN & ResNet Foundations (CIFAR-10)

This repository contains my hands-on refresh of TensorFlow/Keras using the CIFAR-10 dataset.
It is part of my 2026 deep learning re-entry and portfolio rebuild.

The work progresses from a basic neural network baseline, to CNN modeling with the Sequential API, and finally to studying the core ResNet mechanism (residual/skip connections) using Functional and subclassed model APIs.

---

## Notebooks

- **01 — Basic NN Baseline (CIFAR-10)**
  - Simple feedforward model to refresh core Keras workflow

- **02 — CNN Refresh (Sequential API)**
  - Convolutional model built using both list-based and `model.add()` styles

- **03 — ResNet Foundations**
  - Study of residual connections and advanced model construction with:
    - Functional API
    - `tf.keras.Model` subclassing

---

## Dataset

All notebooks use the **CIFAR-10** image classification dataset.

---

## Tools

- Python
- TensorFlow / Keras
- Google Colab

---

## Next Step

Extend residual blocks into a deeper ResNet-style architecture and compare performance against a plain CNN, similar to implementation in ResNet paper.
