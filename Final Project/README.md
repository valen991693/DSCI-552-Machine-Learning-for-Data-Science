# Final Project — Transfer Learning for Scene Classification

This repository contains the final project for DSCI 552. The project compares four ImageNet-pretrained models on a seven-class scene classification task.

The goal is to classify each photograph as **buildings, desert, forest, glacier, mountain, sea, or street** and determine whether any architecture clearly outperforms the others under a common evaluation protocol.

## Contents

- [`Kim_Beomjun_Final_Project.ipynb`](Kim_Beomjun_Final_Project.ipynb) — Executed notebook with data exploration, model training, error curves, and evaluation results
- `.gitignore` — Excludes the local dataset and generated training files from version control

## Dataset and Preprocessing

The course-provided dataset contains **19,434 JPEG images** organized into two directories, `seg_train/` and `seg_test/`. Each directory contains seven class folders, and the folder name provides the label for each image.

Approximately 20% of the images in each class in `seg_train/` were randomly assigned to validation using a fixed seed. The original `seg_test/` split was reserved for final evaluation.

| Split | Images |
|---|---:|
| Training | 12,828 |
| Validation | 3,206 |
| Test | 3,400 |
| **Total** | **19,434** |

Images were decoded as RGB and resized to **224 × 224 pixels** with padding to preserve aspect ratio. The training augmentation pipeline used random cropping, zooming, rotation, horizontal flipping, contrast adjustment, and translation.

## Transfer Learning

The project compares **EfficientNetB0, ResNet50, ResNet101, and VGG16**. The project handout lists ResNet100. This implementation uses ResNet101, which is available in Keras Applications.

Each backbone was initialized with ImageNet weights and frozen. Features were extracted from the layer immediately before the original ImageNet classifier. One feature vector from each original training image and one from its augmented view were cached and reused during classifier training.

Each classifier used batch normalization, 20% dropout, a seven-unit dense layer with ReLU and L2 kernel regularization, and a softmax output. The classifiers were trained with Adam, categorical cross-entropy, and a batch size of 32. All four models completed at least 20 epochs. The checkpoint with the lowest validation classification error was retained for each model.

## Results

The notebook reports macro precision, recall, F1, and one-vs-rest ROC AUC for the original training, validation, and test images. The table below summarizes the validation F1 and held-out test results.

| Model | Validation F1 | Test Precision | Test Recall | Test ROC AUC | Test F1 |
|---|---:|---:|---:|---:|---:|
| EfficientNetB0 | **0.9423** | 0.9298 | 0.9314 | **0.9948** | 0.9305 |
| ResNet50 | 0.9317 | **0.9334** | **0.9332** | **0.9948** | **0.9329** |
| ResNet101 | 0.9383 | 0.9311 | 0.9307 | 0.9942 | 0.9306 |
| VGG16 | 0.9275 | 0.9250 | 0.9249 | 0.9936 | 0.9245 |

**EfficientNetB0** achieved the highest validation macro F1. **ResNet50** led on test macro F1 by 0.0023 over ResNet101 and 0.0024 over EfficientNetB0. The small test F1 differences and the change in ranking from validation to test indicate that no model clearly outperformed the others overall.

## Running the Notebook

The course-provided dataset is not included in this repository. To rerun the notebook, use the original dataset provided for DSCI 552 and preserve its folder and file names.

Open `DSCI552_Final_Project.ipynb` from the repository root. The notebook uses TensorFlow/Keras, NumPy, pandas, Matplotlib, Pillow, and scikit-learn.

In the notebook's Setup section, set `DATA_DIR` to the directory that directly contains `seg_train/` and `seg_test/`. The default setting is:

```python
DATA_DIR = Path("data")
```

With this setting, the notebook expects `data/seg_train/` and `data/seg_test/`. If the dataset is stored elsewhere, update `DATA_DIR` to point to its existing location.

Run the notebook from top to bottom to reproduce the results. The notebook generates feature caches, checkpoints, and training logs in `training_runs/`. The saved figures and evaluation results are visible in the executed notebook on GitHub without downloading the dataset.
