# Bird Classification Project

Deep learning project for identifying bird species from images and matching their sounds.

## Overview

This project classifies bird species from photographs using a deep learning model, then links each predicted species to its recorded call. The full workflow is in a single Jupyter notebook.

## Repository structure

```
bird-classification-project/
├── bird_data/                      # Bird image dataset
├── birds_sounds/                   # Bird sound recordings
├── Bird Classifier Notebook.ipynb  # Full pipeline: data, training, evaluation, sound matching
└── README.md
```

## Getting started

1. Clone the repository:

```bash
git clone https://github.com/SaraBerrazouane/bird-classification-project.git
cd bird-classification-project
```

2. Install Jupyter if you do not have it:

```bash
pip install notebook
```

3. Open the notebook:

```bash
jupyter notebook "Bird Classifier Notebook.ipynb"
```

4. Run the cells from top to bottom. Install any package that an import cell reports as missing.

## Usage

The notebook loads the images in `bird_data/`, trains and evaluates the classifier, and uses the predicted species to retrieve the matching recording from `birds_sounds/`.

## Author

Sara Berrazouane
[GitHub](https://github.com/SaraBerrazouane)
