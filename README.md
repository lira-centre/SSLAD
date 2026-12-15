# SSLAD: Self-Supervised Representation Learning for Adversarial Attack Detection

## Overview

SSLAD is a self-supervised representation learning framework designed to detect adversarial attacks on images. The framework integrates pixel-level representation learning, prototype-wise contrastive estimation and instance-wise contrastive learning to improve generalisation across unseen datasets and adversarial conditions.

The proposed parallel axial-attention ResNet (PAA-ResNet) provides an efficient backbone for learning discriminative visual representations.

## Datasets

The experiments reported in the paper use the following datasets:

- [ImageNet](https://www.image-net.org/) – training and validation.
- ImageNet-R – evaluation under distribution shifts.
- [CIFAR-10 and CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html) – evaluation and cross-domain experiments.
- [Microsoft COCO](https://cocodataset.org/) – evaluation on diverse visual scenes.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/lira-centre/SSLAD.git
cd SSLAD
```

### 2. Set up the environment

The repository provides a Conda environment configuration:

```bash
conda env create -f environment.yml
conda activate SSLAD
```

The original environment uses Python 3.6, PyTorch 1.2 and CUDA 10.0. A compatible legacy environment or dependency adaptation may be required.

### 3. Prepare the datasets

Download the relevant image datasets and organise training, validation and testing samples according to the experimental protocol described in the paper.

### 4. Explore the model implementation

- `PAA-ResNet.py`: parallel axial-attention backbone.
- `trainer.py`: training framework.
- `ssl/loss/`: contrastive learning objectives.
- `transforms.py`: data transformation utilities.

The repository currently provides research implementation components. Reproducing the complete training pipeline requires adapting the dataset configuration, imports and training entry point.

## Expected Outputs

- Self-supervised visual feature representations.
- Prototype-based semantic representations.
- Adversarial attack detection performance.
- Cross-dataset generalisation results.

## Paper

Li, Y., Angelov, P., and Suri, N. Self-Supervised Representation Learning for Adversarial Attack Detection. European Conference on Computer Vision (ECCV), 2024.

https://arxiv.org/abs/2407.04382

## Acknowledgements

This work is supported by ELSA – European Lighthouse on Secure and Safe AI funded by the European Union under grant agreement No. 101070617.
