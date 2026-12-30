# Bird Species Classification

**Recognizes bird species from a photo and plays the bird’s song.**

## Approach

- **Transfer learning** with MobileNetV2 pretrained on ImageNet
- **Data augmentation:** rotation, shifts, shear, zoom, flips
- **Two-phase training:** frozen base first, then fine-tuning

## Results

- Validation accuracy: about **97%**
- Test accuracy: **100%** on a small test set of 100 images (5 per species)

A larger test set is needed to measure real-world performance.

## Tech stack

Python · TensorFlow / Keras · scikit-learn · Matplotlib

## Run it

```bash
git clone https://github.com/SaraBerrazouane/bird-classification-project.git
cd bird-classification-project
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn opencv-python pillow jupyter
jupyter notebook
```

Open `Bird Classifier Notebook.ipynb` and change the image path to your own photo.
