# 01 · Colab, OpenCV and Kaggle basics

**Goal:** set up a working environment for computer vision experiments in Google Colab.

**Approach**
- Mount Google Drive and clone an external Python library from GitHub at runtime.
- Load an image with OpenCV, convert BGR → RGB, and apply inversion, grayscale and edge-detection functions.
- Download the [Counting Fingers Dataset](https://www.kaggle.com/datasets/piyushjoshi01/counting-fingers-dataset) (108 hand images, 6 classes for 0–5 fingers) with `kagglehub` and organise it in the session file system.

**Result:** a reusable workflow for getting code and data into Colab. The same dataset is used for preprocessing in [02-image-denoising](../02-image-denoising/).

Notebook: [colab_basics.ipynb](colab_basics.ipynb)

*The image-processing cell prints status messages in Ukrainian. They come from the course helper library, not from this notebook's code.*
