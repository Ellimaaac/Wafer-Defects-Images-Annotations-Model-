# Wafer Defects (Images-Annotations-Model)

**[AVAILABLE ON KAGGLE](https://www.kaggle.com/datasets/ellimaaac/wafer-defects-images-annotations-model/data)**

## Overview

This project focuses on **wafer defect detection** for semiconductor manufacturing images.

The model detects and segments several types of wafer surface defects, such as scratches, particles, coating issues, contamination, and burnt areas.  
It is based on the public **Wafer Defect Dataset** originally published on **Roboflow Universe** by the user/workspace **Wafer**.

My contribution is an improved trained model that achieves a higher validation performance than the model shown on the original Roboflow project page.

## Model Performance

| Metric | Score |
|---|---:|
| mAP | **76.3%** |

The original Roboflow project reports a mAP@50 of approximately **72.5%**, while this version reaches **76.3%** on my evaluation setup.

## Dataset

The dataset contains wafer defect images annotated for instance segmentation.

### Classes

The model is trained to detect the following defect categories:

- SCRATCH
- PARTICLE
- BLOCK ETCH
- COATING BAD
- PIQ PARTICLE
- PO CONTAMINATION
- SEZ BURNT

## Credits and Attribution

The original dataset was created and published by **Wafer** on **Roboflow Universe**.

Original project: [Wafer Defect Computer Vision Model on Roboflow Universe](https://universe.roboflow.com/wafer-irhuv/wafer-defect-rv1vx)

Dataset license: **CC BY 4.0**

This Kaggle publication is based on that original dataset.  
Full credit for the dataset collection and annotations goes to the original Roboflow author/workspace **Wafer**.  
The improved model training, evaluation, and Kaggle packaging were performed by me.

