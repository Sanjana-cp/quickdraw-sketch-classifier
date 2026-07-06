# QuickDraw Sketch Classifier using EfficientNet

## Overview

This repository contains an EfficientNet-based sketch classification model trained on a custom subset of Google's QuickDraw Dataset.

The original QuickDraw stroke data (`.ndjson`) was converted into raster PNG images before training the model. This repository includes the complete training notebook along with the pretrained model weights, allowing the model to be reused for inference, experimentation, or further fine-tuning.

---

## Model Information

| Property | Value |
|----------|-------|
| Architecture | EfficientNet |
| Framework | PyTorch |
| Dataset | Google QuickDraw |
| Number of Classes | 21 |
| Images per Class | 1500 |

---

## Dataset Preparation

The Google QuickDraw Dataset is provided as stroke-based `.ndjson` files.

The preprocessing pipeline consists of:

- Reading the original stroke data
- Converting each sketch into a raster PNG image
- Organizing images into class-specific folders
- Training an EfficientNet model using the generated image dataset

---

## Classes

The model was trained on the following QuickDraw categories:

- airplane
- apple
- backpack
- bicycle
- camera
- car
- castle
- cat
- clock
- crown
- dog
- dragon
- fish
- guitar
- hamburger
- house
- ice cream
- octopus
- pizza
- skull
- umbrella

---

## Repository Structure

```
quickdraw-sketch-classifier/
│
├── model_train.ipynb
├── quickdraw_efficientnet_21classes.pth
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/quickdraw-sketch-classifier.git
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```
---

## Applications

This pretrained model can be used for:

- Sketch recognition
- Educational machine learning projects
- Drawing and doodle classification
- Transfer learning experiments
- Human-computer interaction applications

---

## Future Improvements

- Increase the number of QuickDraw categories
- Train on a larger dataset
- Improve classification accuracy
- Export the model to ONNX or TensorFlow Lite
- Deploy the model as a web application

---

## License

This project is released under the MIT License.