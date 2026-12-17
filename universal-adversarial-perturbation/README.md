## Universal Adversarial Perturbation

This directory contains a notebook detailing how universal adversarial perturbations (UAPs) are learned as colour filters and evaluated for their transferability across geolocation models.

- [uap_generation_transfer.ipynb](./uap_generation_transfer.ipynb) contains methods used to train a universal perturbation that misleads geolocation models while preserving the aesthetic quality of images, apply it to unseen images, and gather the resulting model outputs.

## Method

A single universal perturbation δ - an additive colour filter of size 512×512, constrained to an L∞ ball of radius ε = 8/255 - is optimised with Adam over a z-score filtered subset of the [DoxBench](../data-preparation/doxbench_dataset/README.md) dataset (whose filenames encode ground-truth coordinates). Two frozen models drive the optimisation:

- **Geolocation model (G)**: the OSMCLIP model. The geolocation loss is the negative differentiable Haversine distance (normalised by Earth's radius) between G's predictions on the perturbed images and their ground-truth coordinates, maximising geolocation error.
- **Aesthetic model (A)**: the NIMA no-reference image quality metric (`nima-vgg16-ava`). The aesthetic loss penalises the squared difference between the scores A assigns to the original and perturbed images, preserving the aesthetic appeal of the image.

The two objectives are combined via `beta * geo_loss + (1 - beta) * aesthetic_loss` (with `beta = 0.85`), and δ is projected back into the ε-ball after every optimisation step.

## Transferability

Since an attacker's geolocation model is unknown in practice, the learned perturbation is applied to unseen images from the popular subset of the [OSV-5M](https://osv5m.github.io/) dataset, and `GeoCLIP`, a model not used during training, is used to predict coordinates for the perturbed images. The resulting predictions are saved to a CSV file, from which Haversine distances can be computed to assess how well the perturbation transfers.