# Bird Species Classification and Sound Matching

A deep learning project that identifies bird species from photographs and retrieves their corresponding bird calls.

## Overview

This project combines image classification with audio retrieval to provide a simple bird identification workflow.

A **MobileNetV2** model, pretrained on ImageNet and fine-tuned for bird classification, predicts the species from an input image. The predicted species is then used to retrieve its corresponding sound recording and display additional information about the bird.

The complete implementation is provided in a Jupyter notebook.

## Key Features

- **Image classification:** Identify bird species using a fine-tuned MobileNetV2 model.
- **Transfer learning:** Use ImageNet-pretrained weights with a custom classification head.
- **Data augmentation:** Apply image transformations during training.
- **Model evaluation:** Evaluate predictions using accuracy, a classification report, and a confusion matrix.
- **Bird information:** Display details such as habitat, lifespan, colors, diet, size, and behavior.
- **Sound matching:** Retrieve and play the recording associated with the predicted species.

## Model and Dataset

| Component | Details |
|---|---|
| Architecture | MobileNetV2 |
| Pretrained weights | ImageNet |
| Input size | 224 × 224 |
| Number of classes | 20 |
| Training images | 3,208 |
| Validation images | 100 |
| Test images | 100 |
| Optimizer | Adam |
| Loss function | Categorical cross-entropy |

Training consists of an initial training stage followed by fine-tuning of the pretrained model.

The notebook reports **100% test accuracy** on the available 100-image test split. Each species has only five test images, so this result should be interpreted in the context of the dataset size.

## Workflow

1. Load and preprocess the bird image dataset.
2. Apply data augmentation to the training images.
3. Build a classification model using MobileNetV2.
4. Train the classification head and fine-tune the model.
5. Evaluate the model on the test dataset.
6. Predict the species from a new photograph.
7. Display bird information and retrieve its corresponding audio recording.

## Repository Structure

```text
bird-classification-project/
├── bird_data/
│   ├── train/
│   ├── valid/
│   └── test/
├── birds_sounds/
├── Bird Classifier Notebook.ipynb
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SaraBerrazouane/bird-classification-project.git
cd bird-classification-project
```

### 2. Install dependencies

```bash
pip install notebook tensorflow numpy pandas matplotlib scikit-learn librosa
```

### 3. Launch the notebook

```bash
jupyter notebook "Bird Classifier Notebook.ipynb"
```

### 4. Run the workflow

Execute the notebook cells in order to preprocess the images, train and evaluate the model, and test bird identification with sound retrieval.

## Technologies

- Python
- TensorFlow / Keras
- MobileNetV2
- Transfer Learning
- NumPy and Pandas
- Scikit-learn
- Matplotlib
- Librosa
- Jupyter Notebook

## Author

**Sara Berrazouane**

[GitHub Profile](https://github.com/SaraBerrazouane)
