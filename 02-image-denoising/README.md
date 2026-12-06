# 02 · Image denoising and dataset preparation

**Goal:** compare noise-reduction filters before edge detection, and build a preprocessing pipeline for neural network input.

**Approach**
- Add random noise to an image, then run Canny edge detection (thresholds 100/200) on the original image, the noisy image, the noisy image after **Gaussian blur** (5×5), and the noisy image after **median blur** (5).
- Turn images from a Kaggle dataset into a tensor: keep the green channel, resize to 64×64, normalise to [0, 1].

**Results**
- Noise breaks Canny: every stray pixel becomes an edge.
- Gaussian blur helps only partially and makes contours thick and blurry.
- **Median blur preserves contours best:** it removes almost all of the noise while object edges stay thin and sharp, close to the original.
- The preprocessing step produces a `(10, 64, 64)` float tensor ready for a CNN.

Notebook: [image_denoising.ipynb](image_denoising.ipynb)
