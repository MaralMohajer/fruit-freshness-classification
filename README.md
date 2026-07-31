# Fruit Freshness Classification

A binary image-classification project for distinguishing fresh and spoiled fruit. The project uses an ImageNet-pretrained MobileNetV2 network to extract visual features, then compares an Extreme Learning Machine (ELM) with a multilayer perceptron (MLP) in terms of classification performance and training time.

## Project overview

The workflow:

1. loads the balanced FRUIT-16K image dataset;
2. derives `fresh` and `spoiled` labels from the class folders;
3. creates an 80/20 stratified training-validation split;
4. builds an image-loading pipeline with `tf.data`;
5. resizes images to 224 × 224 pixels;
6. extracts 1,280-dimensional features with MobileNetV2 and global average pooling;
7. evaluates ELM activation functions and hidden-layer sizes;
8. compares the selected ELM configuration with an MLP classifier.

## Dataset

This project uses the [Spoiled and Fresh Fruit Inspection Dataset](https://data.mendeley.com/datasets/6ps7gtp2wg/1), also known as FRUIT-16K. It was published by Cesar Giovany Pachon Suescun, Javier Orlando Pinzón Arenas, and Robinson Jiménez-Moreno in 2020.

- DOI: [10.17632/6ps7gtp2wg.1](https://doi.org/10.17632/6ps7gtp2wg.1)
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Images: 16,000
- Fresh images: 8,000
- Spoiled images: 8,000
- Fruit types: banana, lemon, lulo, mango, orange, strawberry, tamarillo, and tomato
- Images per fruit type: 2,000, evenly split between fresh and spoiled samples

The original dataset varies backgrounds, fruit rotations, capture distances, and lighting conditions. See [`data/README.md`](data/README.md) for archive and reproducibility details.

## Model architecture

MobileNetV2 is loaded without its ImageNet classification head and its weights are frozen. Global average pooling converts the convolutional feature maps into a 1,280-value vector for each image. These fixed feature vectors are used to train:

- an ELM classifier from the `hpelm` package;
- an `MLPClassifier` with hidden layers of 256 and 128 neurons.

## Recorded results

### Model comparison run

| Model | Validation accuracy | Training time |
|---|---:|---:|
| ELM | 80.53% | 4.22 s |
| MLP | 62.16% | 38.46 s |

The saved notebook output reports approximately 81% precision, recall, and F1 for the ELM on a balanced 3,200-image validation set. The accompanying academic report records a separate run with approximately 79% ELM accuracy versus 67% MLP accuracy and training times of 4.4 seconds versus 67 seconds.

### ELM hyperparameter experiment

With a sigmoid activation, validation accuracy increased as the number of hidden neurons grew:

| Hidden neurons | Validation accuracy |
|---:|---:|
| 100 | 72.69% |
| 300 | 76.44% |
| 500 | 80.31% |
| 800 | 81.09% |
| 1,000 | 81.37% |
| 1,200 | 81.81% |

The report selects 800 hidden neurons as a practical accuracy-complexity trade-off. Because ELM initialization is stochastic, exact values and timings can vary between runs and hardware.

## Academic report

The accompanying 31-page academic report explains the ELM and MLP implementations, TensorFlow data pipeline, MobileNetV2 feature extraction, hyperparameter experiments, confusion matrices, evaluation, and conclusions.

[Read the full academic report (PDF)](reports/fruit_freshness_report.pdf)

The report was prepared by Maral Mohajer for the Artificial Intelligence and Workshop course at Amirkabir University of Technology in December 2025.

## Repository structure

```text
.
|-- data/
|   `-- README.md
|-- notebooks/
|   |-- fruit_freshness_classification.ipynb
|   `-- archive/
|       `-- elm_phase1.ipynb
|-- reports/
|   |-- fruit_freshness_report.pdf
|   `-- README.md
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Installation

Python 3.10 or 3.11 is recommended. TensorFlow compatibility depends on the operating system and Python version.

```bash
git clone https://github.com/MaralMohajer/fruit-freshness-classification.git
cd fruit-freshness-classification
python -m venv .venv
pip install -r requirements.txt
```

## Usage

Start Jupyter from the repository root and open the main notebook:

```bash
jupyter notebook notebooks/fruit_freshness_classification.ipynb
```

The notebook looks for a local archive at `data/FRUIT-16K.zip`. If it is absent, the archive is downloaded from the official Mendeley Data storage URL. The dataset is extracted outside version control before feature extraction begins.

Google Colab is recommended when a GPU is available, although the ELM and MLP classifiers themselves are trained on the extracted feature vectors.

