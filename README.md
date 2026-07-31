# Handwritten Digit Recognizer

A feedforward neural network trained on the MNIST dataset to classify handwritten digits (0–9), reaching ~97.5% test accuracy. Includes a full preprocessing, training, and evaluation pipeline, plus an inference step for testing the model on custom digit images.

## Overview

- **Architecture:** Fully connected (dense) neural network with no convolutional layers
  - Flatten → Dense(256, ReLU) → Dense(128, ReLU) → Dense(64, ReLU) → Dense(10, softmax)
- **Dataset:** [MNIST](https://keras.io/api/datasets/mnist/) (60,000 training images, 10,000 test images)
- **Framework:** TensorFlow / Keras
- **Test accuracy:** ~97.5%

## Why a dense network instead of a CNN?

This project intentionally uses a simple dense architecture rather than a CNN. It's a lighter-weight baseline that still performs well on MNIST, and a good way to demonstrate the fundamentals before reaching for convolutional layers. A CNN would likely push accuracy higher and that is a natural next step.

## Setup

**1. Clone the repository**
```bash
git clone https://github.com/Vrukshav-Viswanath/Handwritten-Digit-Recognizer.git
cd Handwritten-Digit-Recognizer
```

**2. (Optional but recommended) Create a virtual environment**
```bash
python -m venv venv
```
Activate it:
- macOS/Linux:
```bash
  source venv/bin/activate
```
- Windows:
```bash
  venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Launch Jupyter**
```bash
jupyter notebook
```
This opens Jupyter in your browser. From there, open `Handwritten_Digit_Recognizer.ipynb`.

## Usage

1. Open `Handwritten_Digit_Recognizer.ipynb` in Jupyter.
2. Run all cells top to bottom. This will:
   - Load and preprocess MNIST
   - Build, compile, and train the model (5 epochs)
   - Evaluate on the test set
   - Run inference on a sample digit image (`sample_digit.png`, included in this repo)
   - If the dataset doesn't download as expected, use the guide provided in the MNIST documentation (linked above).  

3. To test your own image, replace `sample_digit.png` with your own file (or update `img_path` in the last cell). Images should be a single handwritten digit, ideally on a plain background — the notebook handles grayscale conversion, inversion, and resizing automatically.

## Results

| Metric | Value |
|---|---|
| Test accuracy | 97.54% |
| Epochs | 5 |
| Batch size | 32 |

## Possible improvements

- Swap the dense architecture for a CNN to boost accuracy
- Add data augmentation for better generalization to real-world handwriting
- Build a small web/GUI front end for live digit drawing and prediction
